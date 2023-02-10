This part of the wiki will include material on topics that were omitted in the published version of Python in a Nutshell.


## Chapter 2 - The Python Interpreter

### Environment variables (p.22)

`[3.11+]` PYTHONSAFEPATH environment variable (or -P command-line switch) to suppress implicit adding of script directory (when invoking a script using `python <script_file_name.py>`) or current directory (when invoking a script by module reference using `python -m <module.submodule>`) to the PYTHONPATH