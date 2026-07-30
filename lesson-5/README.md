A Python module is a file containing executable statements as well as functions or class definitions. These statements are executed the first time the module name is encountered in an import statement. The file name is the module name and the module’s name (as a string) is available as the value of the global variable __name__.

When you run a module directly (that is, not by importing it into another one), the code in the module will be executed, just as if you imported it, but with __name__ set to "__main__".

The statements inside this block will be executed only if the module is run directly and not through import into another module. 

Task

Modify task.py and some_module.py so that when you run task.py, your output is as follows:

```
This is a message from some_module.
This is a message from __main__.
This is a message from the function in the imported module.
This should be printed ONLY when task.py is called directly.