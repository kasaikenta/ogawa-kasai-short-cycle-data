# CPM–PP code of length 3,684

The code has parameters **[[3684,1234,36]]**, column weight 4, row weight 12 and girth 8. The [exponent matrix](code.cpm) has four X rows and four Z rows. In block row i, column c and lift index u, the check phase is (u + first_exponents[i][c]) mod 307. Advancing c by two modulo 12 and multiplying u by 18 modulo 307 preserves both check sets. Translations add a constant to every lift index.

The X search retained 62,412 representatives from 371,037 translation orbits. The [weight-32](w32_X.csv.gz) and [weight-34](w34_X.csv.gz) ledgers contain 59,549 and 107,710 partitions, respectively. Nine reruns per cutoff are marked. The last cutoff suffices for the lower bound. The exchange in [construction.json](construction.json) sends (c,u) to (pi[c], a u + b[c] mod 307) and interchanges the two check sets, so one sector suffices. The [X](witness_X.json) and [Z](witness_Z.json) supports each have weight 36. Each increases the corresponding binary rank from 1,225 to 1,226.

## Coordinates and distance evidence

[HX.txt](HX.txt) and [HZ.txt](HZ.txt) list the nonzero column indices of each check, one row per line without a header. Every index is zero-based. A stored qubit index is L u + c. In the paper the columns are grouped by halves. Column s = e m + t there corresponds to c = 2t + e here, where L = 2m. The list columns_in_paper_order in [construction.json](construction.json) gives this conversion. All seed and witness files use the stored order.

The rows of one block row sum to the all-ones vector in each matrix. Thus only even weights occur in the kernels. The [distance summary](distance_summary.json) records the searches through weight 34 and the two ranks. For an X witness the Z syndrome is zero and the support indicator lies outside the X row space. Interchange X and Z for a Z witness.

In files such as [X_C4.txt.gz](X_C4.txt.gz), the letter indicates the logical sector and Cj denotes a cycle with j qubits in the opposite check matrix. The first line is the number of seeds. Each following line lists the qubit indices of one representative in search order. The histogram in the summary counts groups of translation orbits under the column step, indexed by group size.

Each compressed CSV records completed partitions for one sector and cutoff. The task ID is local to that file. For the indicated seed size, [begin,end) indexes seed rows, excluding the count line. Depth and prefix specify a sequence of neighbor choices in base L, least significant digit first, including leading zeros up to the indicated depth. For each seed range the prefixes run once through all L^depth possibilities. The last fields give visited states, zero-syndrome closures and a flag for a matched sample rerun. The records document coverage. They do not contain the full search trees or constitute an independent rerun of every branch.
