# Construction and distance data for quantum LDPC codes

Tenka Ogawa and Kenta Kasai (2026)

The [submitted manuscript of *From Distance Verification to Quantum LDPC Code Design*](https://kasai.ict.eng.isct.ac.jp/ogawa-kasai-design-en.pdf) describes five codes. This repository hosts the four codes in [arXiv:2612.42953v1](https://arxiv.org/abs/2612.42953v1). The verification records for the fifth code are in [sc-lp-distance-data](https://github.com/kasaikenta/sc-lp-distance-data/tree/00d9eec0ffcc94812b7130d27b880c462c194601).

The [lifted product code](codes/LP2310) has parameters **[[2310,462,36]]**, rate 1/5, maximum check weight 10 and girth 6. Its [check matrices](codes/LP2310/Zfull.mat), [distance search](codes/LP2310/distance_summary.json) and [weight-36 Z witness](codes/LP2310/witness_Z.json) are indexed separately because its row and column weights vary.

## Codes with cyclic column symmetry

| Code | Length | Dimension | Distance | Construction and checks | Search records and witnesses |
| --- | ---: | ---: | ---: | --- | --- |
| CPM–PP | 3,684 | 1,234 | 36 | [Matrices](codes/CPM3684) | [Coverage](codes/CPM3684/distance_summary.json), [X](codes/CPM3684/witness_X.json), [Z](codes/CPM3684/witness_Z.json) |
| LP | 2,310 | 462 | 36 | [Matrices](codes/LP2310) | [Coverage](codes/LP2310/distance_summary.json), [Z](codes/LP2310/witness_Z.json) |
| CPM–PP | 3,934 | 1,692 | 36–84 | [Matrix](codes/P281_Coset14/code.cpm) | [Coverage](codes/P281_Coset14/distance_summary.json), [X and Z](codes/P281_Coset14/pair_direct.json) |
| APM–PP | 2,920 | 734 | 36–40 | [Matrices](codes/APM2920) | [Coverage](codes/APM2920/distance_summary.json), [X](codes/APM2920/witness_X.json), [Z](codes/APM2920/witness_Z.json) |
| APM–PP | 3,880 | 974 | **40** | [Data](https://github.com/kasaikenta/sc-lp-distance-data/tree/00d9eec0ffcc94812b7130d27b880c462c194601), [rebuild the matrices](https://github.com/kasaikenta/sc-lp-distance-data/blob/dcecb53f72549654267c05445a13d5b0c408e178/check_inputs.py) | [Coverage and weight-40 X support](https://github.com/kasaikenta/sc-lp-distance-data/blob/dcecb53f72549654267c05445a13d5b0c408e178/EVIDENCE.md#apm-cutoff-38-and-the-tsubame-hit) |

A single number denotes an exact distance. Intervals give verified lower and upper bounds. The [length-584 base code and timing data](codes/APM2920/base584) accompany the 2,920-qubit construction. In all four PP examples, block column `em + t` in the paper corresponds to column `2t + e` in the records, where `m` is half the number of block columns. The LP directory documents its own indexing.

### How to check the 3,880-qubit code

- **Construction.** Use Algorithm 4, Example 8 and Table III in the paper. Example 11 explains coefficient selection. For block column `l = t + 4e` in the paper, use `λ = 2t + e` in the records. Qubit `485l + x` becomes `485λ + x`, with zero-based indexing.
- **Lower bound.** Rotation-invariant supports were used to screen candidates. Example 9 explains why ten single-qubit representatives per sector suffice for the unrestricted searches. The completed searches exclude nontrivial X and Z logical operators through weight 38. Even weight gives a lower bound of 40 in both sectors.
- **Upper bounds.** The X and Z witnesses have weights 40 and 48. Hence **d = d_X = 40** and **40 ≤ d_Z ≤ 48**. Checking the witnesses alone establishes only the upper bounds.

## Distance bounds, finite checks and search comparison

- [Proofs of three distance upper bounds for APM–PP codes](checks/distance-bounds.md) cover replication of a base logical operator, the factorial bound without a maximal-rank assumption, and the coprime case.
- [Proof of the distance bound for ten block columns](checks/offsets/proof.md) shows why the distance is at most ten for the specified pair-partition construction with four block rows per sector and no first-component 4-cycles. The [finite checks](checks/offsets) include 820 normalized arrays, 120 permutation sums and instructions for reproducing both tables.
- [Comparison through weight 24](checks/search) gives the pruning criteria, stopping rules and counts for the CPM code and its affine extension.

## CPM matrix pairs

[codes.csv](codes.csv) indexes 19 unpunctured CPM matrix pairs. The verified distance lower bound exceeds the check weight for every pair. Thirteen distances are exact, five have distinct lower and upper bounds, and one has only a lower bound. Rows count matrix pairs without asserting inequivalence. Two entries from the original collection are listed below.

| Length | Dimension | Distance | Matrix | Evidence |
| ---: | ---: | ---: | --- | --- |
| 3,934 | 1,692 | 36–84 | [P = 281](codes/P281_Coset14/code.cpm) | [Seed counts](codes/P281_Coset14/distance_summary.json), [exclusion through 34](codes/P281_Coset14/w34/verified.json), [weight-84 supports](codes/P281_Coset14/pair_direct.json) |
| 9,232 | 4,622 | 24 | [P = 577](codes/P577_A27/code.cpm) | [Search counts](codes/P577_A27/distance_summary.json), [X support](codes/P577_A27/witness_X.json), [Z support](codes/P577_A27/witness_Z.json) |

## Reading the data

In the index, P is the lift size, n the length, k the dimension, J the column weight per sector, L the check weight, and girth the Tanner girth per sector. The rate is rounded to two decimal places in percent. The margin is d_lower minus L. An empty d_upper indicates that this dataset gives no upper bound for the row. Paths are relative to the repository root.

In each CPM file the second line gives the instance name, lift size P, block width L, and the X and Z block-row counts. The X rows precede the Z rows. An exponent e in block column c connects check phase r to the qubit with lift index u = (r − e) mod P. The support index is q = Lu + c, starting at zero. An X witness satisfies the Z checks and lies outside the X row space. The sectors interchange for a Z witness.

The entries in rows 1–10 and 12–16 each include an exponent matrix, an X/Z exchange in symmetries.json and a distance_summary.json with the completed seed searches by class. For each class Cj, j is the number of qubits on a simple cycle. The exchange transfers the X exclusion to Z. Row 14 has no witness. Each other row of this group includes one verified upper-bound support in witness.json. The summaries report counts from the original searches, not independently checkable proofs of every branch.

In [row 11](codes/P61_J3_Coset10/distance_summary.json), each sector has 51 four-qubit and 612 five-qubit representatives. The separate [X](codes/P61_J3_Coset10/physical_roots_X_w10.json) and [Z](codes/P61_J3_Coset10/physical_roots_Z_w10.json) searches cover all 610 single-qubit starts. For row 18, the [X ledger](codes/P577_A27/w22_X/ledger/summary.json) and [Z ledger](codes/P577_A27/w22_Z/ledger/summary.json) report 206,414,280 and 279,467,688 visited states through weight 22. The 98 distinct X representatives of size four each count once.

For [P = 139](codes/15_P139/construction.json) and [P = 281](codes/P281_Coset14/construction.json), multiply each coordinate of each point by mu^t modulo P for columns 2t and 2t+1, starting at t = 0. For [P = 181](codes/16_P181/construction.json), start at column 0. For each successive column in column_cycle, multiply entry i of the preceding column by 7, add offsets[i] modulo 181 and place it in row row_permutation[i].

The [P = 89 benchmark](benchmark_P89.json) records an incomplete comparison run outside the 19 rows. It establishes no new bound.

## Search data for the length-3,934 code

The [two supports](codes/P281_Coset14/pair_direct.json) each have size 84. They satisfy the opposite checks and share just qubit 549 in the zero-based convention above. Their odd overlap certifies that neither operator is a stabilizer. The [duality permutation](codes/P281_Coset14/symmetries.json) exchanges the check sets, so the X-sector exclusion covers both sectors. Each permutation sends phase u in column c to multiplier × u + offsets[c] modulo 281 in column columns[c].

At cutoff 34 the three [seed lists](codes/P281_Coset14/w26/seeds) have 151, 4,654 and 150,476 representatives. Each file starts with its count and then lists one support per line. The order-seven permutation reduces 1,086,967 translation orbits to 155,281 representatives. All kernel weights are even. The completed search rules out logical operators of weight at most 34 and hence proves d ≥ 36. The search at cutoff 36 was incomplete. The exact distance remains open.

The directories w26 through w34 hold one record per completed cutoff. For cutoffs 26 and 28, the receipts give the task index, state count, zero-syndrome count, status and end position. Only E means completion. Order tasks by seed size and then by list position, with batches of 80 for size six and one otherwise. At cutoff 26 the 12 size-four seeds already completed in the separate ledger are omitted from the subsequent task list.

For cutoffs 30, 32 and 34, each compressed row begins with a numeric ledger label followed by a JSON array containing the cutoff, half-open task intervals, state count, zero-syndrome count and a digest of the underlying output. Each verified.json gives the counts and prefix depths in order of increasing seed size. Within each class, task ID modulo the number of seed batches selects the batch. The quotient fixes a prefix of check-neighbor choices in base 14, least significant digit first. Batch size is one except for size-six seeds at cutoff 30, where it is ten. The intervals at each cutoff cover the entire zero-based task range without overlap. The receipts digest covers the decompressed bytes. These records document coverage of the reported searches. They do not encode the full search trees. Executables, source code and manuscript files are outside this data release.

[SHA256SUMS](SHA256SUMS) records the bytes of every data file. Run `shasum -a 256 -c SHA256SUMS` from the repository root to check a downloaded copy.
