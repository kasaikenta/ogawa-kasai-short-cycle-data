# Three upper bounds on the distance of APM–PP codes

For pair-partition codes built from affine permutation matrices (APM–PP codes), these bounds let us reject a candidate before choosing the affine permutations of the second component. The first uses a logical operator of the smaller code. The other two use only the construction parameters.

## Setting

Let $H_X$ and $H_Z$ be the binary check matrices of a CSS code, with $J$ block rows each and $L=2m$ block columns. Every block is a permutation matrix. The X and Z checks commute. In the pair-partition construction [1, Definition 1 and Theorem 4], the relative maps from X to Z check indices agree in pairs of block columns for every X–Z block-row pair. This gives commutation both for the full code and for the first component alone.

Let $p$ be an odd prime. For the affine extension take a distinct odd prime $q$ and label each qubit within a block by $(u,v)\in\mathbb F_p\times\mathbb F_q$. In block row $i$ of either matrix, block column $s=em+t$, with $e\in\lbrace 0,1\rbrace$ and $0\le t\lt m$, sends a qubit index to a check index by

$$
(u,v)\longmapsto \bigl(u+\mu^t x_{i,e},\ g_i^t h_i^e(v)\bigr).
$$

Here $\mu$ has order $m$ in $\mathbb F_p^\times$, the shifts $x_{i,e}$ lie in $\mathbb F_p$, and the affine permutations satisfy $g_i^m=\mathrm{id}$. Composition acts from right to left. For each X row $i$ and Z row $z$ the pairing uses an offset $\delta_{iz}$ such that

$$
x_{z,1}-x_{i,1}=\mu^{\delta_{iz}}(x_{z,0}-x_{i,0}),
\qquad
h_z h_i^{-1}=g_z^{\delta_{iz}}g_i^{-\delta_{iz}}.
$$

Dropping the second component gives the base code with circulant permutation matrices (CPMs), denoted by $q=1$. Write $d$ for the minimum distance of the full code. A nontrivial X logical operator is a vector in $\ker H_Z$ outside the binary row space of $H_X$. Exchange X and Z for the other sector. A nontrivial Pauli logical operator has a nontrivial component in at least one sector, of weight at most the weight of the operator.

## 1. Lifting a logical operator

**Claim.** If the base code has a logical operator of weight $w$, then $d\le qw$.

**Proof.** Choose a nontrivial X component $a$ of weight at most $w$, exchanging X and Z if necessary. Replicate each bit of $a$ over all $q$ values of $v$ to obtain $\widetilde a$. For a fixed Z check, every block column selects exactly one value of $v$ because its second-component map is a permutation. The check therefore has the same parity as its base check, namely zero.

Let $\pi$ sum the $q$ bits above each base qubit over $\mathbb F_2$. Each full X check projects to its base X check. Consequently $\pi$ maps the full X row space into the base X row space. Since $q$ is odd, $\pi(\widetilde a)=a$. If $\widetilde a$ were an X stabilizer, so would be $a$. Thus $\widetilde a$ is nontrivial and has weight at most $qw$. For $q=1$ replication is the identity.

## 2. A factorial bound without a maximal-rank assumption

**Claim.** If $L\gt 2J$, then $d\le q(J+1)!$.

**Proof.** We first prove a bound of $(J+1)!$ for a commuting pair of $J$ by $L$ arrays of CPMs of any odd period $N$. The cofactor construction follows [1, Sec. V-B, Eq. (12) and Theorem 3], with the classical weight estimate in [2]. Theorem 3 of [1] assumes that both binary check matrices have maximal rank. To dispense with that assumption, we choose the size of the minor using the largest rank over the field factors.

Encode a binary block by a polynomial in $R=\mathbb F_2[X]/(X^N-1)$, with the bit at $u$ as the coefficient of $X^u$. A shift sending $u$ to $u+a$ acts by multiplication by $X^a$. Write $A(X)$ for the Z syndrome matrix and $B(X)$ for the X syndrome matrix over $R$. The binary X row space is the image of $B(X^{-1})^{\mathsf T}$ over $R$, since transposing a circulant reverses its shift. Its projection to any field factor has dimension at most $J$.

As $N$ is odd, $X^N-1$ is square-free, so $R$ is a product of finite fields. Let $r$ be the maximum rank of $A$ over these fields. Fix a factor $K$ attaining $r$ and row and column sets $I,C$ of size $r$ for which $\Delta=\det A[I,C]$ is nonzero in $K$. All minors of order $r+1$ vanish in every factor and hence in $R$.

For each column $j$ outside $C$, set $S=C\cup\lbrace j\rbrace$. Define $c^{(j)}$ to be zero outside $S$ and put

$$
c^{(j)}_s=\det A[I,S\setminus\lbrace s\rbrace]\qquad(s\in S).
$$

The dot product with any row of $A$ is the determinant obtained by appending that row to the rows in $I$ and restricting to $S$. This is cofactor expansion in characteristic two. If the row is already in $I$, the determinant has a repeated row. Otherwise it is a minor of order $r+1$. In either case $Ac^{(j)}=0$.

On the columns outside $C$, the vector $c^{(j)}$ has a single nonzero entry in $K$, namely $\Delta$ at $j$. The $L-r$ projected vectors are therefore independent over $K$. Since $L-r\ge L-J\gt J$, at least one lies outside the projected X row space. Its binary vector is a nontrivial X logical operator.

Every entry of $A$ is a monomial. Each determinant of order $r$ contributes at most $r!$ monomials, and at most $r+1$ coordinates contribute. Reduction modulo $X^N-1$ and binary cancellation can only decrease the count. The weight is at most $(r+1)!\le(J+1)!$. Apply this result with $N=p$ to the base code and then apply the first bound.

## 3. When the affine extension reduces to a circulant code

**Claim.** If $L\gt 2J$, $q\gt 1$ and $\gcd(m,q-1)=1$, then $d\le(J+1)!$.

**Proof.** Write $g_i(v)=a_i v+b_i$. The multiplier satisfies $a_i^m=1$, and its order divides $q-1$. Coprimality forces $a_i=1$, so each $g_i$ is a translation. The matching identity for $h_z h_i^{-1}$ now has multiplier one. Hence the multipliers of $h_z$ and $h_i$ agree for every X–Z pair. Write $h_i(v)=c v+d_i$ with the same nonzero $c$ in every row of both matrices.

In every second-half column, precompose the input with $v\mapsto c^{-1}v$. This is a common qubit permutation for both check matrices, so it preserves distance. The second components become $v\mapsto v+t b_i$ in the first half and $v\mapsto v+d_i+t b_i$ in the second half. Both components are now translations. By the Chinese remainder theorem they give a cyclic shift on $\mathbb Z/(pq)\mathbb Z$ in each block. The odd-period CPM argument in part 2 applies directly with $N=pq$, giving $d\le(J+1)!$.

## References

1. K. Okada and K. Kasai, [Pair-Partition Constructions for CPM-Based Quantum LDPC Codes](https://arxiv.org/html/2607.14091v4), arXiv:2607.14091v4 (2026), Sec. V-B, Eq. (12) and Theorem 3.
2. R. Smarandache and P. O. Vontobel, [Quasi-Cyclic LDPC Codes: Influence of Proto- and Tanner-Graph Structure on Minimum Hamming Distance Upper Bounds](https://doi.org/10.1109/TIT.2011.2173244), IEEE Transactions on Information Theory, vol. 58, no. 2, pp. 585–607 (2012).
