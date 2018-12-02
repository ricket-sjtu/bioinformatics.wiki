## Learning Goals

After this lab, you shoud be able to 

1. Understand the algorithms underlying the de novo genome assembly.
2. Know how to program the shortest common superstring (SCS) algorithm.
3. Know how to program the De Bruijn graph assembly algorithm. 
4. Perform a simple assembly for a small genome using `Velvet`.
5. Grasp the trick for selecting the appropriate parameters and 
	performing assessment.
6. Visualize the assembly graph using `Bandage`.

## Theorectical Exercise

Given that the average read length is $d$, number of reads is $m$, the 
total read length is $N$. And the hash length is set to $k$. For the 
reference genome, the size is $s$.

1. What are the differences between Overlap-Layout-Consensus and De Bruijn 
	graph algorithm?
2. Why do we say that De Bruijn graph algorithm is not an overlap-based 
	algorithm for sequence assembly?
3. What is the time complexity for naive shortest common superstring and 
	heuristic SCS algorithms? What about the space complexity?

## Programming Exercises

1. Write a function `overlap` to compute the maximal overlap length between 
	two reads. The function has three arguments: the first two are reads; 
	the third is an integer $k \in \mathbb{N}$ to denote the minimal 
	overlap size.
2. Use the function `overlap` to write a function `overlapGraph` that takes 
	two arguments: a collection (a list) of reads and an integer 
	$k \in \mathbb{N}$. This function will compute the overlap graph 
	for this collection of reads. YOu can use a singly linked-list to 
	represent a graph.
4. Write a function `naiveSCS()` to conduct the brute-force SCS.
5. Implement greedy shortest common superstring (`greedySCS`) to reach the 
	final assembled contigs with the sequences as well as the lengths.
6. Write a function `N50` to compute the N50 for the obtained contigs.
7. (Optional)Use a simulation starting from a small genome to generate the 
	reads (single-end or paired-end) to illustrate the usage of the 
	above functions.

## Velvet Exercise