## Definition of the B-tree

Let _h >= 0_ be an integer, and  _k_ a natural number. A directed tree _T_
is in the class _(k, h)_ of B-trees if _T_ is either empty (i.e. h=0) or has the following
properties:

* Each path from the root to any leaf has the same length _h_, also called the
    height of _T_, i.e. _h_ is eequal to the number of nodes in path.

* Each node except the root and the leaves has at least _(k + 1)_ sons.
    The root is a leaf or has at least two sons.

* Each node has at most _(2k + 1)_ sons. 
