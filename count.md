# Counting branches and repeated circle crossings

Fix a large integer $R$ and any $M>0$. We prove (1) of the [statement](README.md) with constants depending on $M$. The probabilistic events below do not require a radius to be selected in advance.

## 1. Alignment of geodesic segments

With probability at least $1-C R^{-M}$ we have, for every $t=2^j R$, $j\ge0$, and every pair of lattice points $x,y$ of Euclidean norms at most $12t$,
$$
 |T(x,y)-\nu(y-x)|\le C_M(\log t)^2 |x-y|^{1/3}.
 \tag{7}
$$
This follows by the point tails at parameter $(M+7)\log t$, a union bound over $O(t^4)$ pairs and summation over $j$.

On this event take three such vertices $x,z,y$ in order on a geodesic. Write $a=z-x$, $b=y-z$, with $a\ne0$ and $a+b\ne0$. Taking $e=\widehat{a+b}$, the triangle excess for $\nu$ bounds $\nu(a)-L_e(a)$ from above, by linearity and the support inequality for $b$. By (2), additivity of passage times along the geodesic and (7),
$$
 c |a|\,|\widehat a-\widehat{a+b}|^2
 \le \nu(a)+\nu(b)-\nu(a+b)
 \le C_M(\log t)^2 (|a|+|b|)^{1/3}.
 \tag{8}
$$
The intervening paths need not stay in the ball.

## 2. A lower bound for all radii

Fix any real $r\in[R,2R]$ and a vertex $v$ with $|v|\ge2r$. On the path from 0 to $v$ take the first vertex $z_j$ at distance at least $2^j r$ for each $2^j r\le |v|$. Its distance is at most $2^j r+1$. The points occur in order and we end the list with $v$. By (8) from the origin at scale $t=2^jR$, successive directions differ by at most
$C_M(2^j R)^{-1/3}\log(2^j R)$, also for the final comparison to $v$. Hence
$$
 |\widehat z_0-\widehat v|\le C_M R^{-1/3}\log R .
 \tag{9}
$$

For any direction choose distinct vertices tending to infinity in that limiting direction. Some particular first crossing edge into a vertex $z_0$ occurs infinitely often, since there are finitely many possible edges at this radius. It is a highway edge. By (9) the directions of the outer endpoints of these highway edges cover the unit circle within $C_M R^{-1/3}\log R$. Each covers an arc of at most a constant times that error. This gives the lower bound in (1).

## 3. Repeated intersections on one line of descent

Suppose $u,v$ occur in this order on the same ray from 0, with both radii within one of $r$. We claim
$$
 |u-v|\le C_M(\log R)^3 . \tag{10}
$$
It is important that this is a local bound, much smaller than the transverse scale in (9).

Assume $d=|u-v|>0$. First (8) from 0 gives $|\widehat u-\widehat v|\le C_M R^{-1/3}\log R$, so $d\le C_M R^{2/3}\log R=o(R)$. Now follow the path backwards from $v$, starting the comparisons at $u$. After $u$ take the first subsequent vertex reaching distance $2d$ from $v$, then $4d$, and so on for levels strictly below $|v|$. Finish at 0. All the selected vertices lie within $12R$ of 0. At each step the old distance from $v$ is at least $2^i d$ and the new one at most $2^{i+1}d+1$, starting with $i=0$. If a step repeats a vertex it contributes zero. Applying (8) with $x=v$ and $t=R$ at every step gives, on summing,
$$
 \left|\widehat{v-u}-\widehat v\right|
 \le C_M(\log R)d^{-1/3}.
$$
But
$$
 \widehat{v-u}\cdot\widehat v
 =\frac{d^2+|v|^2-|u|^2}{2d|v|}
 \le \frac{d}{2|v|}+\frac2d .
$$
For $d\ge8$ and large $R$ this is at most $1/2$. This proves (10).

Call a highway edge a first contact if it is the first edge meeting the circle on its path from 0. For every other highway edge meeting it, the two edges lie on a ray with such a first contact as ancestor. Apply (10) to the forward endpoints of the two edges. Thus all edges assigned to one first contact have an endpoint in a ball of radius $C_M(\log R)^3$ about that contact and within distance one in radius of $r$. There are at most $C_M(\log R)^3$ such lattice sites. Indeed the disjoint unit squares centered there are contained in an annulus of bounded thickness and an angular sector of size $O_M((\log R)^3/R)$. Multiplying by four bounds the number of incident edges. This treatment includes edges touching the circle at a vertex.

It remains to bound the number of first contacts. Distinct first contacts are incomparable in the rooted tree. Choose one continuing ray for each. After the first contacts these rays are pairwise disjoint, since two paths in a rooted tree cannot merge after diverging.

## 4. Finding a fast part on each ray

For the forward endpoint $z$ of each first contact, choose signed coordinates with $z_1>0$ and $|z_2|\le z_1$. Round $z_2/z_1$ to a deterministic mesh of $[-1,1]$ of spacing at most $R^{-1/3}$ and cardinality $O(R^{1/3})$. Denote the rounded value by $m$ and put $e=\widehat{(1,m)}$. By (8) with $x=0$, every subsequent vertex $w$ of the ray with $3R\le |w|\le 10R$ satisfies
$$
 |\widehat w-e|\le C_M R^{-1/3}\log R,\qquad
 |w_2-m w_1|\le C_M R^{2/3}\log R . \tag{11}
$$
In particular, at its first visit to distance at least $9R$ after $z$, the ray has first coordinate greater than $4R$ since $e_1\ge1/\sqrt2$.

Split the integer interval $[3R,4R]$ into $J=\lceil K(\log R)^3\rceil$ subintervals of lengths $s_i$ differing by at most one, with $K$ a large fixed constant. Write the successive boundary columns as $x_0,\dots,x_J$. Let $w_i$ be the first vertex on column $x_i$ after $z$. They appear in order before the visit to distance $9R$ and obey (11). The vector $w_J-w_0$ has first coordinate $R$ and second coordinate $mR+O_M(R^{2/3}\log R)$. By (2) and (7),
$$
 T(w_0,w_J)-L_e(w_J-w_0)\le C_M R^{1/3}(\log R)^2 .
 \tag{12}
$$

The left side is exactly the sum of the corresponding excesses on the $J$ successive portions, even if the ray backtracks. If none were fast at the threshold in [the disjoint-path bound](fast.md), this sum would be at least
$$
 b\sum_{i=1}^J s_i^{1/3}\ \ge\ 2^{-1/3} b J^{2/3} R^{1/3}.
$$
Take $K$ large enough to contradict (12). The constants of (12) are independent of $K$. Thus we can assign to each ray one fast portion.

## 5. Counting the possibilities

For each signed coordinate system, mesh slope and subinterval of length $s_i$, cover the rows in (11) at each of its two boundary columns by deterministic intervals of at most $\lfloor\eta s_i^{2/3}\rfloor$ sites, where $\eta$ is from (5). For large $R$ this takes at most
$$
 C_M\left(1+\frac{R^{2/3}\log R}{s_i^{2/3}}\right)
 \le C_M(\log R)^3
$$
intervals on each side. All interval pairs on the two sides together, over all coordinate systems, mesh slopes and subintervals, number at most
$$
 C_M R^{1/3}(\log R)^9 .
$$

By (6) and a union bound, except on an event of probability at most $C R^{-M}$ none of these pairs admits more than $C_M\log R$ edge-disjoint fast paths for its assigned supporting form. This estimate is unconditional. Intersect it with (7). For any $r\in[R,2R]$, the previously selected fast portions for that radius are edge-disjoint. Consequently the number of first contacts is at most $C_M R^{1/3}(\log R)^{10}$, simultaneously for all these radii. By §3 this proves the upper bound in (1).

Apply Borel–Cantelli at dyadic $R$ to obtain the almost-sure exponent. Deterministically $f(r)\le C R$ in the same interval, by counting unit squares in an annulus of bounded thickness. Taking $M>p+1$ makes the exceptional event negligible in the upper bound for the $p$-th moment. The high-probability lower bound gives the corresponding moment lower bound. This completes the proof.
