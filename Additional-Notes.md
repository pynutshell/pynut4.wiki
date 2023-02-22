This part of the wiki will include material on topics that came to light after the publication date of _Python in a Nutshell_.


## Chapter 2 - The Python Interpreter

### Environment variables (p.22)

`[3.11+]` PYTHONSAFEPATH environment variable (or -P command-line switch) to suppress implicit adding of script directory (when invoking a script using `python <script_file_name.py>`) or current directory (when invoking a script by module reference using `python -m <module.submodule>`) to the PYTHONPATH


## Chapter 5 - Type Annotations

### TypeGuard

[3.10+] `TypeGuard` provides a way to tell a type checker that a variable can be determined to be a particular type.

`TypeGuard` is a special annotation for a function that takes a single argument and returns a bool. The function must
implement some test for the type of the argument, returning `True` if the argument is of the desired type, and `False`
otherwise.

Use a `TypeGuard` annotated function in place of:

    if isinstance(obj, SpecialType):
        obj = cast(SpecialType, obj)

`TypeGuard` is especially appropriate when determining if a variable is of a type beyond what is
easily checked using `isinstance`.

    def is_list_str(x_list) -> bool:
        return isinstance(x_list, list) and all(isinstance(x_item, str) for x_item in x_list)

    def function(a_obj):
        if is_list_str(a_obj):
            ...
            # in this section, code can be type-checked with a_obj as a list of str

`TypeGuard` provides a way to annotate `is_list_str` so that code that uses it can be type checked using the
narrower type. `is_list_str` would be annotated using `TypeGuard` as:

    def is_list_str(x_list) -> TypeGuard[list[str]]:
        return isinstance(x_list, list) and all(isinstance(x_item, str) for x_item in x_list)

Based on the `TypeGuard` annotation, type checkers can safely infer that an object that passes `is_list_str`
should be treated as `list[str]`. This kind of type check would be very difficult if only explicit `isinstance`
function calls were used.

For more information on `TypeGuard` visit the [online docs](https://docs.python.org/3/library/typing.html#typing.TypeGuard).



## Chapter 6 - Exceptions

### The `with` statement (p.201)

`[3.10+, CPython 3.9+]` "Multiple context managers for a with statement can be enclosed in parentheses" is marked as `[3.10+]`. This feature was actually added in CPython 3.9 as a side-effect of introducing the new Python PEG parser. It became an official language feature in 3.10.


## Appendix - New Features and Changes in Python 3.7 through 3.11

### Online searchable app

You can search the contents of the Appendix at https://ptmcg.pythonanywhere.com/python_nutshell_app_a_search Click the "Help" label for details on search term formats.