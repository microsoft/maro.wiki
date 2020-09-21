## Python Style

Generally speaking, we follow [Google Python Style Guid](https://google.github.io/styleguide/pyguide.html), and the differences are the below points:

- Line length: maximum line length is 120 characters.
- Comments: never mix code and comment in one line.
- Parameter list: use type declaration as much as you can.
- Function call: use key-world arguments.
- String format: use `"` if you can, use `f-Strings`.
- Log: use `maro.utils.logger`.
- Exection: define them in `maro.utils.exception`.
- Docstring for class/function.
  - Definnation of class/function.
  - Arguments explanitation.
  - Returns explanitation.
