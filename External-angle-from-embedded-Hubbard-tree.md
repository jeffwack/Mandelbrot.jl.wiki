Source: TreesBook page 175

The implementation of this algorithm requires that the Hubbard tree's endpoints have a cyclic order. How can we obtain a cyclic order on the endpoints from an angled internal address? If we can put a cyclic order on all the branch points this will impose a cyclic order on the endpoints.

Corollary 4.11 (page 40) counts the number of ways to assign cyclic order to the branch points.

Lemmma 11.14 (page 146) tells us how to find the numerators of the angled internal address of an an external angle.

We want to describe the bijection between choices of numerator and choices of cyclic order. Here's a guess: A denominator of q corresponds to a characteristic branch point (equivalently a periodic branch orbit) with q arms. When the Hubbard tree is admissible the first return map of the characteristic point permutes the local arms transitively (page 37). The numerator p tells us how many arms the local arm towards 0 moves to be mapped to the local arm to c. Equivalently, it tells us how many arms apart the local arms to 0 and c are. 

A test for this conjecture is to find a Hubbard tree whose angled internal addresses have two denominators greater than 2 and confirm there are two branch orbits. Example:
Internal address = [1,3,7]
denominators = [3,3] 

