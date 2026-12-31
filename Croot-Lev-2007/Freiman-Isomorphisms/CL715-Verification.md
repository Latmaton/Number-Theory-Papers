# Finite verification for *On Problem 7.15 of Croot and Lev*

**Yuchen Ding and Honghu Liu**

This supplement proves Lemma 3.3 of the paper.

> For a set $A$ of $n$ integers with $7\le n\le13$ and Freiman dimension $d\ge2$, there is a Freiman isomorphism from $A$ to a set of integers of diameter at most $2^{n-2}-1$.

Put $T=2^{n-2}$ and $r=n-1-d$. We use the notation of Section 2 of the paper. A row $e_i+e_j-e_k-e_l$ is a true relation if it vanishes on the original set. Its restriction to the integral model with rows $u_i$ is $u_i+u_j-u_k-u_l$. The nonzero restrictions are the forbidden rows. If $bv\ne0$ for every forbidden row $b$, no two distinct pair sums coalesce under $a_i\mapsto u_iv$. In particular, the images of distinct elements remain distinct.

## 1. Scope and reproduction

| $n$ | Direct checks of spaces of relations, Sections 2–3 | Direction counts, Sections 4–5 |
|---:|---|---|
| 7, 8, 9 | All $d\ge2$ | — |
| 10 | All $d\ge3$ and the two plane tests of Section 3 | — |
| 11 | $d\ge5$ | $2\le d\le4$ |
| 12 | $d\ge7$ | $2\le d\le6$ |
| 13 | — | All $d\ge2$ |

The table covers every pair $(n,d)$ with $7\le n\le13$ and $2\le d\le n-1$. We impose no bound on the size of the integers in $A$. The finite objects are spaces of rational solutions and, for the eleven-element count, lists of graph degrees. The dimension-one argument and the proof for $n\ge14$ are in the paper.

**Reproduction.** Save this document as `CL715-Verification.md` and run the command below in the same directory. It extracts the two programs and reference output from Section 6 into a temporary working directory. The reference environment used 64-bit Linux, Python 3 and GNU g++ 14.2.0. No separate archive or input data are needed. Use Python 3.8 or later and keep assertions and signed integer overflow checks enabled. The ten-element job uses four processes.

The Python check prints the two rows of bounds in Section 5 and verifies the prime inequalities. The C++ program constructs the required models from scratch. A successful run ends with `All model checks passed.`

<details>
<summary>Reproduction command (Bash)</summary>

```bash
python3 - <<'PY'
from pathlib import Path
from tempfile import TemporaryDirectory
import subprocess as sp
import sys

doc = Path("CL715-Verification.md").read_text(encoding="utf-8")
def block(lang):
    fence = "\n" + chr(96)*3
    begin = fence + lang + "\n"
    if doc.count(begin) != 1:
        raise ValueError("Expected one block for " + lang)
    return doc.split(begin,1)[1].split(fence+"\n",1)[0] + "\n"

with TemporaryDirectory() as path:
    work = Path(path)
    py, cpp, exe = work/"counts.py", work/"models.cpp", work/"models"
    py.write_text(block("python"))
    cpp.write_text(block("cpp"))
    sp.run([sys.executable,str(py)],check=True)
    lines = []
    for n in range(7,13):
        sp.run(["g++","-std=c++17","-O3","-DORDER="+str(n),
                "-fsanitize=signed-integer-overflow",
                "-fno-sanitize-recover=all",str(cpp),"-o",str(exe)],
               check=True)
        parts = 4 if n==10 else 1
        jobs = [sp.Popen([str(exe),str(i),str(parts)],text=True,
                         stdout=sp.PIPE) for i in range(parts)]
        reports = [job.communicate()[0] for job in jobs]
        if any(job.returncode for job in jobs):
            raise SystemExit("Failed at n="+str(n))
        lines.extend(reports)
        print("Checked n =",n,flush=True)
    if "".join(lines) != block("text"):
        raise SystemExit("The counts disagree with the reference output.")
    print("All model checks passed.")
PY
```

</details>

## 2. Direct verification of integer models

### 2.1. Spaces of relations

Index the elements by $0,\ldots,n-1$. Start with $\mathbb Q^n$ and intersect the current space with the kernel of one new independent relation at a time. After cancellation, every possible nontrivial relation on distinct labels is a midpoint equation or a partition of four labels into pairs. There are $3\binom n3+3\binom n4$ rows up to sign. If two coordinates agree throughout an intersection, discard it.

The solution space of $A$ has dimension $d+1$, including the constants. A comparison row vanishes on this space if and only if it vanishes on $A$. Indeed, all true relations define the space, and the original vector belongs to it. Thus the same integer model works for every set with this solution space. We may impose a basis of the true relations in any order, since no intermediate space forces two coordinates to agree.

A permutation of labels permutes the list of rows up to sign. Consequently we may retain one representative of a space up to permutation without losing any possible continuation. See Green [1] for the use of relation spaces and Iurev [2, Appendix B] for a related enumeration.

The stopping dimensions of the general recursion are as follows. Dimension two for $n=10$ is treated separately in Section 3.

| $n$ | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|
| Last Freiman dimension | 2 | 2 | 2 | 3 | 5 | 7 |

### 2.2. Projections and permutations

Write the orthogonal projection onto the current space as $Q/w$, starting with $I_n/1$. For a row $f$ put $y=Qf^{\mathsf T}$ and $a=fy$. If $a=0$ the row already vanishes. Otherwise the projection onto the intersection is represented by

$$
(Q',w')=\left(\frac{aQ-yy^{\mathsf T}}{w},\,a\right).
$$

This subtracts the projection onto the line spanned by $y$. The denominator $w$ is the Gram determinant of the independent rows imposed so far, since appending $f$ multiplies it by $a/w$. Integrality of the numerator follows from the adjugate formula for the orthogonal projection. Coordinates $i,j$ coincide identically exactly when $Q_{ii}+Q_{jj}=2Q_{ij}$.

Above the stopping dimension, `first` divides the numerator by its common factor with the denominator for comparison. The reduced numerator determines the reduced denominator, since the projection has trace $d+1$. A hash only locates possible matches. The routine `equal_up_to_order` compares every entry under a simultaneous permutation of rows and columns. The recursion retains the original Gram determinant as denominator.

### 2.3. Reducing repeated visits

At the last two steps of the general recursion a new row can be skipped if some row true on the parent has strictly higher weight. The weights are computed on the proposed child and are unchanged by a simultaneous relabelling of the child and the row.

The function `maximal` assigns each coordinate a score from the corresponding diagonal entry of the child projection, evaluated modulo $65537$. During the general recursion at most six independent rows are used. Their squared norms are at most six, so the denominator is at most $6^6<65537$ by Hadamard's inequality. The fixed table `label` turns residues into unsigned integers. The weight of a relation is the sum of its four scores, with multiplicity, modulo $2^{32}$, using representatives in $[0,2^{32}-1]$.

To see that the test is sufficient, take a target child and choose a row of greatest weight among all nontrivial relations vanishing on it. Extend that row to a basis of such relations. Omitting the chosen row gives a parent one dimension higher. By induction a copy of this parent is reached. Every row true on the parent is true on the child. Hence the chosen row still has greatest weight after relabelling and passes the test. All ties are retained. This argument concerns coverage alone and works for every fixed score table.

For $n=10$ the four jobs divide the four-dimensional representatives according to their visit numbers modulo four, starting at zero. All four jobs visit these representatives in the same order. Indeed, the score table is fixed before any model is sought, and the visits in dimensions three and two leave the tables used by `first` unchanged. Each four-dimensional representative is therefore extended in exactly one job.

### 2.4. What a successful check proves

The routine `restrict_to` maintains a basis for the integral solutions with $x_0=0$. Initially use $e_1,\ldots,e_{n-1}$ as columns. Take the last basis vector as pivot. Let $a,c$ be the values of the new row on the pivot and another basis vector, respectively. If $c=0$, leave both unchanged. Otherwise choose $u,v$ with $ua+vc=g=\gcd(a,c)>0$. Replace the two vectors by their combinations with coefficient rows $(u,v)$ and $(-c/g,a/g)$. This matrix has determinant one and the new values are $g,0$. After all other basis vectors have been treated, only the pivot has nonzero value, since the new row is independent. Deleting the pivot thus gives a basis of the full integral kernel with $x_0=0$. Reordering the remaining vectors and subtracting integer multiples of one from another preserve the lattice.

The routine `certify` proposes integral combinations $x$ of this basis. For each proposal `preserves` tests both conditions below.

1. The width $\max_i x_i-\min_i x_i$ is strictly less than $T$.
2. For each value of $x_i+x_j$ with $j\le i$, store the first pair giving that value. For every subsequent pair giving the same value, test that the corresponding equality holds on **every** basis column.

Old relations hold because $x$ belongs to the space. The second test rules out every new equality by comparison with the first pair in each class. It also rules out $x_i=x_j$ for distinct labels, by adding a common coordinate. Translation by $-\min_i x_i$ gives the required model.

Since $x_0=0$, the width bound ensures that the indices $x_i+x_j+2T$ in `seen` lie between $2$ and $4T-2$. Signed integer overflow checks are enabled. The hash, the scores and the generator use unsigned modular arithmetic.

After initializing `label`, the function `word` supplies only the trial coefficients. Acceptance depends solely on the two exact tests above. If no proposal succeeds within the trial limit, the run fails. A successful run therefore gives a witness at every visit without any probabilistic assumption.

## 3. The ten-element planes

Let $d=2$ and let $D$ be the largest absolute determinant of two point differences in the integral model, as in Lemma 2.1 of the paper. Here $T=256$.

**Small determinants.** If $D\le85$, draw the lines perpendicular to the forbidden rows in the parameter plane. Start at a ray perpendicular to a point difference and take the next ray in cyclic order. The rays make an angle strictly less than $\pi$ because the point differences span the plane. Their primitive integral generators have widths at most $D$ and $2D$, respectively, by taking determinants. Indeed, each forbidden row is the sum of two point differences. The sum of the generators lies strictly between the rays and has width at most $3D\le255$. It avoids every forbidden line.

**Large determinants.** Assume $D\ge86$. Adjoin to a basis of seven true relations two unit differences giving $D$, forming a nine-by-ten matrix. By Lemma 2.1, the minor obtained by deleting column zero has absolute value at least $D$. Thus the kernel is the line of constants. The vector of signed maximal minors lies in the kernel, so all ten minors have the same absolute value. By Cauchy–Binet the Gram determinant is at least $10D^2$. If all seven rows used four distinct labels, Hadamard's inequality would give

$$
10D^2\le 4^7\cdot2^2<10\cdot86^2,
$$

a contradiction. Omit a midpoint row $f$ from the basis to obtain a three-dimensional parent.

The recursion may reach this parent with a different labelling and a different basis of relations. Apply the same relabelling to $f$ and the two maximizing differences. Changing the origin translates the model, and changing an integral basis acts by a unimodular matrix. Thus $D$ is unchanged. The six defining rows actually used for this parent, together with $f$, still form a basis of the relations of the target plane. The preceding lower bound therefore holds for this choice as well.

Let $w$ be the Gram determinant of these six rows. Appending a row multiplies the Gram determinant by the squared length of its component orthogonal to the previous rows. Appending $f$ and the two unit differences gives

$$
10D^2\le 6\cdot2^2 w=24w.
$$

This proves the first test in `check_planes` for the denominator passed to it.

Write $p_l$ for the rows of the parent model and $z=2p_i-p_j-p_k\ne0$ for the restriction of $f$. Let $x,y$ be a basis of $\{t\in\mathbb Z^3:zt=0\}$. The parent parametrizes all integral solutions with the zeroth coordinate fixed at zero. Hence the two columns of the matrix with rows $(p_lx,p_ly)$ form a basis of all such solutions on the plane. The kernel basis extends to a unimodular basis of $\mathbb Z^3$, so $x\times y=\pm z/g$, where $g=\gcd(z_1,z_2,z_3)$.

Let $a,b$ be the parent differences inducing the two maximizing differences in the plane. Put $c=a\times b$ and $v_l=c\cdot p_l$. Then

$$
D=|(ax)(by)-(ay)(bx)|=|c\cdot(x\times y)|,
\qquad
|2v_i-v_j-v_k|=|c\cdot z|=gD\ge86.
$$

The program tries every pair of distinct point differences up to sign. Reversing either difference changes only the sign of the triple product. By Lemma 2.1 in the parent, $\max v_l-\min v_l\le2^6=64$. A range smaller than $43$ cannot pass the displayed test. Indeed, $86\le |2v_i-v_j-v_k|\le 2\max_l|v_i-v_l|$, so $v_i$ must also be at distance at least $43$ from one of the extremes. All midpoint rows passing these necessary tests are tried, once per parent visit. A plane forcing equal coordinates is discarded. Every other plane reached is tested by Section 2.4. Some extra planes can pass the filters, which causes no problem.

### Direct run totals

| $n$ | Freiman dimensions visited | Successful model checks |
|---:|---|---:|
| 7 | 2–6 | 4,812 |
| 8 | 2–7 | 144,595 |
| 9 | 2–8 | 7,799,769 |
| 10 | 3–9 and the selected planes | 94,773,959 |
| 11 | 5–10 | 1,897,470 |
| 12 | 7–11 | 133,026 |

The totals count visits and can include repetitions. For $n=10$ the counts in dimensions four and above are taken once. Those in dimensions two and three are added across the four parts. There were 30,033,505 visits in dimension three, of which 12,903,172 passed the Gram test, and 64,460,828 visits in dimension two. The individual reports are in Section 6.

## 4. Counting directions for the remaining cases

Let $p>T$ be prime. Write $M$ for the number of projective points defined by the forbidden rows over $\mathbb F_p$. Each forbidden row can be completed by $d-1$ point differences to a nonsingular matrix of absolute determinant at most $2D\le T$ by Lemma 2.1, since $d\ge2$. Thus the rows may be reduced without first making them primitive. Also, the relation matrix $R_0$ has rank $r$ modulo $p$. Its nonzero maximal minors have absolute value at most $2^r$ by the determinant expansion in that lemma. The columns of $[\mathbf{1}\ U]$ still span its kernel since they extend to a unimodular matrix.

### 4.1. The criterion

For $p>T$ the volume hypothesis in Lemma 3.2 reads $2p^{d-1}<(d+1)T^{d-1}$. If $M\le p$, the hyperplanes cannot cover the parameter space. If $d\ge3$, it also suffices to have

$$
2M<3(p+1),\qquad
\text{at most }p\text{ of the points on any projective line}.
$$

Indeed, $p$ is an odd prime. In $\mathrm{PG}(d-1,p)$ a set meeting every hyperplane either contains a line or has at least $3(p+1)/2$ points [3, Result 4]. A line has $p+1$ points. Thus some hyperplane misses all the forbidden points, and its defining linear form gives the vector required by Lemma 3.2.

| $n$ | $d$ | $p$ | Upper bound for $M$ | Bound on a line if needed |
|---:|---:|---:|---:|---:|
| 11 | 2 | 761 | 758 | — |
| 11 | 3 | 719 | 938 | 692 |
| 11 | 4 | 691 | 938 | 666 |
| 12 | 2 | 1,531 | 1,524 | — |
| 12 | 3–6 | 1,301 | 1,756 | 1,064 |
| 13 | 2 | 2,473 | 2,246 | — |
| 13 | 3–12 | 2,063 | 3,081 | 1,572 |

The Python program checks primality, the volume inequality and the applicable numerical criterion in every row. We next prove the bounds used in the table.

### 4.2. Removing repeated differences

For $a$ distinct points $y_i$ put $B(a)=\binom a2$ and $Q(a)=B(a)+3\binom a3+3\binom a4$. To bound $M$ we take $y_i=u_i\in\mathbb Q^d$ and reduce modulo $p$ only after choosing the comparisons. Two sums of two points are equal precisely when the corresponding sums of the original integers are equal, by (1.1) of the paper. The same holds for two differences. In Section 4.3 we apply the count directly to points over $\mathbb F_p$.

Assign real weights $w_i$ to the labels so that the costs $w_i+w_j$ of all unordered pairs are distinct. Among pairs with the same sum keep only the cheapest. Independently, among edges giving the same nonzero difference up to sign, keep only the cheapest. Each procedure discards at least as many pairs as the rank of the relations. Indeed, the comparisons with the retained pair span all the relations. For differences use $y_i-y_k=y_l-y_j$ in place of $y_i+y_j=y_k+y_l$ and orient the edges consistently.

For each nonzero vector $b=y_i+y_j-y_k-y_l$, choose a representation of this vector minimizing $w_i+w_j+w_k+w_l$. Neither sum pair is discarded and no edge joining opposite sides is a discarded difference edge. Replacing a discarded pair or oriented edge by a cheaper one would leave $b$ unchanged. Comparisons with cancellation and comparisons of two diagonal pairs give only point-difference directions. Each such direction can be counted using a retained edge.

Each discarded edge excludes one point difference, $2(a-2)$ comparisons on three labels and $(a-2)(a-3)$ on four labels from the $Q(a)$ candidates. Two incident edges exclude $1+(a-3)=a-2$ comparisons in common, and two disjoint edges exclude two. For the four-label count the edges between opposite sides form a four-cycle. Thus for $a\ge4$, applying the first two terms of inclusion and exclusion to any $s$ discarded edges gives the upper bound

$$
U(a,s)=Q(a)-s\big(1+(a-2)(a-1)\big)+(a-2)B(s).
$$

When $n=13$ and $d=2$, we have $r=10$ and hence $M\le U(13,10)=2246$. For $n=12$ and $3\le d\le6$ we have $r\ge5$, giving $M\le U(12,5)=1756$. For $n=13$ and $d\ge3$ we use $Q(13)=3081$.

### 4.3. The bound on a line

For a projective line let $P$ be the corresponding two-dimensional vector space. On the space of coefficient rows of length $n$ with sum zero, the map $x\mapsto xU$ is onto $\mathbb F_p^d$ and its kernel has dimension $r$. The inverse image of $P$ therefore has dimension $r+2$. Choose $r+2$ coordinates whose restriction to that inverse image is injective and replace all other coordinates by their sum. This gives an isomorphism onto the space of rows of length $r+3$ of sum zero.

The induced map to $P$ is given by $x\mapsto\sum x_i y_i$ for $r+3$ points in $P$, taking the last point to be zero. Merging labels preserves the form of each comparison, and the $r$ independent relations remain independent. Repeated points give the bound $Q(r+2)$. Otherwise Section 4.2 gives $U(r+3,r)$. Consequently the bound is at most $692,1064,1572$ for $r=7,8,9$, respectively. For $r\le6$ the trivial bound $Q(9)=666$ suffices.

### 4.4. The twelve-element plane

Here $r=9$. We show that the weights may be chosen so that nine discarded difference edges have no common end. Start with weights linearly independent over $\mathbb Q$. If all the discarded edges meet a vertex $v$, decrease $w_v$ alone. For each positive difference of the original integers at most two edges meet $v$. Once every edge at $v$ is cheaper than every edge away from $v$, only a class with two edges at $v$ can contribute a discarded edge there. Thus at most $\lfloor11/2\rfloor=5$ discarded edges then meet $v$.

At each crossing at most one difference class changes its cheapest edge. For disjoint edges $\{v,i\}$ and $\{j,k\}$ the crossing value $w_j+w_k-w_i$ determines both edges by linear independence. Two edges meeting at $v$ keep their relative order. For edges $\{v,i\}$ and $\{i,j\}$ of the same difference, the crossing value is $w_j$, and the integer at $i$ is the midpoint of those at $v$ and $j$. Thus this value too determines both edges and cannot coincide with a crossing value for disjoint edges.

The number of discarded edges at $v$ therefore drops by at most one at a time. Choose $w_v$ between crossings so that this number is six and all pair costs are distinct. No other vertex can meet all six edges. From any family of edges without a common end one can select two disjoint edges or a triangle and then complete the choice to nine.

If their maximum degree is $k\le4$, there are at most $9(k-1)\le27$ incident pairs. For $5\le k\le8$, at least $(9-k)(k-2)$ pairs are disjoint, by considering edges off a vertex of degree $k$. Thus there are at most 30 incident pairs. The same count as in Section 4.2 gives

$$
M\le2211-9\cdot111+2B(9)+8\cdot30=1524.
$$

## 5. The eleven-element count

We use the original integers to group equal sums and equal differences and to choose the weights. As in Section 4.2, we minimize the cost for each forbidden vector on the rows of $U$ before reduction. Put $s=8$ for $d=2$ and $s=6$ for $d=3,4$. In both cases $r\ge s$.

### 5.1. Counting midpoints

Let $t_0$ be the number of discarded difference edges. We show that at least $2r-t_0$ distinct elements are midpoints of nontrivial progressions.

Orient each edge from the smaller to the larger integer. For each positive difference $g$ take the vector space of formal rational combinations of its edges with coefficient sum zero. Their direct sum has dimension $t_0$. The map $\partial$ taking the edge $i\to j$ to $e_j-e_i$ has rank $r$ on this sum, since its image is the relation space.

A four-element relation on $x,x+g,x+h,x+g+h$ with $0<g<h$ is the image of a difference of two edges of length $g$ and also of a difference of two edges of length $h$. Subtract the two representations to obtain an element of $\ker\partial$. Multiplying the component of length $j$ by $j$ before applying $\partial$ sends this element to $g-h$ times the relation. Hence the four-element relations have rank at most $t_0-r$. Subtracting two progressions with the same midpoint gives a four-element relation. Modulo these relations we therefore need at most one row per midpoint. This proves the assertion.

### 5.2. A choice of weights

Put $t=\min(t_0,2s)$ and $m=2s-t$. Start with the values of a strictly increasing, strictly concave function of the original integers. A sufficiently small perturbation makes the weights linearly independent over $\mathbb Q$ while preserving their order and the strict inequality $2w_i>w_j+w_k$ for every progression with midpoint $i$ and ends $j,k$. If $t=2s$, take any $t$ discarded difference edges as $F$. All edges at the least integer are retained, so the maximum degree is at most $K=9$. Here $m=0$.

If $t<2s$, take all discarded difference edges as $F$ and put

$$
K=\max\left\{5,\left\lceil(t+1)/2\right\rceil\right\}.
$$

If a vertex $v$ has degree greater than $K$, lower its weight as in Section 4.4, updating $F$ at each crossing. Its degree eventually falls to at most $\lfloor10/2\rfloor=5$, so we can stop at degree $K$ without ties. The number $t$ of discarded edges is unchanged. The sum of any two degrees is at most $t+1\le2K$, so all degrees are now at most $K$. Only a progression whose midpoint is $v$ can lose the strict cost inequality. Each midpoint, including $v$ if applicable, meets a discarded difference edge since the two halves of its progression have the same length.

### 5.3. Bounding the number of comparisons

Let $a_1=k\ge\cdots\ge a_{11}$ be the degrees in $F$, and let $z$ count the zeros. The degree sum is $2t$, with $k\le K$ and $11-z\ge m$. Use $B(x)=x(x-1)/2$.

First exclude only those comparisons having an edge of $F$ between the two sides, as in Section 4.2. There are at most $55-t$ point-difference directions. A three-label comparison with midpoint label $i$ needs two distinct nonneighbours of $i$, giving $B(10-a_i)$ candidates. By Section 5.1 we may select $m$ distinct actual midpoints. Their diagonal pairs are discarded, except possibly the one whose weight was lowered. The sum of the contributions of these $m$ labels is at least the sum of the first $m$ terms of the nondecreasing sequence $B(10-a_i)$. The exceptional label, if present, has degree $K=k$, so after subtracting these terms it suffices to restore $B(10-k)$ choices. This gives the upper bound

$$
H=\sum_{i=m+1}^{11} B(10-a_i)
+\mathbf 1_{\{m>0,\ k=K\}}B(10-k).
$$

By Section 4.2 at least $r\ge s$ sum pairs are discarded. Choose $s-m$ of them outside the $m$ selected diagonal pairs. For each chosen pair at least $\min(z,9-k)$ vertices lie outside the closed neighbourhoods of its ends in $F$. If both ends are nonisolated we can use all isolated vertices. Otherwise the union of the neighbourhoods has size at most $k+2$.

Take any two distinct vertices outside this union as the opposite pair. No edge of $F$ joins the two sides. The chosen pair is not one of the $m$ selected diagonal pairs, and the opposite pair is nondiagonal. Thus neither of the preceding exclusions has removed this comparison. Two chosen pairs can exclude the same comparison only when they are its two sides. Hence we may subtract at least

$$
E=\max\{0,(s-m)B(\min(z,9-k))-B(s-m)\}.
$$

We make this subtraction from the actual count after the first two exclusions, before applying the upper bounds for its separate parts.

Before subtracting $E$, the four-label comparisons correspond to the four-cycles in the complement of $F$. We bound their number using only the degree list, as follows.

### 5.4. A recursion on degree lists

For a list $a$ of length $l$ with sum $2t$, let $C(a)$ be the upper bound returned by `cycles`. With no edges it is $3\binom l4$. Otherwise use the smaller of the following two bounds.

* In the complete graph each edge occurs in $(l-2)(l-3)$ four-cycles. Two incident edges occur together in $l-3$ and disjoint edges in two. The first two terms of inclusion and exclusion give

$$
3\binom l4-t(l-2)(l-3)+2B(t)+(l-5)\sum_i B(a_i).
$$

* Remove a vertex of maximum degree $k$, leaving $h=l-1-k$ nonneighbours. For a four-cycle of the complement through this vertex, the opposite vertex is either one of its $k$ neighbours in the original graph or one of its $h$ nonneighbours. There are at most $kB(h)+hB(h-1)$ choices in all. For the cycles missing the vertex try every choice of $k$ positive degrees among the other entries, decrease them by one, sort the remaining list $a'$ and use the largest $C(a')$. Add this maximum to the bound for cycles through the vertex. When $h=0$ the second summand is zero.

Every graph gives one of the indicated shorter lists. If no choice is possible, or each shorter list is impossible, the list cannot come from a graph. The program uses a negative value to mark this case. The recursion terminates because the length decreases at every step.

### 5.5. Results

The program generates every nonincreasing list of eleven integers of sum $2t$ with entries in $[0,K]$ and at least $m$ positive entries. For each $t$ it maximizes $55-t+H+C(a)-E$ over the surviving lists.

| $s$ | $t$ in increasing order | Upper bounds for $M$ in the same order |
|---:|---|---|
| 6 | 6 through 12 | 938, 918, 906, 890, 873, 842, 850 |
| 8 | 8 through 16 | 755, 758, 758, 752, 745, 743, 743, 721, 702 |

This proves the remaining bounds in Section 4.1. That criterion and the direct checks in Sections 2–3 cover every case in Section 1, completing the proof of Lemma 3.3.

## 6. Sources and reproducible checks

[1] B. Green, Counting sets with small sumset, and the clique number of random Cayley graphs, *Combinatorica* **25** (2005), 307–326.

[2] R. Iurev, Exact enumeration and slider resolution for decisions on ordered qualitative scales, preprint, arXiv:2612.18594, 2026.

[3] S. Dodunekov, L. Storme and G. Van de Voorde, Partial covers of $\mathrm{PG}(n,q)$, *European J. Combin.* **31** (2010), 1611–1616.

The three blocks below are read by the command in Section 1. They contain all source code and the reference counts. The counts are compared only after the programs have verified the models.

<details>
<summary>Degree lists and prime checks (Python 3)</summary>

```python
"""Finite degree bounds and the prime choices in the supplement."""
from functools import lru_cache
from itertools import combinations
from math import comb, isqrt

def B(x):
    return x*(x-1)//2

def lists(n, total, cap):
    if total == 0:
        yield (0,)*n
    elif n and total <= n*cap:
        for x in range((total+n-1)//n, min(cap,total)+1):
            for rest in lists(n-1, total-x, x):
                yield (x,) + rest

@lru_cache(None)
def cycles(a):
    # A negative result rules out a degree list.
    n = len(a)
    if not n or not a[0]:
        return 3*comb(n,4)
    k, t = a[0], sum(a)//2
    h = n-1-k
    if h < 0:
        return -1
    best = -1
    for S in combinations(range(1,n-a.count(0)),k):
        reduced = tuple(sorted((a[i]-(i in S) for i in range(1,n)),
                               reverse=True))
        best = max(best, cycles(reduced))
    if best < 0:
        return -1
    first = (3*comb(n,4)-t*(n-2)*(n-3)+2*B(t)
             +(n-5)*sum(B(x) for x in a))
    second = best + k*B(h) + h*B(h-1)
    return min(first,second)

def bound(s,t):
    m = 2*s-t
    K = 9 if t == 2*s else max(5,(t+2)//2)
    best = 0
    for a in lists(11,2*t,K):
        z, k = a.count(0), a[0]
        if 11-z < m:
            continue
        C = cycles(a)
        if C < 0:
            continue
        H = sum(B(10-x) for x in a[m:])
        if m and k == K:
            H += B(10-k)
        E = max(0,(s-m)*B(min(z,9-k))-B(s-m))
        best = max(best,55-t+H+C-E)
    return best

for s, limit in ((6,938),(8,758)):
    row = [bound(s,t) for t in range(s,2*s+1)]
    print("s =",s,"bounds",*row)
    assert max(row) <= limit

# n, d, p, total direction bound, bound on a line (zero if unused)
for n,d,p,M,L in [(11,2,761,758,0), (11,3,719,938,692),
                  (11,4,691,938,666), (12,2,1531,1524,0),
                  *((12,d,1301,1756,1064) for d in range(3,7)),
                  (13,2,2473,2246,0),
                  *((13,d,2063,3081,1572) for d in range(3,13))]:
    T = 1 << (n-2)
    assert all(p%j for j in range(2,isqrt(p)+1))
    assert p > T and 2*p**(d-1) < (d+1)*T**(d-1)
    assert M <= p or (d >= 3 and 2*M < 3*(p+1) and 0 < L <= p)
print("All prime choices passed.")
```

</details>

<details>
<summary>Direct verification (C++17)</summary>

```cpp
// Croot and Lev, Problem 7.15. Compile with e.g.
// g++ -std=c++17 -O3 -DORDER=10 -fsanitize=signed-integer-overflow -fno-sanitize-recover=all models.cpp
// Run without arguments, or pass a zero-based part number and the number of parts.
// A successful run for n=10 includes the cases d=2, D>=86.
#include <algorithm>
#include <array>
#include <cassert>
#include <cstdint>
#include <cstdlib>
#include <iostream>
#include <numeric>
#include <unordered_map>
#include <vector>
using namespace std;
#ifdef NDEBUG
#error "Keep assertions enabled"
#endif
#ifndef ORDER
#define ORDER 7
#endif
#ifndef MIN_DIM
#define MIN_DIM (ORDER<=10 ? 2 : 2*ORDER-17)
#endif
constexpr int n=ORDER, T=1<<(n-2);
constexpr bool planes=(n==10 && MIN_DIM==2);
constexpr int last=planes ? 3 : MIN_DIM;
static_assert(7<=n && n<=12 && 2<=last && last<n && n-1-last<=6);
using I=int64_t;
using Vec=array<I,n>;
using Basis=array<Vec,n>;
using Mat=array<array<int,n>,n>;
struct Row {
    int i,j,k,l;
    template<class V> I operator()(const V& v) const {
        return I(v[i])+v[j]-v[k]-v[l];
    }
};
vector<Row> rows;
int part=0, parts=1;
I count_at[n]={}, parents=0, wide=0;
[[noreturn]] void fail(){ cerr<<"No certificate.\n"; exit(1); }

// Exact equivalence under simultaneous permutation. Hashes only select a bucket.
bool equal_up_to_order(const Mat& a,const Mat& b,int i,int* map,int used){
    if(i==n)return true;
    for(int k=0;k<n;k++)if(!(used>>k&1) && a[i][i]==b[k][k]){
        int j=0;
        while(j<i && a[i][j]==b[k][map[j]])++j;
        if(j==i){
            map[i]=k;
            if(equal_up_to_order(a,b,i+1,map,used|(1<<k)))return true;
        }
    }
    return false;
}
unordered_map<uint64_t,vector<Mat>> table[n];
bool first(Mat a,int den,int d){
    int g=den;
    for(auto& row:a)for(int v:row)g=gcd(g,v);
    for(auto& row:a)for(int& v:row)v/=g;
    uint64_t key=den/g;
    for(int i=0;i<n;i++){
        uint64_t v=uint64_t(a[i][i])*0x9e3779b97f4a7c15ULL;
        key+=v*(v^(v>>23));
    }
    // The reduced denominator is trace(a)/(d+1).
    auto& bucket=table[d][key];
    int map[n];
    for(auto& b:bucket)if(equal_up_to_order(a,b,0,map,0))return false;
    bucket.push_back(a);
    return true;
}

// A basis for integer solutions with coordinate zero fixed to zero.
I bezout(I a,I b,I& u,I& v){
    if(b==0){u=(a<0 ? -1:1);v=0;return abs(a);}
    I g=bezout(b,a%b,v,u);
    v-=u*(a/b);
    return g;
}
I inner(const Vec& x,const Vec& y){
    I p=0,q=0,s=0;
    for(int j=0;j<n;j++){p+=x[j];q+=y[j];s+=x[j]*y[j];}
    return n*s-p*q;
}
Basis restrict_to(Basis b,int d,Row f){
    Vec& pivot=b[d-1];
    for(int j=0;j<d-1;j++){
        I a=f(pivot),c=f(b[j]);
        if(!c)continue;
        I u,v,g=bezout(a,c,u,v);
        for(int i=0;i<n;i++){
            I x=pivot[i],y=b[j][i];
            pivot[i]=u*x+v*y;
            b[j][i]=(a/g)*y-(c/g)*x;
        }
    }
    assert(f(pivot)!=0);
    // Size reduction changes only the choice of basis.
    --d;
    bool changed;
    do{
        changed=false;
        sort(b.begin(),b.begin()+d,[](const Vec& x,const Vec& y){
            return inner(x,x)<inner(y,y);
        });
        for(int i=1;i<d;i++)for(int j=i-1;j>=0;j--){
            I u=inner(b[i],b[j]),v=inner(b[j],b[j]);
            if(2*abs(u)>v){
                I t=(abs(u)+v/2)/v*(u<0?-1:1);
                for(int k=0;k<n;k++)b[i][k]-=t*b[j][k];
                changed=true;
            }
        }
    }while(changed);
    return b;
}

// Deterministic proposals. Their order plays no role in accepting a model.
uint32_t word(){
    static uint32_t s=0x931adc25U;
    s^=s<<13;s^=s>>17;s^=s<<5;
    return s;
}
bool preserves(const Basis& b,int d,const Vec& x){
    auto mm=minmax_element(x.begin(),x.end());
    if(*mm.second-*mm.first>=T)return false;
    assert(x[0]==0);
    // For every new coincidence, require equality on the entire basis.
    int seen[4*T]={};
    for(int i=0;i<n;i++)for(int j=0;j<=i;j++){
        int& slot=seen[x[i]+x[j]+2*T];
        if(!slot){slot=1+i*n+j;continue;}
        Row f{i,j,(slot-1)/n,(slot-1)%n};
        for(int k=0;k<d;k++)if(f(b[k])!=0)return false;
    }
    return true;
}
void certify(const Basis& b,int d){
    int radius[n];
    for(int j=0;j<d;j++){
        I a=inner(b[j],b[j]);
        assert(a>0);
        I square=I(T*n)*(T*n)/(5*d*a);
        int lo=1,hi=T*n+1;
        while(hi-lo>1){
            int mid=(lo+hi)/2;
            if(I(mid)*mid<=square)lo=mid;else hi=mid;
        }
        radius[j]=lo;
    }
    for(int trial=0;trial<2000000;trial++){
        Vec x{};
        for(int j=0;j<d;j++){
            int r=radius[j];
            int a=int((uint64_t(word())*(2*r+1))>>32)-r;
            for(int i=0;i<n;i++)x[i]+=a*b[j][i];
        }
        if(preserves(b,d,x))return;
    }
    cerr<<"n="<<n<<" d="<<d<<" index="<<count_at[d]<<'\n';
    fail();
}

// Only for n=10. Every plane with D>=86 has a midpoint relation.
// Extend a three-dimensional space by all relevant midpoint relations.
void check_planes(const Basis& b,int den){
    if(24*den<10*86*86)return;
    ++wide;
    using Triple=array<I,3>;
    Triple diff[n*(n-1)/2];
    int m=0;
    for(int i=0;i<n;i++)for(int j=0;j<i;j++){
        Triple t;
        for(int h=0;h<3;h++)t[h]=b[h][i]-b[h][j];
        if(t<Triple{})for(I& x:t)x=-x;
        if(find(diff,diff+m,t)==diff+m)diff[m++]=t;
    }
    bool done[n][n][n]={};
    for(int r=1;r<m;r++)for(int s=0;s<r;s++){
        auto [a,c,e]=diff[r];
        auto [A,C,E]=diff[s];
        I x=c*E-e*C,y=e*A-a*E,z=a*C-c*A;
        Vec v;
        I lo=0,hi=0;
        for(int h=0;h<n;h++){
            v[h]=x*b[0][h]+y*b[1][h]+z*b[2][h];
            lo=min(lo,v[h]);hi=max(hi,v[h]);
        }
        assert(hi-lo<=64);
        if(hi-lo<43)continue;
        for(int i=0;i<n;i++){
            if(v[i]-lo<43 && hi-v[i]<43)continue;
            for(int j=0;j<n;j++)for(int k=j+1;k<n;k++){
                Row f{i,i,j,k};
                if(abs(f(v))<86 || done[i][j][k])continue;
                done[i][j][k]=true;
                Basis t=restrict_to(b,3,f);
                bool distinct=true;
                for(int h=0;h<n;h++)for(int l=0;l<h;l++)
                    if(t[0][h]==t[0][l] && t[1][h]==t[1][l])distinct=false;
                if(distinct){++count_at[2];certify(t,2);}
            }
        }
    }
}

// A weight depending only on the child projector, equivariant under permutations.
constexpr int prime=65537;
int inv[prime];
uint32_t label[prime];
bool maximal(Row f,const vector<Row>& prior,const Mat& q,int den,const Vec& y,I w){
    uint32_t score[n];
    for(int i=0;i<n;i++){
        I num=w*q[i][i]-y[i]*y[i];
        assert(num>=0 && num%den==0);
        score[i]=label[((num/den)*inv[w])%prime];
    }
    auto weight=[&](Row g)->uint32_t{
        return score[g.i]+score[g.j]+score[g.k]+score[g.l];
    };
    uint32_t top=weight(f);
    for(auto g:prior)if(weight(g)>top)return false;
    return true;
}

// q/den is the orthogonal projector. The bottom level may contain duplicates.
void visit(const Mat& q,int den,const Basis& b,int d){
    ++count_at[d];
    certify(b,d);
    if(d==last+1 && (parents++)%parts!=part)return;
    vector<Row> prior;
    if(d<=last+2)for(Row g:rows){
        int j=0;
        while(j<d && g(b[j])==0)++j;
        if(j==d)prior.push_back(g);
    }
    for(Row f:rows){
        Vec y;
        for(int i=0;i<n;i++)y[i]=f(q[i]);
        I w=f(y);
        if(!w)continue;
        assert(0<w && w<prime);
        if(!prior.empty() && !maximal(f,prior,q,den,y,w))continue;
        bool distinct=true;
        for(int i=0;i<n;i++)for(int j=0;j<i;j++)
            if(w*(q[i][i]+q[j][j]-2*q[i][j])==(y[i]-y[j])*(y[i]-y[j]))distinct=false;
        if(!distinct)continue;
        if(d==last+1){
            Basis t=restrict_to(b,d,f);
            ++count_at[last];
            certify(t,last);
            if constexpr(planes)check_planes(t,int(w));
        }else{
            Mat z;
            for(int i=0;i<n;i++)for(int j=0;j<=i;j++){
                I num=w*q[i][j]-y[i]*y[j];
                assert(num%den==0 && abs(num/den)<=w);
                z[i][j]=z[j][i]=int(num/den);
            }
            if(first(z,int(w),d-1))visit(z,int(w),restrict_to(b,d,f),d-1);
        }
    }
}
int main(int argc,char** argv){
    if(argc==3){part=atoi(argv[1]);parts=atoi(argv[2]);}
    assert((argc==1 || argc==3) && part>=0 && part<parts);
    inv[1]=1;
    for(int i=2;i<prime;i++)inv[i]=int(prime-I(prime/i)*inv[prime%i]%prime);
    for(auto& h:label)h=word();
    for(int a=0;a<n;a++)for(int b=a;b<n;b++)
        for(int c=a+1;c<n;c++)for(int d=c;d<n;d++)
            if(b!=c && b!=d && (a!=b || c!=d))rows.push_back({a,b,c,d});
    Mat q{};
    Basis b{};
    for(int i=0;i<n;i++)q[i][i]=1;
    for(int i=0;i<n-1;i++)b[i][i+1]=1;
    visit(q,1,b,n-1);
    cout<<"n="<<n<<" part="<<part<<"/"<<parts<<"\n";
    for(int i=n-1;i>=MIN_DIM;i--)cout<<"d="<<i<<" checks="<<count_at[i]<<"\n";
    if constexpr(planes)cout<<"past Gram test="<<wide<<"\n";
}
```

</details>

<details>
<summary>Reference output in order of size and part</summary>

```text
n=7 part=0/1
d=6 checks=1
d=5 checks=2
d=4 checks=16
d=3 checks=148
d=2 checks=4645
n=8 part=0/1
d=7 checks=1
d=6 checks=2
d=5 checks=17
d=4 checks=213
d=3 checks=3315
d=2 checks=141047
n=9 part=0/1
d=8 checks=1
d=7 checks=2
d=6 checks=17
d=5 checks=242
d=4 checks=5693
d=3 checks=133127
d=2 checks=7660687
n=10 part=0/4
d=9 checks=1
d=8 checks=2
d=7 checks=17
d=6 checks=252
d=5 checks=7177
d=4 checks=272177
d=3 checks=7511518
d=2 checks=16090838
past Gram test=3225574
n=10 part=1/4
d=9 checks=1
d=8 checks=2
d=7 checks=17
d=6 checks=252
d=5 checks=7177
d=4 checks=272177
d=3 checks=7511476
d=2 checks=16103403
past Gram test=3226815
n=10 part=2/4
d=9 checks=1
d=8 checks=2
d=7 checks=17
d=6 checks=252
d=5 checks=7177
d=4 checks=272177
d=3 checks=7503968
d=2 checks=16056093
past Gram test=3224099
n=10 part=3/4
d=9 checks=1
d=8 checks=2
d=7 checks=17
d=6 checks=252
d=5 checks=7177
d=4 checks=272177
d=3 checks=7506543
d=2 checks=16210494
past Gram test=3226684
n=11 part=0/1
d=10 checks=1
d=9 checks=2
d=8 checks=17
d=7 checks=254
d=6 checks=7777
d=5 checks=1889419
n=12 part=0/1
d=11 checks=1
d=10 checks=2
d=9 checks=17
d=8 checks=255
d=7 checks=132751
```

</details>
