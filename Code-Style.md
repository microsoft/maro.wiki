## Python Style

Generally speaking, we follow [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html), and the differences/highlights are the below points:

- Line length: maximum line length is 120 characters.
- Comments: never mix code and comment in one line.
- Parameter list: use type declaration as much as you can.
- Function call: use key-world arguments.
- String format: use `"` if you can, use `f-Strings`.
- Log: use `maro.utils.logger`.
- Exection: define them in `maro.utils.exception`.
- Docstring for class/function.
  - Definnation of class/function.
  - Arguments explanation.
  - Returns explanation.

```python
class XxxYyyZzz():
    def __init___(self, quota: int, is_test: bool):
        """
        One line summary.
            Details.

        Args:
            quota (int): details.
                i.e. ...

            is_test (bool): details.
                i.e. ...

            i.e. ...     
        """
        pass

    def run(self):
        """
        ...

        Returns:
            Details.
            i.e. ...
        """
        pass
```

- Naming
  - File naming: xxx_yyy_zzz.py (noun structure)
    - Abstract class file naming: abs_xxx_yyy.py
  - Class naming: XxxYyyZzz (noun structure)
    - Abstract class naming: AbsXxxYyy
  - Function naming: verb/verb + noun
    - Private function: _xxx_yyy
    - Public function: xxx_yyy

- Import
  - Inter block order: native lib, 3rd party lib, privative lib.
  - Intra block order: alphabet order.

- File format: `LF`.