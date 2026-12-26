# All fixed moments of the full count

In the [pointwise estimate](through.md) we covered many marked vertices by a bounded number of paths in a moment sense. We now count only the marked vertices with a large local time error. This gives
$$
 \|f(r)\|_p\le C_p r^{1/3}\quad (r\ge2,\ 1\le p<\infty)
 \tag{19}
$$
including every return across the circle. The main obstacle is that the paths to be counted are selected from the same random weights that define the errors.

## 1. Local errors

Take a dyadic integer $s=2^j\ge1$. Say a site $x$ is bad at $s$ if either of the following tests fails in the lattice square $x+[-Ls,Ls]^2$ for a large fixed integer $L$.

* For all pairs of sites within Euclidean distance $10s$ of $x$, the passage time using paths confined to the square differs from the time norm by at most $s^{1/2}$.
* Every path from within distance $10s$ of $x$ to the inner boundary of the square, staying in the square, costs more than $C_1s$.

Choose $C_1>20\max_{|e|=1}\nu(e)+1$. On success the same error bound therefore holds for unrestricted times. For every $x$,
$$
 \Pr(x\text{ bad at }s)\le C\exp(-c s^{1/12}).
$$
Indeed the point tails and a union bound give this for the unrestricted error, since $s^{1/2}/s^{1/3}=s^{1/6}$. The boundary failure has probability at most $C\exp(-cs)$ for large fixed $L$ by the negative-exponential path count in the [overview](README.md), since a simple path to the boundary has at least $(L-10)s$ steps. Unrestricted success and boundary success imply confined success. Enlarging constants covers small $s$. These bad-site events depend only on weights in their squares.

## 2. A path cannot collect too many bad sites

For any fixed $a>0$, any scale $R\ge2$ and the same $C_0$ as in [the pointwise proof](through.md), let $Z_s$ be the maximum number of distinct sites bad at $s$ on any lattice path of at most $C_0 R$ steps intersecting the disk of radius $R$ about zero. We claim
$$
 \|Z_s\|_2\le C_a R s^{-a}. \tag{20}
$$

Choose an integer $b>a+3$ and put $l=s^b$. Suppose $R\ge l$. Tile the lattice by squares of side $l$ (half-open on the lattice). Each such path meets a connected set of at most $C R/l$ tiles in the nearest-neighbor tile graph. Indeed each successive piece of at most $l$ steps meets at most a fixed number of tiles. The first tile can be taken from $O((R/l)^2)$ choices meeting the disk. Walking around a spanning tree encodes a connected set of size $j$ containing a specified tile by a walk of length $2(j-1)$. Hence the number of possible tile sets is at most $\exp(C'R/l)$.

For a fixed such set, color its lattice sites by both coordinates modulo $2Ls+2$, using $J\le C_L s^2$ colors. Within each color the events are independent. If $B$ counts all bad sites in the set and $B_i$ counts those of color $i$, Hölder's inequality gives
$$
 \mathbb E e^{B/J}\le \prod_{i=1}^J(\mathbb E e^{B_i})^{1/J}
 \le \exp\big(C (R/l) l^2 e^{-c s^{1/12}}\big)
 \le \exp(C_b R/l).
$$
Here each tile has $l^2$ sites. Exponential Markov and the set count now give
$\Pr(Z_s>J(C_b'R/l+u))\le e^{-u}$ for $u\ge0$. This gives $\|Z_s\|_2\le C_b s^2 R/l$.

For $R<l$ all candidate sites are within $(C_0+1)R$ of zero. The probability of any bad site there is at most $C l^2 e^{-c s^{1/12}}$. Use $Z_s\le C_0 R+1$ to conclude (20).

## 3. Large errors at a highway vertex

Write $U(x)$ for the maximum of 1 and the largest bad dyadic scale at $x$, using 1 also if there is none. It is finite simultaneously at all sites almost surely. For any nonzero lattice vector $v$ and any $a>0$,
$$
 \mathbb E\big[\mathbf1_{\{v\text{ on a ray from zero}\}}\,U(v)^a\big]
 \le C_a |v|^{-2/3}. \tag{21}
$$

To see this, first fix a dyadic scale $s$. In [the translated construction](through.md) with $R=|v|$, count only marks at sites bad at $s$. Use the same cover of **all** marks. On the retained event the restricted count is at most $N^2 Z_s$, since each path of the cover meets the disk, and its expected contribution is at most $C_b R s^{-b}$ by (20) and the uniform fourth moment of $N$, for any $b>0$. On the discarded event, of probability at most $C_m R^{-m}$ for every $m$, sum the bad-site probabilities intersected with that event using Cauchy–Schwarz. This costs at most $C_m|S|R^{-m/2} e^{-c s^{1/12}}$, which is also at most $C_b R s^{-b}$ for $m$ large. Divide by $|S|$ and use translation invariance. A ray through $v$ suffices for the mark condition. This proves a bound $C_b R^{-2/3}s^{-b}$ for the joint probability. For bounded $R$ use the bad-site bound directly. Summing with weights $s^a$ for $b>a$, and including [the unweighted bound (17)](through.md), proves (21).

## 4. Returns after a first contact

Let $x$ be the forward endpoint of a first contact, of radius in $[r,r+1]$. Let $y$ be the forward endpoint of any later contact on a continuing ray. Then
$$
 |x-y|\le C U(x). \tag{22}
$$
Write $d=|x-y|>0$. It suffices to treat large $r,d$ and assume $U(x)<d/4$. We will obtain a contradiction.

First $d<r/2$ for sufficiently large $r$. Otherwise use the dyadic scale $s\in[r,2r)$, which exceeds $U(x)$ since $d\le2r+2$. The triple $0,x,y$ on the geodesic gives $\nu(x)+\nu(y-x)-\nu(y)\le3\sqrt s$. But $|\widehat x-\widehat y|$ is bounded below by a positive constant because their radii differ by at most two and $d\ge r/2$. Apply [the supporting estimate (2)](README.md) with direction $\widehat y$ to see that the left side is at least $cr$.

Now follow the ray backwards from $y$, beginning the comparisons at $x$ and ending at zero. After $x$ take the first vertex to reach distance $2d$ from $y$, then $4d$, and so on for powers strictly below $|y|$, appending zero as the final point. The $i$-th consecutive comparison, starting at $i=0$, uses distances at least $2^i d$ and at most $2^{i+1}d+1$ from $y$. For $s\in[2^i d,2^{i+1}d)$ dyadic, all three vertices including $y$ lie within $10s$ of $x$, and $s>U(x)$. The triangle excess of the three norms is at most $3\sqrt s$. As in [the alignment argument (8)](count.md), the difference between the directions from $y$ is at most $C(2^i d)^{-1/4}$. Summing gives
$$
 |\widehat{y-x}-\widehat y|\le C d^{-1/4}.
$$
But $\widehat{y-x}\cdot\widehat y\le d/(2|y|)+2/d$ because the radii differ by at most two and $|x|\le r+1$, $|y|\ge r-1$ (equivalently use $|y|^2-|x|^2\le4|y|$). This contradicts large $d$ and $d<r/2$, proving (22).

Assign every contact to the first contact on its geodesic. The number $d_x$ assigned to one first contact is at most $C U(x)$. Indeed all their forward endpoints lie in the radius-one annulus about $r$ and within $CU(x)$ of $x$. Unit-square comparison as in [the crossing count](count.md) gives the bound, using the whole annulus if $U(x)$ is comparable to or larger than $r$. Distinct first contacts have distinct forward endpoints in the rooted tree.

For $p\ge1$, with $F=F(r)$ the first-contact count,
$$
 \mathbb E f(r)^p
 \le \mathbb E\left[F^{p-1}\sum_x d_x^p\right]
 \le \left(\mathbb E F^{2p-1}\right)^{1/2}
      \left(\mathbb E \sum_x d_x^{2p}\right)^{1/2}.
$$
The sums are over first-contact endpoints. This uses Hölder for the sum and then Cauchy–Schwarz on the probability space with counting measure over endpoints. The first expectation on the right is at most $C_p r^{(2p-1)/3}$ by [the first-contact bound (16)](sharp.md). For the second, sum (21) with $a=2p$ over the $O(r)$ candidate sites to get $C_p r^{1/3}$. This proves (19). Together with the lower bound for $\mathbb E F$ it gives matching orders in each of these norms.
