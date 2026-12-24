# APM–PP code of length 2,920

The code has dimension 734, column weight 3, row weight 8 and girth 8. The verified interval is **36 ≤ d ≤ 40**. The two weight-40 witnesses do not settle the exact distance.

For column c and lift index u, the check in block row i has phase (a[i][c] u + b[i][c]) mod 365. The entries in [construction.json](construction.json) use X rows first. Reducing the phase modulo 73 gives the first component, with exponents in first_exponents. Modulo 5 the affine maps g and h are listed as [multiplier, offset]. The remaining lift index is the unique simultaneous residue modulo 365. Columns advance by two modulo 8 and u is multiplied by 246 modulo 365. Translation adds multiples of 5 to u. These shifts preserve the second component.

The final searches used both sectors. [X](w34_X.csv.gz) has 526,917 partitions and [Z](w34_Z.csv.gz) has 524,548. The 12 sampled reruns are marked in the ledgers. Both [X](witness_X.json) and [Z](witness_Z.json) have a weight-40 logical operator. Appending either indicator to the corresponding check matrix increases its rank from 1,093 to 1,094.

The [length-584 base code and timing data](base584) document the comparison before and after the affine extension.

## Coordinates and distance evidence

[HX.txt](HX.txt) and [HZ.txt](HZ.txt) list the nonzero column indices of each check, one row per line without a header. Every index is zero-based. A stored qubit index is L u + c. In the paper the columns are grouped by halves. Column s = e m + t there corresponds to c = 2t + e here, where L = 2m. The list columns_in_paper_order in [construction.json](construction.json) gives this conversion. All seed and witness files use the stored order.

The rows of one block row sum to the all-ones vector in each matrix. Thus only even weights occur in the kernels. The [distance summary](distance_summary.json) records the searches through weight 34 and the two ranks. For an X witness the Z syndrome is zero and the support indicator lies outside the X row space. Interchange X and Z for a Z witness.

In files such as [X_C4.txt.gz](X_C4.txt.gz), the letter indicates the logical sector and Cj denotes a cycle with j qubits in the opposite check matrix. The first line is the number of seeds. Each following line lists the qubit indices of one representative in search order. The histogram in the summary counts groups of translation orbits under the column step, indexed by group size.

Each compressed CSV records completed partitions for one sector and cutoff. The task ID is local to that file. For the indicated seed size, [begin,end) indexes seed rows, excluding the count line. Depth and prefix specify a sequence of neighbor choices in base L, least significant digit first, including leading zeros up to the indicated depth. For each seed range the prefixes run once through all L^depth possibilities. The last fields give visited states, zero-syndrome closures and a flag for a matched sample rerun. The records document coverage. They do not contain the full search trees or constitute an independent rerun of every branch.
