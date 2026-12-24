# Search through weight 24

The [two rows](comparison.tsv) compare the [length-584 CPM code](../../codes/APM2920/base584) with its [length-2,920 affine extension](../../codes/APM2920). Each has column weight three, row weight eight and girth eight. A seed is the qubit set of a Tanner cycle. At cutoff 24 the seed sizes are 4 through 7. In the extension a traversal of a base cycle closes after one circuit exactly at a fixed point of the induced affine permutation on five symbols. It can have zero, one or five fixed points. A fivefold increase in length therefore need not multiply the number of seeds by five.

| Length | Seed representatives, X and Z | Visits over all seeds | Visits until decision |
| ---: | ---: | ---: | ---: |
| 584 | 55,558 | 186,288,784,993 | 1,422,462 |
| 2,920 | 55,218 | 24,389,457,071 | 1,765,833,306 |

## Reconstructing the table

Each recursive call counts as one visit. The keys in the measurement files give the lift size (73 or 365), sector (X or Z), and weight cutoff (24 here). For the first two numerical columns, sum the representatives and nodes fields over both sectors in [the common search](../../codes/APM2920/base584/all_seeds.json). This run continued to the other branches and seeds after a hit. For the last column, sum the visited fields in [the decision run](../../codes/APM2920/base584/decision.json) starting with X and stopping at the first logical operator. That run added the path test below to both codes.

The extension used 13.1% as many visits over all seeds. For the extension, the visit count with the path test was smaller by a factor of 13.8. The base decision stopped at the first seed with a [weight-24 witness](../../codes/APM2920/base584/witness_X_24.json). The extended decision exhausted both sectors. The difference between the decision counts thus includes the difference in stopping conditions. Neither ratio predicts elapsed time. The [timings](../../codes/APM2920/base584/timings.json) and [measurement conventions](../../codes/APM2920/base584/README.md) are available separately. These are recorded measurements. The table can be checked without repeating the searches.

## Checking the pruning rules

Write $t$ for the number of unsatisfied checks and $r$ for the remaining weight. Only qubits still available in the branch can enter a completion $U$. Test a zero syndrome before pruning, including at the cutoff. A completion touches all $t$ checks, so $t\le r\Delta$ for maximum column weight $\Delta$. For a qubit touching $h$ unsatisfied checks count $\binom{h}{2}$ pairs. Write $A$ for their sum over available qubits. At girth at least six, a check pair has at most one common qubit. A completion must cover at least $t-r$ pairs since $\binom{h}{2}\ge h-1$. These are the capacity and pair tests of [Hu and Zhang, supplementary lemmas P9 and P11](https://arxiv.org/html/2612.06857v3).

When $t>r$, it suffices to branch on the qubits covering any $A-(t-r)+1$ pairs after excluding $A<t-r$. The omitted pairs alone cannot suffice. One may first discard up to $t-r-1$ unsatisfied checks from this pair calculation, updating $t$ and $A$ on the remaining checks. The remaining checks must still be covered. When $0<t\le r$, branch on neighbors of an unsatisfied check. Exclude previously tried choices from later siblings to keep the first applicable branch of each completion.

For uniform column weight three, assign each unsatisfied check to one neighbor in $U$. A qubit assigned $k$ checks covers at least $k-1$ pairs, so at most $r-t+A$ qubits in $U$ are unassigned. An unsatisfied check $c$ in no available pair needs a qubit $x$ whose other two checks are satisfied. For each such check $a$, another qubit $y$ in $U$ must touch $a$. If there is no path $c,x,a,y,b$ to another unsatisfied check $b$, that $y$ cannot be assigned. Let $B_c$ be the minimum number of missing paths, counting at most one per intermediate check, over candidate choices for $x$. A missing choice of $x$ rules out the branch. Counting paths in the entire Tanner graph can only weaken the test.

Two distinct isolated checks cannot charge the same intermediate check since that would supply a path between them. Each unassigned qubit has only three incidences. Consequently $\sum_c B_c>3(r-t+A)$ rules out the branch. The decision runs used precomputed paths and applied this test for $t\ge r-2$ and $r-t+A\le3$. The pair count used here precedes any temporary removal of checks for branching.
