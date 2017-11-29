Sequence alignment is the core of bioinformatics, and Smith-Waterman algorithm is the fundamental techniques in pairwise sequence alignment. However, when it comes to huge amount of data, the computational cost of this exact method can be overwhelming. BLAST, a heuristic realization of the algorithm, can balance between the sensitivity and the computatinal time.

### Karlin-Altschul Statistics

#### E-value
__E-value is the expect number of alignments that can reach a score of at least $S$ <u>by chance</u>__ under the current search space and scoring system:
$$
E = Kmne^{-\lambda S}
$$
where
- $S$ is the alignment __raw score__;
- $K$ is the __Karlin-Altschul parameter__ that can be computed theoretically depending only on the scoring system;
- $m$ is the __query length__;
- $n$ is the __effective target database size__;
- $\lambda$ is another __Karlin-Altschul parameter__ that depends on the scoring system by solving the equation in ungapped alignment:
$$
\sum_{i,j} p_i p_j e^{-\lambda S_{ij}} = 1
$$
- The two parameters, $\lambda$ and $K$ for gapped alignments, can be priorly computed from simulation.

## Bit score
The bit score, or the normalized raw score, $S'$, can be computed as:
$$
S' = \frac{\\lambda S - \ln K}{\ln 2}
$$


## Exercise
In a database with a size of 100,000 amino acids, we use BLASTP to identify a 100% alignment between the query peptide sequence __MVAETN__ and a database entry.
```
MVAETN
|||||| 
MVAETN
```
- What is the probability that this alignment is evolutionarily related, compared with the probability that this alignment occurs by chance? 

We can use two different scoring sytems:
  * BLOSUM62: $K=0.13, \lambda=$  
  * PAM256: $K=0.13, \lambda=$
