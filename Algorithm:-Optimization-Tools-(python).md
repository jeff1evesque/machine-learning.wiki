## Overview

When considering optimizing code in Python, various modules exists, and allows one to gauge the performance for specific segments of logic, or the entirety of a program.

### Module: `timeit`

This module is intended to return execution times for smaller blocks of code, such as functions, or statements.

Consider the following initialization:

```python
timeit.timeit(stmt='pass', setup='pass', timer=<default timer>, number=1000000)
```

where the `timeit` constructor consists of the following arguments:

- `stmt`, is the function or statement to be measured.
- `setup`, is the code needed to initialize variables (sometimes `import`).
- `timer`, allows one to choose a different *system-specific* clock (i.e. `time.clock`, `time.time`, `default_timer`).
- `number`, is how many times `timeit` executes `stmt` to determine the average execution time.  It defaults to 1,000,000 times.

**Note:** `stmt` and `setup` may contain multiple statements separated by `;` or newlines, as long as they don’t contain multi-line string literals.

**Note:** to measure the execution time of the first statement, use the `timeit()` method. The `repeat()` method is a convenience to call `timeit()` multiple times and return a list of results.

#### Example: implement `timeit` method

```python
import timeit

print 'y' * 3
print 'y' + 'y' + 'y'

print timeit.timeit("x = 'y' * 3)
print timeit.timeit("x = y' + 'y' + 'y'")
```

Output for the above script:

```
yyy
yyy
0.0455188751221
0.0446588993073
```

#### Example: implement `repeat` method

```python
import timeit

print timeit.repeat("x = 'y' * 3, repeat=3)
print timeit.repeat("x = y' + 'y' + 'y'", repeat=3)
```

Output for the above script:

```
[0.04626893997192383, 0.03693795204162598, 0.03695511817932129]
[0.05083298683166504, 0.036875009536743164, 0.03685498237609863]
```

#### Example: implement `setup` argument

```python
import timeit

def test():
  return 'y' * 3

print timeit.repeat('test()', setup='from __main__ import test')
```

Output for the above script:

```
[0.13706612586975098, 0.13663387298583984, 0.13658595085144043]
```

### Module: `cprofile`

### Module: `trace`