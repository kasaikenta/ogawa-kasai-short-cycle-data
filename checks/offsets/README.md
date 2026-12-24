# Offset arrays for column weight four and row weight ten

This directory records two finite calculations for a particular pair-partition construction. It assumes a first component of odd prime size $p$, a multiplier $\mu$ of order five, no 4-cycles in either first-component Tanner graph, and the same offsets in both components. It gives no bound for unrestricted codes of these weights.

See the [proof of the distance bound](proof.md) for the pairing hypotheses and the role of the two tables.

## Reconstructing the offset test

[The 820 records](arrays.tsv) use zero-based indices. The four slash-separated strings in `offsets` are the rows of $\delta$. A row is a string of four distinct digits from 0 through 4. Start with 0123. Append three rows with strictly increasing first entries, rejecting repeated entries in each column. This enumerates the normalized arrays once each. The normalization uses a rotation of the second half to make the missing digit of the first row 4, a permutation of the Z rows, and a permutation of the last three X rows. A repeated offset in a row or column would give two same-sector points whose difference has slope in $\langle\mu\rangle$, producing a 4-cycle.

Use integer coefficient vectors in the basis $1,z,z^2,z^3$ with $z^4=-1-z-z^2-z^3$. The norm of an element is the determinant of multiplication by it on this basis. Work with X points $(x_i,y_i)$ and Z points $(a_j,z^j a_j)$. Translate the first X point to zero. Treat $x_1=25u$ and $y_1=25v$ as linear forms in independent variables $u,v$. This factor clears two divisions by differences of fifth roots and is invertible modulo $p$.

1. For $d=\delta_{1j}$ recover each $a_j=(y_1-z^d x_1)/(z^j-z^d)$.
2. For rows $i=2,3$ set $D_j=z^{\delta_{ij}}$ and $r_j=(z^j-D_j)a_j$. Use $x_i=(r_1-r_0)/(D_0-D_1)$ and $y_i=r_0+D_0 x_i$.
3. Form the four residual rows $y_i-D_j x_i-r_j$ for $i,j\in\{2,3\}$. Write each as two coefficients. Compute the rank over the cyclotomic field. At rank two take the gcd of the norms of all two-row determinants. At rank one take the gcd of the norms of all entries. The file records these values in `rank` and `norm_gcd`. At rank zero the gcd column has a dash.
4. No nonzero gcd has a prime divisor congruent to 1 modulo 5. A drop in rank after $z\mapsto\mu$ would require such a prime to divide every relevant norm. Thus the ranks persist for every allowed $p$.

Rank two leaves only the zero solution (756 arrays). For rank one (60 arrays), `collision` identifies one forbidden linear form in the span of the residuals. Verify that its determinant with each residual vanishes. For X or Z points numbered $i,j$, suffix x or y means equality of that coordinate. Suffix s followed by $k$ means $\Delta y-z^k\Delta x=0$. For example, X01s1 denotes $y_0-y_1-z(x_0-x_1)$. Each such collision forces a 4-cycle. A label Cij would denote $x_i=a_j$, excluded by the cross-sector hypothesis. A dash means no collision test was needed. All four rank-zero arrays satisfy $\delta_{ij}=\delta_{i0}+j\bmod 5$. This classification supplies a necessary condition.

An independent check uses all twelve equations $(z^j-z^{\delta_{ij}})a_j+z^{\delta_{ij}}x_i-y_i=0$ for $1\le i\le3$. Expanding each coefficient as a four-by-four multiplication matrix gives 48 rows and 40 columns. The rational ranks are 40, 36 and 32 for the same 756, 60 and 4 records. At rank 36, adjoining the four rows of the listed collision leaves the rank unchanged. Both checks use the same initial slope and exclusion hypotheses.

## Reconstructing the determinant test

For each [permutation](permutations.tsv) of 0 through 4, sum $z^{\pi(h)-h}$ over $h=0,\ldots,4$, reducing exponents modulo 5. The columns c0 through c3 give the reduced coefficient vector in the basis above. Multiplicity counts occurrences of that vector among all 120 rows. Group by vector **before** taking parity or mapping to the prime field.

The zero vector occurs 15 times. Among the distinct nonzero vectors of odd multiplicity, 20 have norm 25 and five have norm 625. None can map to zero for a prime admitting an element of order five. Thus in the binary cyclic determinant with exponents $-A\mu^{t-h}$ and $A\ne0$, the coefficient of the identity shift is one. This computation concerns the five-row completion in the first component. The [full proof](proof.md) constructs the extra row, extends it to the affine component and proves that it represents a logical operator.

## Checking both tables

This verifier uses Python 3.9 or later and its standard library. In this directory, save the block below as `verify.py` and run `python3 verify.py`. The expected last line is `820 arrays and 120 determinant terms verified`. The check uses exact integers throughout. It checks the finite parts of the proof under the normalization and slope equations above. The affine extension is proved separately in the linked argument.

In the code, a ring element is a tuple in the basis above. A pair of elements represents a linear form in $u,v$. The function `divide` divides each coefficient by $z^j-z^k$ using the other three conjugates and the norm five. The test on the gcd uses the stronger observation that all its prime factors are two or five.

```python
import csv
from collections import Counter
from functools import lru_cache
from itertools import combinations, permutations
from math import gcd, prod

if not __debug__:
    raise RuntimeError("Enable assertions to verify the tables.")

def table(path):
    with open(path, encoding="utf-8", newline="") as f:
        return list(csv.DictReader(f, delimiter="\t"))

def sub(x, y):
    return tuple(a - b for a, b in zip(x, y))

def reduce5(v):
    return tuple(a - v[4] for a in v[:4])

z = [reduce5([int(i == j) for i in range(5)]) for j in range(5)]
zero = (0,) * 4

@lru_cache(None)
def mul(x, y):
    v = [0] * 5
    for i, a in enumerate(x):
        for j, b in enumerate(y):
            v[(i + j) % 5] += a * b
    return reduce5(v)

@lru_cache(None)
def norm(x):
    columns = [mul(x, w) for w in z[:4]]
    total = 0
    for p in permutations(range(4)):
        inv = sum(p[i] > p[j] for i, j in combinations(range(4), 2))
        total += (-1)**inv * prod(columns[i][p[i]] for i in range(4))
    assert total >= 0 and (total == 0) == (x == zero)
    return total

def scale(c, f):
    return tuple(mul(c, x) for x in f)

def diff(f, g):
    return tuple(sub(x, y) for x, y in zip(f, g))

def divide(f, j, k):
    c = z[0]
    for r in (2, 3, 4):
        c = mul(c, sub(z[r*j % 5], z[r*k % 5]))
    assert mul(c, sub(z[j], z[k])) == (5, 0, 0, 0)
    v = scale(c, f)
    assert all(a % 5 == 0 for x in v for a in x)
    return tuple(tuple(a // 5 for a in x) for x in v)

def det(f, g):
    return sub(mul(f[0], g[1]), mul(f[1], g[0]))

def arrays(rows=((0, 1, 2, 3),)):
    if len(rows) == 4:
        yield rows
        return
    for row in permutations(range(5), 4):
        if row[0] > rows[-1][0] and all(a != b for r in rows for a, b in zip(r, row)):
            yield from arrays(rows + (row,))

def constraints(rows):
    one = (25, 0, 0, 0)
    points = [divide((sub(zero, mul(one, z[d])), one), j, d)
              for j, d in enumerate(rows[1])]
    for row in rows[2:]:
        r = [scale(sub(z[j], z[d]), points[j]) for j, d in enumerate(row)]
        x = divide(diff(r[1], r[0]), row[0], row[1])
        y = tuple(sub(a, sub(zero, b)) for a, b in zip(r[0], scale(z[row[0]], x)))
        for j in (2, 3):
            yield diff(diff(y, scale(z[row[j]], x)), r[j])

records = table("arrays.tsv")
lookup = {r["offsets"]: r for r in records}
assert len(lookup) == len(records) == 820
counts = Counter()
for rows in arrays():
    rec = lookup.pop("/".join("".join(map(str, row)) for row in rows))
    E = list(constraints(rows))
    G = gcd(*(norm(det(f, g)) for f, g in combinations(E, 2)))
    rank = 2 if G else 0
    if not G:
        G = gcd(*(norm(x) for f in E for x in f))
        rank = 1 if G else 0
    assert int(rec["rank"]) == rank
    assert rec["norm_gcd"] == (str(G) if G else "-")
    if G:
        for prime in (2, 5):
            while G % prime == 0:
                G //= prime
        assert G == 1
    if rank == 1:
        label = rec["collision"]
        assert label in {"X01s" + str(i) for i in range(5)}
        f = (sub(zero, z[int(label[-1])]), z[0])
        assert all(det(f, g) == zero for g in E)
    else:
        assert rec["collision"] == "-"
    if rank == 0:
        assert all(d == (r[0] + j) % 5 for r in rows for j, d in enumerate(r))
    counts[rank] += 1
assert not lookup and counts == {2: 756, 1: 60, 0: 4}

terms = {}
for p in permutations(range(5)):
    v = Counter((p[h] - h) % 5 for h in range(5))
    terms["/".join(map(str, p))] = reduce5([v[i] for i in range(5)])
multiplicity = Counter(terms.values())
for r in table("permutations.tsv"):
    v = terms.pop(r["permutation"])
    assert v == tuple(int(r["c" + str(i)]) for i in range(4))
    assert int(r["norm"]) == norm(v) and int(r["multiplicity"]) == multiplicity[v]
assert not terms and multiplicity[zero] == 15
assert Counter(norm(v) for v, n in multiplicity.items() if n % 2) == {0: 1, 25: 20, 625: 5}
print("820 arrays and 120 determinant terms verified")
```
