# Appendix data for Designing quantum LDPC codes from short-cycle distance certificates

Tenka Ogawa and Kenta Kasai, 2026. This dataset contains the inputs and archived search records for the five tables in Appendices A and B.

| Paper table | Data | Contents |
| --- | --- | --- |
| A.1 | [Exponent matrix](codes/P577_A27/code.cpm) | Eight rows of 16 exponents for the unpunctured [[9232,4622,24]] code |
| A.2 | [X support](codes/P577_A27/witness_X.json), [Z support](codes/P577_A27/witness_Z.json) | A weight-24 logical operator in each sector |
| B.1 | [Exponent matrix](codes/P61_J3_Coset10/code.cpm) | Six rows of 10 exponents for the unpunctured [[610,248,12]] code |
| B.2 | [Orbit and search counts](codes/P61_J3_Coset10/distance_summary.json), [X root search](codes/P61_J3_Coset10/physical_roots_X_w10.json), [Z root search](codes/P61_J3_Coset10/physical_roots_Z_w10.json) | Cycle representatives and visited states for both search methods at cutoff 10 |
| B.3 | [X search witness](codes/P61_J3_Coset10/search_X_w12.json), [Z search witness](codes/P61_J3_Coset10/search_Z_w12.json) | A weight-12 logical operator in each sector |

In each CPM file the second line gives the instance name, lift size P, block width L, and the X and Z block-row counts. The X rows precede the Z rows. An exponent e in block column c connects check phase r to the qubit with lift index u = (r − e) mod P. The support index is q = Lu + c, starting at zero. An X witness satisfies the Z checks and lies outside the X row space. The sectors interchange for a Z witness.

For Appendix A, the [X ledger](codes/P577_A27/w22_X/ledger/summary.json) and [Z ledger](codes/P577_A27/w22_Z/ledger/summary.json) record completed exclusions through weight 22. The accompanying seed lists, configuration hashes and per-task records identify the searches. For Appendix B, each sector has 51 four-qubit and 612 five-qubit seed representatives. The independent physical-root searches each cover all 610 qubits. The kernel weights are even in both codes. Together with the witnesses, the exclusions give distance 24 in Appendix A and distance 12 in Appendix B.

[SHA256SUMS](SHA256SUMS) records the bytes of every data file. Run `shasum -a 256 -c SHA256SUMS` from the repository root to check a downloaded copy.
