The k-Median Formulation
------------------------

Select a given number of facilities from possible points in a graph, in such a way that the sum of the distances 
from each customer to the closest facility is minimized.

Often, the number of facilities to be selected is predetermined in advance; 
this number is commonly denoted k.

### Parameters

### Variables 

$x_{ik}=1$ if store $i$ is assigned to cluster $k$; 0 otherwise.

$y_{jk}=1$ if cluster $k$ is assigned to facility $j$; 0 otherwise.

$z_{j}=1$ if facility $j$ is selected; 0 otherwise.
