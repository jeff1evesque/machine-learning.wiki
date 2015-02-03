### Overview

The Big O Notation generally describes how efficient an algorithm is.  Specifically, it is a measures of the worst case scenario of an algorithm.

#### Constant Time

An algorithm is referred to *constant time*, if it executes in the same amount of time regardless of the input value provided.

```python
def check_int(value):
  try:
    int(value)
    return True
  except:
    return False
``` 