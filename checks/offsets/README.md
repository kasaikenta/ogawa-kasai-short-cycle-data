# Offset arrays for column weight four and row weight ten

This directory records two finite calculations for a particular pair-partition construction. It assumes a first component of odd prime size $p$, a multiplier $\mu$ of order five, no 4-cycles in either first-component Tanner graph, and the same offsets in both components. It gives no bound for unrestricted codes of these weights.

## Reconstructing the offset test

[The 820 records](arrays.tsv) use zero-based indices. The four slash-separated strings in `offsets` are the rows of $\delta$. A row is a string of four distinct digits from 0 through 4. Start with 0123. Append three rows with strictly increasing first entries, rejecting repeated entries in each column. This enumerates the normalized arrays once each. The normalization uses a rotation of the second half to make the missing digit of the first row 4, a permutation of the Z rows, and a permutation of the last three X rows. A repeated offset in a row or column would give two same-sector points whose difference has slope in $\langle\mu\rangle$, producing a 4-cycle.

Use integer coefficient vectors in the basis $1,z,z^2,z^3$ with $z^4=-1-z-z^2-z^3$. The norm of an element is the determinant of multiplication by it on this basis. Work with X points $(x_i,y_i)$ and Z points $(a_j,z^j a_j)$. Translate the first X point to zero. Treat $x_1=25u$ and $y_1=25v$ as linear forms in independent variables $u,v$. This factor clears two divisions by differences of fifth roots and is invertible modulo $p$.

1. For $d=\delta_{1j}$ recover each $a_j=(y_1-z^d x_1)/(z^j-z^d)$.
2. For rows $i=2,3$ set $D_j=z^{\delta_{ij}}$ and $b_j=(z^j-D_j)a_j$. Use $x_i=(b_1-b_0)/(D_0-D_1)$ and $y_i=b_0+D_0 x_i$.
3. Form the four residual rows $y_i-D_j x_i-b_j$ for $i,j\in\{2,3\}$. Write each as two coefficients. Compute the rank over the cyclotomic field. At rank two take the gcd of the norms of all two-row determinants. At rank one take the gcd of the norms of all entries. The file records these values in `rank` and `norm_gcd`. At rank zero the gcd column has a dash.
4. No nonzero gcd has a prime divisor congruent to 1 modulo 5. A drop in rank after $z\mapsto\mu$ would require such a prime to divide every relevant norm. Thus the ranks persist for every allowed $p$.

Rank two leaves only the zero solution (756 arrays). For rank one (60 arrays), `collision` identifies one forbidden linear form in the span of the residuals. Verify that its determinant with each residual vanishes. For X or Z points numbered $i,j$, suffix x or y means equality of that coordinate. Suffix s followed by $k$ means $\Delta y-z^k\Delta x=0$. For example, X01s1 denotes $y_0-y_1-z(x_0-x_1)$. Each such collision forces a 4-cycle. A label Cij would denote $x_i=a_j$, excluded by the cross-sector hypothesis. A dash means no collision test was needed. All four rank-zero arrays satisfy $\delta_{ij}=\delta_{i0}+j\bmod 5$. This classification supplies a necessary condition.

An independent check uses all twelve equations $(z^j-z^{\delta_{ij}})a_j+z^{\delta_{ij}}x_i-y_i=0$ for $1\le i\le3$. Expanding each coefficient as a four-by-four multiplication matrix gives 48 rows and 40 columns. The rational ranks are 40, 36 and 32 for the same 756, 60 and 4 records. At rank 36, adjoining the four rows of the listed collision leaves the rank unchanged. Both checks use the same initial slope and exclusion hypotheses.

## Reconstructing the determinant test

For each [permutation](permutations.tsv) of 0 through 4, sum $z^{\pi(h)-h}$ over $h=0,\ldots,4$, reducing exponents modulo 5. The columns c0 through c3 give the reduced coefficient vector in the basis above. Multiplicity counts occurrences of that vector among all 120 rows. Group by vector **before** taking parity or mapping to the prime field.

The zero vector occurs 15 times. Among the distinct nonzero vectors of odd multiplicity, 20 have norm 25 and five have norm 625. None can map to zero for a prime admitting an element of order five. Thus in the binary cyclic determinant with exponents $-A\mu^{t-h}$ and $A\ne0$, the coefficient of the identity shift is one. This computation concerns the five-row completion in the first component. The construction of the extra row and its lift use the algebraic argument in the paper.
