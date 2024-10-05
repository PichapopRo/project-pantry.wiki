# Code Quality
- Mypy and coverage must be used.
- Each function must be less than 65 lines.
- The function must only do 1 thing at a time (which is what the name or docstring suggests).
- No useless commented code.
- Test cases that test a different class must not be in the same file.

```
|- tests/
    |- test_classname.py
```