### Overview

The Big O Notation generally describes how efficient an algorithm is.  Specifically, it measures the worst case scenario of an algorithm.

#### Constant Time `O(1)`

An algorithm is referred to *constant time*, if it executes in the same amount of time regardless of the input `value` provided.

```python
## check_int: check if supplied value is an integer type.
def check_int(value):
  return isinstance(value, int)
``` 