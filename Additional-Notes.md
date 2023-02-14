This part of the wiki will include material on topics that came to light after the publication date of _Python in a Nutshell_.


## Chapter 2 - The Python Interpreter

### Environment variables (p.22)

`[3.11+]` PYTHONSAFEPATH environment variable (or -P command-line switch) to suppress implicit adding of script directory (when invoking a script using `python <script_file_name.py>`) or current directory (when invoking a script by module reference using `python -m <module.submodule>`) to the PYTHONPATH


## Chapter 6 - Exceptions

### The `with` statement (p.201)

`[CPython 3.9+]` "Multiple context managers for a with statement can be enclosed in parentheses" is marked as `[3.10+]`. This feature was actually added in CPython 3.9 unintentionally, as a side-effect of introducing the new Python PEG parser. It became an official language feature in 3.10.