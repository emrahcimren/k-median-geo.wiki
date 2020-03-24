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

$d_i$: Demand at store $i \in N$.

$c_{ij}$: Distance between store $i \in N$ and facility $j \in M$.

$q^{-}_j$: Minimum number of elements assigned to facility $j \in M$.

$q^{+}_j$: Maximum number of elements in cluster $j \in M$.

$b_j$: Maximum demand at facility $j \in M$.

$k$: Number of facilities are selected.

### Variables 

$x_{ij}=1$ if store $i \in N$ is assigned to facility $j \in M$; 0 otherwise.

$y_{j}=1$ if facility $j \in M$ is selected; 0 otherwise.

### Formulation

minimize $\sum_{i\in N}\sum_{j\in M}c_{ij}x_{ij}$

subject to

$\sum_{j \in M}x_{ij}=1 \forall i \in N$.

$\sum_{j\in M}y_{j}=k$.

$x_{ij}\le y_j \forall i\in N, j\in M$. 

$\sum_{i\in N}x_{ij} \ge $q^{-}_j \forall j\in M$.

$\sum_{i\in N}x_{ij} \le $q^{+}_j \forall j\in M$.

$\sum_{i\in N}x_{ij} \le $q^{+}_j \forall j\in M$.
