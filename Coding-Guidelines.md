# Code Quality
- Coverage must be used.
- Each function must be less than 65 lines.
- The function must only do 1 thing at a time (which is what the name or docstring suggests).
- No useless commented code.
- Test cases that test a different class must not be in the same file.

```
|- tests/
    |- test_classname.py
```
- Docstring standard
```py
def somefunction(text:str) -> str:
    """
    Description of the function. (The next line must be left blank.)
    
    :param text: Description of the parameter text.
    :return: Description of the return data.
    """
```
- variable name must be all lower case and use "_" as space
- Branch name must be all lowercase and use "-" as space