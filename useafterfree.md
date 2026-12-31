# Postmortem: Use-After-Free и `READ at 0x0` в `DOMNode.remove_child` (Cython + Python 3.14) [Created with Gemini 4 Helium] {Outdated}

## Симптом | Symptom

При открытии реальных сайтов (Wikipedia, Google [with their reCAPTCHA]) во внутренней (ещё пока что не вышедшей [устарело]) версии Chimera стабильно падал с `EXCEPTION_ACCESS_VIOLATION` в нативном модуле `dom.cp314-win_amd64.pyd`:

```text
=== CHIMERA NATIVE C CRASH ===
Exception: 0xC0000005 (EXCEPTION_ACCESS_VIOLATION)
Address:   0x00007FF852851248
Access:    READ at 0x0000000000000000
Last JS:   call_m:__chimera.step        # Wikipedia
Last JS:   eval:.../recaptcha__ru.js    # Google reCAPTCHA
C Stack trace (most recent call first):
  #00 dom.cp314-win_amd64.pyd + 0xf1248
  #01 ? + 0x24711c3d640
=== END NATIVE C CRASH ===
```

Краш воспроизводился в **одной и той же инструкции** на совершенно разных сайтах. | Crash was produced in **same instruction** on different sites.

---

## Расследование | Investigation

### 1. Резолв символа и строки через `dbghelp.dll`

Изначально VEH-хендлер (`main.py`) передавал в `SymInitialize` только корень репозитория, а `dbghelp` не ищет `.pdb` рекурсивно в подпапках — из-за этого стек содержал только RVA `+ 0xf1248`.

После добавления `js/`, `layout/`, `paint/` и `build/**/*.pdb` в `sym_path` и резолва RVA напрямую через `dbghelp.dll` (`SymLoadModuleEx` + `SymFromAddr` + `SymGetLineFromAddr64`) сразу нашлось место падения:

```text
Embedded RSDS PDB: C:\chimera\build\lib.win-amd64-cpython-314\js\dom.cp314-win_amd64.pdb
SYMBOL: __pyx_f_2js_3dom_7DOMNode_remove_child + 0x468
LINE:   C:\chimera\js\dom.c:7893 (+0x0)
```

### 2. Смотрим в сгенерированный C-код (`dom.c`) | Deep dive to generated C code (`dom.c`)

```c
// js/dom.pyx: if self._owner_document is not None:
7882: __pyx_t_6 = (__pyx_v_self->_owner_document != Py_None);
7883: if (__pyx_t_6) {
...
// js/dom.pyx:     child._unregister_subtree(<Document>self._owner_document)
7892:     __pyx_t_2 = __pyx_v_self->_owner_document;
7893:     __Pyx_INCREF(__pyx_t_2);   // <--- READ at 0x0000000000000000
```

`self` ещё жил строками выше (`self->kids_dirty = 1` отрабатывал без падения), но **`self->_owner_document` был равен C-`NULL` (`0x0`), а не `Py_None`**.

Проверка `NULL != Py_None` давала `true`, после чего `__Pyx_INCREF(NULL)` пытался прочитать `ob_refcnt` по адресу `0x0`.

### 3. Проверка layout структуры и всех записей в `_owner_document` | Checking layout structure and all writings in `_owner_document`

1. Сверка `struct __pyx_obj_2js_3dom_DOMNode` во всех сгенерированных `.c` (`js/dom.c`, `layout/box.c`, `layout/cascade.c`, `layout/flex.c`, `paint/painter.c`) показала полное совпадение — ABI-рассинхрона `.pxd` не было.
2. Поиск всех присваиваний `_owner_document` в `dom.c` (53 000 строк) показал:
   - `tp_new` → `Py_None`
   - `__cinit__` → `Py_None`
   - `tp_clear` → `Py_None` (не `NULL`!)
   - **единственное место, куда пишется `NULL`** — `tp_dealloc`:
     ```c
     50897: Py_CLEAR(p->children);
     ...
     50903: Py_CLEAR(p->_owner_document);
     ```

### 4. Рентген полей прямо в `remove_child`

Временный guard `<PyObject*>self._owner_document == NULL` с дампом полей узла на Wikipedia дал ответ мгновенно:

```text
NULL _owner_doc #1: self=000001D31C02D590 id=5376 ref=0 type=11 wrap=0 wv=0 ww=0 attrs=0 tag=0 par=0 kids=0 child_id=5372 child_od=000001D3019B4040
NULL _owner_doc #2: self=000001D31C02D590 id=5377 ref=0 type=11 wrap=0 wv=0 ww=0 attrs=0 tag=0 par=0 kids=0 child_id=5379 child_od=000001D3019B4040
```

- `type=11` — **`DocumentFragment`** (`NodeType.DOCUMENT_FRAGMENT_NODE`).
- `ref=0`, **все** `PyObject*`-поля нулевые (`wrap=0 ww=0 attrs=0 tag=0 par=0 kids=0`).
- Адрес `000001D31C02D590` в `#2` уже переиспользован pymalloc под следующий фрагмент (`id=5377`)!

---

## Корневая причина | Root cause

Классический **use-after-free на `self` внутри Cython `cpdef`-метода**.

Cython не делает автоматический `Py_INCREF(self)` при входе в `cdef`/`cpdef`-метод — ответственность за то, чтобы `self` остался жив на всём протяжении вызова, лежит на вызывающем коде.

Когда у временного `DocumentFragment` (`self`) оставалась ровно **одна** сильная ссылка — **`child.parent`** (например, обёртка фрагмента в JS уже не удерживалась, или ребёнка забирают из временного фрагмента при вставке):

```text
append_child / insert_before
  └─> child.parent.remove_child(child)     // self (DocumentFragment), ob_refcnt == 1
        ├─ self.children.remove(child)     // ok
        ├─ child.parent = None             // Py_DECREF(self): 1 -> 0!
        │    └─> tp_dealloc(self)          // очищает ВСЕ поля в NULL и освобождает память!
        ├─ self.kids_dirty = True          // WRITE в освобождённую память (UAF!)
        └─ if self._owner_document is not None:  // NULL != Py_None -> True!
             child._unregister_subtree(<Document>self._owner_document)  // INCREF(0x0) -> CRASH!
```

Тот же класс риска симметрично существует и для `child` после `self.children.remove(child)`, если список `self.children` был единственной ссылкой на `child`, а также для `self` в `replace_child`.

---

## Исправление Use-After-Free | Fix UAF

Удерживаем сильные ссылки на `self` и `child` локальными переменными до выхода из метода, заранее сохраняем `owner_doc` и сбрасываем `child.parent = None` **после** всех обращений к полям `self`:

```cython
cpdef void remove_child(self, DOMNode child):
    if child is None or child.parent is not self:
        raise DOMError("The node to be removed is not a child of this node.", "NotFoundError", 8)

    cdef DOMNode keep_self = self
    cdef DOMNode keep_child = child
    cdef object owner_doc = self._owner_document

    if child.previous_sibling is not None:
        child.previous_sibling.next_sibling = child.next_sibling
    if child.next_sibling is not None:
        child.next_sibling.previous_sibling = child.previous_sibling

    self.children.remove(child)
    child.next_sibling = None
    child.previous_sibling = None
    self.kids_dirty = True
    child.parent = None

    if owner_doc is not None:
        child._unregister_subtree(<Document>owner_doc)
```

В `replace_child` аналогично добавлена локальная ссылка `cdef DOMNode keep_self = self`. | Similarly, a local reference `cdef DOMNode keep_self = self` has been added to `replace_child`.

---

## Выводы | Conclusion

1. **В Cython `cdef`/`cpdef`-метод не владеет `self`**. Любая операция внутри метода, способная сбросить обратную ссылку на `self` (`child.parent = None`, `parent.remove_child(self)`, колбэк), требует явного `cdef T keep_self = self`. | In Cython, a `cdef`/`cpdef` method does not own `self`. Any operation within such a method that could potentially drop the back-reference to `self` (e.g., `child.parent = None`, `parent.remove_child(self)`, or a callback) requires an explicit `cdef T keep_self = self`.
2. **В CPython `NULL != Py_None`**. Если нативное поле когда-либо обнулено (`tp_dealloc`, UAF), стандартная проверка `if obj is not None:` не спасёт и превратится в `READ at 0x0` внутри `Py_INCREF`. | In CPython, `NULL != Py_None`. If a native field is ever set to null (e.g., in `tp_dealloc` or due to a use-after-free), the standard check `if obj is not None:` will fail to protect you, resulting in a `READ at 0x0` inside `Py_INCREF`.
3. **На Windows `SymInitialize` не ищет `.pdb` рекурсивно** — пути подпапок (`js/`, `layout/`, `paint/`, `build/**`) нужно передавать явно через `;` (в пределах буфера `dbghelp`). | On Windows, `SymInitialize` does not search for `.pdb` files recursively; subfolder paths (such as `js/`, `layout/`, `paint/`, `build/**`) must be explicitly provided, separated by semicolons (within the limits of the `dbghelp` buffer).
4. **Фиксация `Last JS:`** в `eval`, `eval_module`, `eval_in_world`, `call_global` и `call_method` сильно ускоряет локализацию нативных крашей при рендере тяжёлых сайтов. | **Pinning `Last JS:`** within `eval`, `eval_module`, `eval_in_world`, `call_global`, and `call_method` significantly speeds up the process of pinpointing the source of native crashes when rendering resource-intensive websites.
