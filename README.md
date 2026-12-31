# pythone2022

Two Python examples for Jupyter. Importing a numbered example displays its source code and saves it as a string. To run the example, copy the displayed code into a new cell.

## Install

Run this cell once in the Python environment you plan to use. It needs internet access for the download.

```python
%pip install https://raw.githubusercontent.com/dipeshpoojari/pythone2022/main/pythone2022-1.0.0-py3-none-any.whl
```

## Try it

Run either line in a separate cell. Both work offline with a local Jupyter kernel after installation.

```python
from pythone2022 import q1
```

```python
from pythone2022 import q2
```

The first example calculates a mean. The second prints even numbers from 1 to 10. The module requires Python 3.7 or later and uses no third-party packages.

## Update

If you replace the wheel with a new build that uses the same filename, add `--force-reinstall --no-cache-dir` after `%pip install` and restart your kernel. Both the Python file and the wheel contain the full question text and code. Only publish material you have permission to share.
