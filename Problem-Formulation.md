The k-Median Formulation
------------------------

Select a given number of facilities from possible points in a graph, in such a way that the sum of the distances 
from each customer to the closest facility is minimized.

Often, the number of facilities to be selected is predetermined in advance; 
this number is commonly denoted k.

### Sets

$N$: Set of stores.

$M$: Set of facilities.

$K$: Set of clusters.

### Parameters

$d_{i}$: Demand at store $i$.

$c_{ij}$: Distance between store $i$ and facility $j$.

$q^{-}_k$: Minimum number of elements in cluster $k$.

$q^{+}_k$: Maximum number of elements in cluster $k$.

$b_k$: Maximum demand at cluster $k$.

### Variables 

$x_{ik}=1$ if store $i$ is assigned to cluster $k$; 0 otherwise.

$y_{jk}=1$ if cluster $k$ is assigned to facility $j$; 0 otherwise.

$w_{ij}=1$ if store $i$ is assigned to facility $j$; 0 otherwise.

$z_{j}=1$ if facility $j$ is selected; 0 otherwise.

### Formulation

$min \sum_{i\in N}\sum_{j\in M}c_{ij}w_{ij}$