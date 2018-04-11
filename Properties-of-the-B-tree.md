## Properties of the B-tree

* Each page holds between _k_ and _2k_ keys (index elements) except the root
    page which may hold between _1_ and _2k_ keys.

* Let the number of keys on a page _P_, which is not a leaf, be _L_.
    Then _P_ has _L+1_ sons.

* Within each page _P_ the keys are sequential in increasing order:
    _x<sub>1</sub>, x<sub>2</sub>, ... x<sub>L</sub>_, where _k <= L <= 2k_ 
    except for the root page for which _1 <= L <= 2k_.

* Furthermore, _P_ contains _(L + 1)_ pointers _P<sub>0</sub>, P<sub>1</sub> ... P<sub>L</sub>_ to the sons of _P_.
    On leaf pages these pointers are undefined (i.e. null pointers).

* Let _P(p<sub>i</sub>)_ be the page to which _P<sub>i</sub>_ points, let _K(P<sub>i</sub>)_ be the set of keys on
    the pages of that maximal subtree of which _P(P<sub>i</sub>)_ is the root. Then for the B-trees
    considered here the following conditions shall always hold:
    1) for each y in K(p<sub>0</sub>)   y < x<sub>i</sub>
    2) for each y in K(p<sub>i</sub>)  x<sub>i</sub> < y < x<sub>i+1</sub>  for i = 1,2,...,L-1
    3) for each y in K(p<sub>L</sub>)  x<sub>L</sub> < y