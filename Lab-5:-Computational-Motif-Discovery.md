## Objective
This lab is to guide you through the using of Naive Bayes algorithm for computational motif detection.

## Introduction
Transcription factors (TFs) regulate the gene expression by activating or inhibiting the transcription machinery. Understanding the mechanisms underlying the gene expression is a major challenge in molecular biology. Therefore,
identifying regulatory elements, especially the TFBSs becomes an essential task in transcripteomics research. 

In essence, motif discovery is a pattern discovery problem. This problem can be simplified as follows:
> Given a set of DNA sequences, find an unknown pattern that occurs frequently.

A DNA motif is defined as a nucleic acid sequence pattern that has some biological significance. Normally, the pattern is fairly short (5 to 20 bp long) and is known to recur in different genes or several times within a gene.

Algorithms to find regulatory elements can be categorized into two groups:
- (1) methods based on word counting and 
- (2) methods based on probabilistic sequence models.

The word counting methods analyze the frequency of oligonucleotides in the upstream regions of the genes of interest and use intelligent strategies to speed up counting and to detect significantly over-represented motifs. These methods then compile a common motif by grouping similar words. Word counting methods lead to a global solution as compared to the probabilistic methods and are appropriate for short motifs and are therefore useful for motif finding in eukaryotic genome where motifs are generally shorter than prokaryotes. These algorithms are a good choice for finding totally constrained motifs, i.e., all instances are identical. However, for typical motifs that often have several weakly conserved positions, word-based methods can be problematic and results often has to be post-processed. In addition, word-based methods also suffer from too many spurious discoveries.

In probabilistic approach, the model parameters are often estimated using Maximum-Likelihood principle or Bayesian inference. Many of the algorithms developed from the probabilistic approach are designed to find longer or more general motifs than are required for transcription factor binding sites. Therefore, they are more suitable for prokaryotic motif discovery. Unfortunately, these algorithms do not guarantee to finding global optima, since
some local search methods (e.g. Gibbs sampling, EM or greedy algorithms) are employed,  which may converge to a local optima.

## Algorithm 1: Na\"{i}ve consensus algorithm