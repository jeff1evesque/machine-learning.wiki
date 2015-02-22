## Overview

### Adjacency List

An *Adjacency list* describes a graph representation, using unordered lists.  Specifically, each vertex within the graph representation, consists of a set of neighbors (list).

#### Example

Consider the following arbitrary graphical representation of vertices, and corresponding (directed) edges.

```
    b ---> c
   ^        ^
  /          \
 /            \
a <----------> d
```

##### Representation: Adjacency List

The following is the *adjacency list* representation of the given graph:

```python
a, b, c, d = range(4)
N = [
    [b, d], # a
    [c],    # b
    [a, c]  # d
]
```

##### Representation: Adjacency Set

The following is the *adjacency list* representation of the given graph:

```python
a, b, c, d = range(4)
N = [
    {b, d}, # a
    {c},    # b
    {a, c}  # d
]
```

**Note:** assuming the hashing function used for accessing a specific index within a set (or dict) is sufficiently good, a look-up is on average, a constant time `O(1)` operation.

**Note:** since lists do not implement a hashing function, for pure iteration (without index lookups), lists are significantly faster.

### Adjacency Matrix

An *adjacency matrix* is similar to the earlier *adjacency list*.  However, instead of listing all neighbors present for each node (vertex), an array of rows is used.  Specifically, every row contains a position for each *possible* neighbor.

#### Example: Simple Matrix

```python
a, b, c, d, e, f, g, h = range(8)

#     a b c d e f g h
N = [[0,1,1,1,1,1,0,0], # a
     [0,0,1,0,1,0,0,0], # b
     [0,0,0,1,0,0,0,0], # c
     [0,0,0,0,1,0,0,0], # d
     [0,0,0,0,0,1,0,0], # e
     [0,0,1,0,0,0,1,1], # f
     [0,0,0,0,0,1,0,1], # g
     [0,0,0,0,0,1,1,0]] # h

>>> N[a][b]
1
>>>sum(N[f])
3
```

#### Example: Weighted Matrix

```python
a, b, c, d, e, f, g, h = range(8)
_ = float('inf')

#     a b c d e f g h
W = [[0,2,1,3,9,4,_,_], # a
     [_,0,4,_,3,_,_,_], # b
     [_,_,0,8,_,_,_,_], # c
     [_,_,_,0,7,_,_,_], # d
     [_,_,_,_,0,5,_,_], # e
     [_,_,2,_,_,0,2,2], # f
     [_,_,_,_,_,1,0,6], # g
     [_,_,_,_,_,9,8,0]] # h

>>> W[a][b] < inf
True
```

### Incidence Matrix

### Multigraphs

### Trees