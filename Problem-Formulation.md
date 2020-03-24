The k-Median Formulation
------------------------

Select a given number of facilities from possible points in a graph, in such a way that the sum of the distances 
from each customer to the closest facility is minimized.

Often, the number of facilities to be selected is predetermined in advance; 
this number is commonly denoted k.

### Sets

$N$: Set of stores.

$M$: Set of facilities.

### Parameters

$d_{i}$: Demand at store $i$.

$c_{ij}$: Distance between store $i$ and facility $j$.

$q^{-}_j$: Minimum number of elements assigned to facility $j$.

$q^{+}_j$: Maximum number of elements in cluster $k$.

$b_j$: Maximum demand at facility $j$.

$k$: Number of facilities are selected.

### Variables 

$x_{ij}=1$ if store $i$ is assigned to facility $j$; 0 otherwise.

$y_{j}=1$ if facility $j$ is selected; 0 otherwise.
### Formulation

minimize $\sum_{i\in N}\sum_{j\in M}c_{ij}x_{ij}$

subject to

$\sum_{j \in M}x_{ij}=1 \forall i \in N$.

$\sum_{j\in M}y_{j}=k$.

$x_{ij}\le y_j \forall i\in N, j\in M$. 