# Construction and distance data for the [[2310,462,36]] lifted product code

Tenka Ogawa and Kenta Kasai (2026)

This fixed CSS code has rate 1/5, maximum check weight 10 and Tanner girth 6 in each sector. The search excludes X and Z logical operators of weight below 36. A Z logical operator of weight 36 attains the bound. Thus d_Z = 36, d_X ≥ 36 and d = 36. The exact value of d_X is not claimed.

| What to check | Data |
| --- | --- |
| Matrix parameters and placement | [Construction](construction.json), [both check matrices in X, Z order](Zfull.mat) |
| Upper bound | [Weight-36 Z support](witness_Z.json) |
| Lower bound | [Search summary and starting qubits](distance_summary.json), [branch prefixes](frontier.csv.gz), [completion records](partitions.csv.gz), [subdivisions](children.csv.gz) |
| Six-cycle counts | [X representatives](C3_X.csv), [Z representatives](C3_Z.csv) |

## How the factor matrices were selected

The period was fixed before choosing the group elements. At period 11 the group has order 462. In the coordinates below a group element is written as (x,c), with x = 6u + b. Its cyclic coordinates are (b,c). The following sampling rules describe the candidate pool, not a distribution on the accepted codes.

1. For the two left blocks and the two right blocks, use 3, 3, 4 and 3 terms respectively. For a block of size k, draw k − 1 elements uniformly without replacement from the 461 nonidentity elements and add the identity. Reject a draw if two elements of the resulting block have the same (b,c). The joint run over several group orders used the Python random generator with seed 1026159. Starting that seed at order 462 alone does not reproduce the same draws.
2. For each factor, form the ordered differences xy⁻¹ for distinct x,y from the same block. Require all these differences across the two blocks to be distinct. Require the second block to have binary rank 462. For the left factor also require exactly 12 ordered pairs of differences whose product is another difference in the set. Exclude previously used left tuples. The generator stored the right factor by inverting its sampled elements to implement right multiplication in the convention of [construction.json](construction.json).
3. Build a pool of 70 right factors. For each accepted left factor, shuffle the pool and prefer matches that avoid four-cycles and then six-cycles, using conjugacy classes of products of group elements. In the resulting 125 pairs both check matrices had rank 924 and neither Tanner graph contained a four-cycle. The selected pair has girth six in both sectors.
4. Screen the kernels of the factors for light nonzero vectors. Discard a pair only after checking that a resulting support has zero syndrome and lies outside the corresponding stabilizer row space. This eliminated 77 pairs with a nontrivial logical operator of weight at most 35. Of the 48 remaining pairs, we selected candidate 30266 with a [weight-36 Z logical operator](witness_Z.json). This gave an upper bound. Only the separate exhaustive search below established the matching lower bound for that pair.

The [fixed factor entries](construction.json) suffice to reconstruct the selected code without replaying candidate generation. The screening result gives no distance lower bound for the other 47 pairs.

## Matrices and indices

All indices start at zero. In the group of order 462, write an element as 66u + t with 0 ≤ u < 7 and 0 ≤ t < 66. Multiply (u,t) and (v,s) to obtain (u + 3^t v mod 7, t + s mod 66). The paper uses position x = 6u + (t mod 6) and shift c = 2t mod 11. Conversely, if x = 6u + b, then t = b + 6((c − 2b) mod 11). An increase of c by one adds 6 modulo 66 to t.

The pairs in [construction.json](construction.json) use the paper's (x,c) convention. A_i sums the left multiplications by the elements in U_i over the binary field. B_j sums the right multiplications by the elements in V_j. Permutation matrices map input columns to output rows. In block order 00, 01, 10, 11, *, the matrices are

    H_X = [ A0  0   A1  0   B0^T ]    H_Z = [ B0  B1  0   0   A0^T ]
          [ 0   A0  0   A1  B1^T ]          [ 0   0   B0  B1  A1^T ]

Qubit 462h + 66u + t belongs to block h. The last block starts at 1848. Both check matrices have binary rank 924 and their rows are mutually orthogonal across sectors. The [witness](witness_Z.json) has global support S00 ∪ (924 + S10). Its syndrome under H_X is zero. Appending its indicator vector to H_Z raises the binary rank to 925.

Each .mat file starts with the number of columns, the number of syndrome rows and the number of stabilizer rows. Syndrome rows come first. Each row gives its weight followed by its column indices. Each .sym file starts with the number of columns and the number of generators. Each subsequent row gives one permutation in image order.

| Search | Syndrome matrix | Stabilizer matrix | Symmetry | ID interval | Cutoff | Split weight | Prefixes |
| --- | --- | --- | --- | --- | ---: | ---: | ---: |
| [Xfull](Xfull.mat) | H_Z | H_X | [generator](Xfull.sym) | 0–33599 | 35 | 5 | 131,102 |
| [Zfull](Zfull.mat) | H_X | H_Z | [generator](Zfull.sym) | 33600–50399 | 34 | 5 | 86,692 |
| [Xpure](Xpure.mat) | [B0 B1] | none | [generators](Xpure.sym) | 50400–54599 | 35 | 7 | 29,515 |
| [Zpure](Zpure.mat) | [A0 A1] | none | [generators](Zpure.sym) | 54600–56699 | 34 | 7 | 14,336 |

## Search coverage

For supports intersecting *, each full search uses 42 single-qubit representatives in that block. For supports disjoint from *, the equations separate into two copies of a constituent kernel. The pure searches exclude nonzero vectors in those kernels using two representatives each, with local indices 0 and 462. The Z cutoffs use even parity since the syndrome rows in both Z searches sum to the all-ones vector. The implementation was based on Jong Yeon Lee's QEDist.

The two C3 files illustrate the column symmetry separately. Each row is the lexicographically least sorted triple of qubits in an orbit of six-cycle supports. Applying the cyclic shift 11 times generates all 7,106 X supports from 646 triples and all 5,104 Z supports from 464 triples. These triples were not the starting qubits of the distance search.

### Reading the compressed CSV files

1. Each row of [frontier.csv.gz](frontier.csv.gz) gives a partition ID, a subdivision bucket and the ordered qubit choices from the root to the split weight. The 261,645 distinct prefixes were regenerated from the matrices and the starting qubits. For each ID count the rows, using zero for absent IDs.
2. [partitions.csv.gz](partitions.csv.gz) contains one completion record for every ID from 0 through 56,699. The branch count must equal the prefix count for that ID. The 746 empty partitions have no branches past the split. Each result excludes the corresponding target through the stated inclusive cutoff. The full searches target nontrivial logical operators and the pure searches target nonzero kernel vectors.
3. For each ID with a positive children count, compare its nonempty buckets with the rows marked used_in_merge = 1 in [children.csv.gz](children.csv.gz). Each bucket must occur once and its branch count must match the corresponding prefixes. These 196,000 records were merged into 44,885 parents. Another 69 records belong to 19 parents completed as whole units. They have used_in_merge = 0 and contribute no additional coverage.
4. The nodes field counts visits, including common traversal down to the split. For a merged parent count the common traversal once, then add each child's nodes minus common_nodes from the [summary](distance_summary.json). Counts across parents include repeated traversal. They do not measure distinct states or wall time.

### Regenerating the prefixes

For each root, block that qubit and every smaller qubit in the starting range (1848 onward for full searches and 0 onward for pure searches). Maintain the set of syndrome rows meeting the chosen support an odd number of times. Choose an odd row with the fewest unblocked neighbors, breaking ties by row index. Order its unblocked qubits by decreasing number of incident odd rows, then by increasing qubit index. For each branch add that qubit, toggle its incident rows and block the chosen qubit and all preceding alternatives at this step. Stop at the indicated split weight.

To recover the partition assignment, number the ordered roots from 168 in the full searches and from 0 in the pure searches. Apply the SplitMix64 mixing step below to the root number to obtain the initial key. For each subsequent qubit apply the same step to the bitwise XOR of the current key and the qubit index. Use unsigned 64-bit arithmetic, discarding overflow.

- Add 0x9e3779b97f4a7c15.
- XOR the result with its right shift by 30 bits and multiply by 0xbf58476d1ce4e5b9.
- XOR the result with its right shift by 27 bits and multiply by 0x94d049bb133111eb.
- XOR the result with its right shift by 31 bits.

For N partitions in the search, the ID is the first ID plus the final key modulo N. The bucket is the integer quotient of the final key by N, reduced modulo 32.

The completion records are exports of the exhaustive run. The coverage audit regenerated the branch prefixes and checked all parent records, subdivisions and the Z witness. Only selected tasks were replayed. The files omit the deeper trees, so checking the records alone does not independently repeat the exclusion. To verify the downloaded data, run `shasum -a 256 -c SHA256SUMS` from the repository root.
