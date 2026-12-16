# Appendix data for Designing quantum LDPC codes from short-cycle distance certificates

Tenka Ogawa and Kenta Kasai, 2026. This dataset contains the inputs and archived search records for the three code examples in Section 5. The labels A and B below identify the original appendix tables.

| Paper table | Data | Contents |
| --- | --- | --- |
| A.1 | [Exponent matrix](codes/P577_A27/code.cpm) | Eight rows of 16 exponents for the unpunctured [[9232,4622,24]] code |
| A.2 | [X support](codes/P577_A27/witness_X.json), [Z support](codes/P577_A27/witness_Z.json) | A weight-24 logical operator in each sector |
| B.1 | [Exponent matrix](codes/P61_J3_Coset10/code.cpm) | Six rows of 10 exponents for the unpunctured [[610,248,12]] code |
| B.2 | [Orbit and search counts](codes/P61_J3_Coset10/distance_summary.json), [X root search](codes/P61_J3_Coset10/physical_roots_X_w10.json), [Z root search](codes/P61_J3_Coset10/physical_roots_Z_w10.json) | Cycle representatives and visited states for both search methods at cutoff 10 |
| B.3 | [X search witness](codes/P61_J3_Coset10/search_X_w12.json), [Z search witness](codes/P61_J3_Coset10/search_Z_w12.json) | A weight-12 logical operator in each sector |
| Example 9 | [Matrix](codes/P281_Coset14/code.cpm), [orbit counts and bounds](codes/P281_Coset14/distance_summary.json), [weight-84 supports](codes/P281_Coset14/pair_direct.json), [search through 34](codes/P281_Coset14/w34/verified.json) | Unpunctured [[3934,1692]] code with 36 ≤ d ≤ 84 |

In each CPM file the second line gives the instance name, lift size P, block width L, and the X and Z block-row counts. The X rows precede the Z rows. An exponent e in block column c connects check phase r to the qubit with lift index u = (r − e) mod P. The support index is q = Lu + c, starting at zero. An X witness satisfies the Z checks and lies outside the X row space. The sectors interchange for a Z witness.

For Appendix A, the [X ledger](codes/P577_A27/w22_X/ledger/summary.json) and [Z ledger](codes/P577_A27/w22_Z/ledger/summary.json) record completed exclusions through weight 22. The accompanying seed lists, configuration hashes and per-task records identify the searches. For Appendix B, each sector has 51 four-qubit and 612 five-qubit seed representatives. The independent physical-root searches each cover all 610 qubits. The kernel weights are even in both codes. Together with the witnesses, the exclusions give distance 24 in Appendix A and distance 12 in Appendix B.

## Search data for the length-3,934 code

The [two supports](codes/P281_Coset14/pair_direct.json) each have size 84. They satisfy the opposite checks and share just qubit 549 in the zero-based convention above. Their odd overlap certifies that neither operator is a stabilizer. The [duality permutation](codes/P281_Coset14/symmetries.json) exchanges the check sets, so the X-sector exclusion covers both sectors. Each permutation sends phase u in column c to multiplier × u + offsets[c] modulo 281 in column columns[c].

At cutoff 34 the three [seed lists](codes/P281_Coset14/w26/seeds) have 151, 4,654 and 150,476 representatives. Each file starts with its count and then lists one support per line. The order-seven permutation reduces 1,086,967 translation orbits to 155,281 representatives. All kernel weights are even. The completed search rules out logical operators of weight at most 34 and hence proves d ≥ 36. The search at cutoff 36 was incomplete. The exact distance remains open.

The directories w26 through w34 hold one record per completed cutoff. For cutoffs 26 and 28, the receipts give the task index, state count, zero-syndrome count, status and end position. Only E means completion. Order tasks by seed size and then by list position, with batches of 80 for size six and one otherwise. At cutoff 26 the 12 size-four seeds already completed in the separate ledger are omitted from the subsequent task list.

For cutoffs 30, 32 and 34, each compressed row begins with a numeric ledger label followed by a JSON array containing the cutoff, half-open task intervals, state count, zero-syndrome count and a digest of the underlying output. Each verified.json gives the counts and prefix depths in order of increasing seed size. Within each class, task ID modulo the number of seed batches selects the batch. The quotient fixes a prefix of check-neighbor choices in base 14, least significant digit first. Batch size is one except for size-six seeds at cutoff 30, where it is ten. The intervals at each cutoff cover the entire zero-based task range without overlap. The receipts digest covers the decompressed bytes. These records document coverage of the reported searches. They do not encode the full search trees. Executables, source code and manuscript files are outside this data release.

[SHA256SUMS](SHA256SUMS) records the bytes of every data file. Run `shasum -a 256 -c SHA256SUMS` from the repository root to check a downloaded copy.
