While compiled languages (C, C++, etc.) keep code hidden, Python packages ship
their code to all users, who can access it in various ways. However, this
changes when the code is built with the Stonefish Code Shield. Here are some
examples of what happens:

## Accessing Source Files

- Without Stonefish Code Shield:

  After installation, users will find the package code in, e.g.,
  `~/.local/lib/python3.12/site-packages/numpy`. (The path is different for
  different operation systems.)

- When building with the _Stonefish Code Shield_, though, a source code like

  ```
  ├── pyproject.toml
  └── stonefish_example
      └── __init__.py
  ```

  is installed as

  ```
  ├── _agg
  │   ├── __init__.dat
  │   ├── __init__.py
  │   └── __pycache__
  │       └── __init__.cpython-311.pyc
  ├── __init__.py
  └── __pycache__
      └── __init__.cpython-311.pyc
  ```

  All program logic is encrypted within the binary `__init__.dat`, while the
  actual source code remains protected.

## [`inspect` — Inspect live objects](https://docs.python.org/3/library/inspect.html)

```python
import stonefish_example
import inspect

print(inspect.getsource(stonefish_example.solve))
```

<table>
<tr>
<td> Without Stonefish </td> <td> With Stonefish </td>
</tr>
<tr>
<td>

```
def solve():
    magic = 42
    return 2 * magic - 1
```

</td>
<td>

```
[...]
OSError: could not get source code
```

</td>
</tr>
</table>

###### [Dill](https://pypi.org/project/dill/)

```python
import stonefish_example
from dill.source import getsource

print(getsource(stonefish_example.solve))
```

<table>
<tr>
<td> Without Stonefish </td> <td> With Stonefish </td>
</tr>
<tr>
<td>

```
def solve():
    magic = 42
    return 2 * magic - 1
```

</td>
<td>

```
[...]
IndexError: list index out of range
```

</td>
</tr>
</table>

## [IPython's `??`](https://ipython.org/)

```ipython
In [1]: import stonefish_example

In [2]: stonefish_example.solve??
```

<table>
<tr>
<td> Without Stonefish </td> <td> With Stonefish </td>
</tr>
<tr>
<td>

```
Signature: stonefish_example.solve()
Docstring: <no docstring>
Source:
def solve():
    magic = 42
    return 2 * magic - 1
File:      ~/path/to/file.py
Type:      function
```

</td>
<td>

```
Signature: stonefish_example.solve(*args, **kwargs)
Docstring: <no docstring>
File:      Dynamically generated function.
           No source code available.
Type:      function
```

</td>
</tr>
</table>

## [dis — Disassembler for Python bytecode](https://docs.python.org/3/library/dis.html)

```python
import stonefish_example
import dis

dis.dis(stonefish_example.solve)
```

<table>
<tr>
<td> Without Stonefish </td> <td> With Stonefish </td>
</tr>
<tr>
<td>

```
1        0 RESUME                0

2        2 LOAD_CONST            1 (42)
         4 STORE_FAST            0 (magic)

3        6 LOAD_CONST            2 (2)
         8 LOAD_FAST             0 (magic)
        10 BINARY_OP             5 (*)
        14 LOAD_CONST            3 (1)
        16 BINARY_OP            10 (-)
        20 RETURN_VALUE
```

</td>
<td>

```
         0 COPY_FREE_VARS        1

3        2 RESUME                0
         4 PUSH_NULL
         6 LOAD_DEREF            2 (f)
         8 LOAD_FAST             0 (args)
        10 BUILD_MAP             0
        12 LOAD_FAST             1 (kwargs)
        14 DICT_MERGE            1
        16 CALL_FUNCTION_EX      1
        18 RETURN_VALUE
```

</td>
</tr>
</table>

## [xdis](https://github.com/rocky/python-xdis)

```python
import stonefish_example
import xdis.std as dis

dis.dis(stonefish_example.solve)
```

<table>
<tr>
<td> Without Stonefish </td> <td> With Stonefish </td>
</tr>
<tr>
<td>

```
2:     0 LOAD_CONST           (42)
       2 STORE_FAST           (magic)

3:     4 LOAD_CONST           (2)
       6 LOAD_FAST            (magic)
       8 BINARY_MULTIPLY
      10 LOAD_CONST           (1)
      12 BINARY_SUBTRACT
      14 RETURN_VALUE
```

</td>
<td>

```
3:     0 LOAD_DEREF           (f)
       2 LOAD_FAST            (args)
       4 BUILD_MAP            0
       6 LOAD_FAST            (kwargs)
       8 DICT_MERGE           1
      10 CALL_FUNCTION_EX     (keyword and positional arguments)
      12 RETURN_VALUE
```

</td>
</tr>
</table>

## [decompyle3](https://github.com/rocky/python-decompile3), [uncompyle6](https://github.com/rocky/python-uncompyle6/) etc.

Those tools are meant to recreated Python code from `.pyc` files.
Since _Stonefish_ moves the actual code into an encrypted

```
decompyle3  ~/path/to/__init__.cpython-38.pyc
```

<table>
<tr>
<td> Without Stonefish </td> <td> With Stonefish </td>
</tr>
<tr>
<td>

```
def solve():
    magic = 42
    return 2 * magic - 1
```

</td>
<td>

```
from ._agg import _Qcbq7 as solve
```

</td>
</tr>
</table>