# Local control at the natural transverse scale

Use the [point inputs and support inequality (2)](README.md) and [the disjoint-path bound (6)](fast.md). Centers and directions of all test regions in this argument are deterministic. Bounds in every fixed finite moment norm are uniform over their choices. The radius $R$ can be real. Take $R\ge2$.

## 1. Uniform time errors in a corridor

Let $o\in\mathbb R^2$, $e$ a Euclidean unit vector, $D\ge1$ fixed and $K\ge1$. Define
$$
 \mathcal B=\{x\in\mathbb Z^2:|x-o|\le DR,\quad
       \operatorname{dist}(x-o,\mathbb R e)\le K R^{2/3}\}.
$$
For each $p\ge1$ and $\epsilon>0$,
$$
 \left\|\max_{x,y\in\mathcal B}
  |T(x,y)-\nu(y-x)|\right\|_p
 \le C_{D,p,\epsilon} K^\epsilon R^{1/3}.
 \tag{13}
$$
In particular for the pairs with $(y-x)\cdot e\ge cR$ for a fixed $c>0$, replacing $\nu(y-x)$ by $L_e(y-x)$ costs at most $C_c K^2 R^{1/3}$ extra by (2). In signed coordinates with $e=\widehat{(1,m)}$, $|m|\le1$, the same conclusion holds when just the first coordinate of the displacement $v=y-x$ is at least $cR$. Indeed $|\widehat v-e|\le 2|v_2-mv_1|/|v|$ by comparing $v$ with $v_1(1,m)$, and $|v_2-mv_1|\le 2\sqrt2 K R^{2/3}$.

**A fixed target.** Work in signed coordinates with slope $|m|\le1$ and write $L=L_{\widehat{(1,m)}}$. At any scale $S\ge1$, suppose the lattice target $v$ and a set of lattice sites $x$ satisfy
$$
 cS\le v_1-x_1\le CS,\qquad
 |v_2-x_2-m(v_1-x_1)|\le C S^{2/3}.
$$
Then the maximum of $(T(x,v)-L(v-x))_+$ has every fixed $L^p$ norm at most $C_p S^{1/3}$ with constants also depending on $c,C$. This is a tilted version of the [uniform target estimate for PC-8772](https://github.com/JD-AI-Research-Labs/physics-commons-pc8772/blob/9a262285c67aa65f1fd46c237b5cc61c5eb0e3e8/boxes.md). Here are details accounting for the two spatial coordinates.

For large $S$ take dyadic $1\le r\le r_0$ with $cS/32\le r_0\le cS/16$. For $x=(x_1,x_2)$ take the successive sites
$$
 a_r=r\lceil x_1/r\rceil+4r,\qquad
 x_r^*=\left(a_r,\left\lfloor ma_r+d_r\left\lfloor(x_2-mx_1)/d_r\right\rfloor\right\rfloor\right),
 \quad d_r=\lceil r^{2/3}\rceil .
$$
Each increment from $r$ to $2r$ has first coordinate between $3r$ and $6r$ and second coordinate differing from $m$ times the first by $O(r^{2/3})$. At scale $r$ there are at most $C'(S/r)^{5/3}$ ordered pairs since the two grid coordinates have $O(S/r)$ and $O((S/r)^{2/3})$ choices and each pair of labels has boundedly many successors. Include the initial step at unit scale and the final one at scale comparable to $S$. Use (3), take maxima by summing $p$-th moments and add the bounds over dyadic scales. The resulting sum of $C_p(S/r)^{5/(3p)}r^{1/3}$ is $O(S^{1/3})$ for $p>5$. Bounded $S$ and smaller moments follow directly. Inversion and reversal give the same estimate from a target behind the set.

**Two separated cells.** Consider two cells of longitudinal size at most $S/16$ in the first coordinate and size at most $S^{2/3}$ in the coordinate $x_2-mx_1$. Suppose every displacement from the first to the second has first coordinate between $cS$ and $CS$ and second coordinate within $CS^{2/3}$ of $m$ times the first. The maximum absolute error from $L(y-x)$ over pairs $x,y$ in the respective cells then has $L^p$ norm at most $C_p S^{1/3}$. Indeed choose one fixed lattice target longitudinally halfway between the cells, with tilted transverse coordinate within $O(S^{2/3})$ of both, rounding to a lattice point. Apply the fixed-target estimate to the two joins for the upper bound. For the lower bound choose two exterior targets $a,d$ in the same tilted strip at longitudinal distances of order $S$ before and after the cells. Subtract the joins to them from $T(a,d)$, using (3) for that pair. All joins have positive first displacement comparable to $S$ for large $S$. Bounded $S$ needs only boundedly many point estimates. By (2) we have the same maximum bound for the error from $\nu(y-x)$.

**All pairs.** Group distinct pairs by dyadic distance $S/2<|x-y|\le S$, with $S\ge1$ and $S\le4DR$. Choose a nearest direction $f$ to $\widehat{y-x}$ on a regular angular mesh of step comparable to $S^{-1/3}$, with a sufficiently small absolute factor. Put $B=\max(1,R/S)$. There are at most $C_D K B^{2/3}$ possible mesh directions. Indeed the angle to one of $\pm e$ is at most $C K R^{2/3}/S$ before rounding, since the total transverse displacement is at most $2K R^{2/3}$.

For each such $f$ use signed axes making $f=\widehat{(1,m)}$ with $|m|\le1$. Partition the plane into cells as above, with side lengths $S/16$ and $S^{2/3}$ in the two specified coordinates. A pair selecting $f$ has first displacement at least $S/4$ and tilted transverse difference at most $C S^{2/3}$. Thus its entire pair of cells satisfies the hypotheses just proved, with uniform constants.

The first coordinate ranges over an interval of length $O_D(R)$. The transverse coordinate $x_2-mx_1$ ranges over an interval of length at most
$$
 C_D\bigl(KR^{2/3}+R(KR^{2/3}/S+S^{-1/3})\bigr)
 \le C'_D K R^{2/3} B,
$$
by the angle bound. Thus there are at most $C_D B$ longitudinal labels and $C_D K B^{5/3}$ transverse labels. Squaring the cell count and including the direction choices gives at most $C_D K^3 B^6$ pairs of cells with a direction attached. For any $q\ge p$ the $L^p$ norm of the maximum at this scale is bounded by the $L^q$ norm, at most
$$
 C_{D,q} K^{3/q} B^{6/q} S^{1/3}.
$$
Choose $q>18$ and $3/q\le\epsilon$. The dyadic sum proves (13).

## 2. Number of disjoint geodesics through a corridor

Use $\mathcal B$ of §1 with $e=\widehat{(1,m)}$ in signed coordinates, $|m|\le1$. For fixed $c>0$ let $N(\mathcal B,c)$ be the largest size of a family of pairwise edge-disjoint finite geodesics with the following properties. Orient each from left to right. Its two endpoints are in $\mathcal B$ with first coordinates differing by at least $cR$. On each integer column between its endpoint columns, including both, its first visit must be in $\mathcal B$. Other vertices may go anywhere. Then for all fixed $p\ge1$,
$$
 \|N(\mathcal B,c)\|_p\le C_{D,c,p} K^{10}. \tag{14}
$$

There are $O_{D,c}(1)$ deterministic column intervals, each of length comparable to $R$, such that the horizontal span of each qualifying geodesic contains one of them. For large $R$ use consecutive grid intervals of integer length $\lfloor cR/3\rfloor$ covering the allowed range. Consider one such interval. The geodesic between the first visits to its two end columns is still minimizing and its first visits to all intermediate columns are those of the original path.

For $t\ge1$ set $H=Kt$. Except with probability $C_q t^{-q}$ for any fixed $q$, the excess over $L_e$ for all such subpaths is at most $C_{D,c}H^2 R^{1/3}$ by (13) with $\epsilon=1$ and Markov's inequality. Subdivide the interval into $J=\lceil C_0 H^3\rceil$ integer subintervals of lengths $s_i$ differing by at most one. Here $C_0$ is a sufficiently large fixed constant. If $R<C_1 H^3$ for a large fixed $C_1$, the deterministic bound $N(\mathcal B,c)\le C_{D,c}R$ suffices for the tail estimate below. Indeed every qualifying path crosses one of the fixed intervals and the number of possible first-visit sites on its left column is $O_D(R)$, each of degree four. This also handles bounded $R$ by enlarging constants. Otherwise the lengths are comparable to $R/J$ and large enough for (5).

By telescoping excesses between first column visits, one of the portions on these subintervals must be fast as in (6). Otherwise the total excess is at least $b\sum_i s_i^{1/3}\ge c' b J^{2/3}R^{1/3}$, too large by the choice of $C_0$. On a column the allowed range has width $O(K R^{2/3})$ in the second coordinate. It can be covered deterministically by $O(KJ^{2/3})$ intervals of at most $\lfloor\eta s_i^{2/3}\rfloor$ sites. Hence the number of relevant pairs of intervals, summed over all subintervals, is $O(K^2J^{7/3})=O(H^9)$. By (6), the probability that any such pair admits more than $H$ edge-disjoint fast paths is at most $C H^9 e^{-c' H}$. The pair tests are unconditional, and no union over geodesics is used. It follows that
$$
 \Pr\bigl(N(\mathcal B,c)>C_{D,c}(Kt)^{10}\bigr)
 \le C_{D,c,q}t^{-q}
$$
for arbitrarily large $q$. Integration gives (14).

## 3. Transitions between two angular cells

For a fixed lattice origin $o$ and Euclidean unit vectors $e,e'$, consider sites $z,w$ with
$$
 R\le |z-o|\le R+1,\quad
 3R/2\le |w-o|\le10R,\quad
 |\widehat{z-o}-e|\le R^{-1/3},\quad
 |\widehat{w-o}-e'|\le R^{-1/3}.
$$
For every fixed $p\ge1$,
$$
 \Pr\bigl(\text{some such }z,w\text{ satisfy }T(o,w)=T(o,z)+T(z,w)\bigr)
 \le C_p (1+R^{1/3}|e-e'|)^{-p}. \tag{15}
$$
Changing the fixed angular width factors only changes constants.

By translation take $o=0$. Let $a,d$ be nearest lattice sites to $Re/2,12Re'$ respectively. Put $L=L_e$, $L'=L_{e'}$. From (13) with bounded $K$ applied to the two separate corridors, (2), and the point estimate for $T(a,d)$, the following inequalities hold simultaneously for all the indicated sites, with a single nonnegative random variable $W$ having every fixed moment bounded uniformly.
$$
\begin{aligned}
 T(0,z)&\ge L(z)-WR^{1/3},&
 T(0,w)&\le L'(w)+WR^{1/3},\\
 T(a,z)&\le L(z-a)+WR^{1/3},&
 T(w,d)&\le L'(d-w)+WR^{1/3},\\
 T(a,d)&\ge L'(d-a)-WR^{1/3}.
\end{aligned}
$$
Here the upper bounds use displacements of longitudinal size comparable to $R$ in the appropriate corridor. For an ordered pair on a geodesic, use
$$
 T(z,w)\ge T(a,d)-T(a,z)-T(w,d).
$$
The linear terms cancel to give $L(a)-L'(a)\le5WR^{1/3}$. By (2) and the bounded rounding error the left side is at least $cR|e-e'|^2-C$. Markov's inequality proves (15).

## 4. Sharp bounds for first contacts

Let $F(R)$ count the highway edges that are first contacts with the circle as defined in [the counting argument](count.md). For all $p\ge1$,
$$
 c R^{1/3}\le \mathbb E F(R)
 \le \|F(R)\|_p\le C_p R^{1/3}. \tag{16}
$$

For the upper bound cover the directions of the forward endpoints $z$ of first contacts by a regular mesh with spacing comparable to $R^{-1/3}$ and covering radius at most $R^{-1/3}$. These endpoints have radius in $[R,R+1]$. Fix one mesh direction $e$ and choose signed coordinates with $e=\widehat{(1,m)}$, $|m|\le1$. Let $F_e$ count the first contacts in this cell. From each choose a continuing ray. The continuations are disjoint by the tree property.

Let $B_e$ be the maximum of 1 and $R^{1/3}|\widehat w-e|$ over all $w$ in the radius range $[3R,10R]$ on any such continuation. In (15), cover $w$ by an angular mesh as well. There are boundedly many cells at scaled distance between each consecutive pair of integers from $e$ when using angular distance, which is comparable to chord distance. Thus summing (15) gives $\Pr(B_e>t)\le C_q t^{-q}$ for any fixed $q$ and $t\ge1$.

If $B_e\le c_0 R^{1/3}$ for a sufficiently small absolute $c_0$, every continuation reaches column $\lceil4R\rceil$ before first reaching distance $9R$. Take its portion between first visits to columns $\lceil3R\rceil$ and $\lceil4R\rceil$. For the intermediate columns the first visits are all at distances in $[3R,10R]$. Thus on $B_e\le K$ as well, these paths qualify for (14) with $D=10$, $c=1/2$ and transverse factor $10K$. On each dyadic class $K/2<B_e\le K$ up to the small-angle cutoff, use (14) at $2p$ and Hölder's inequality to bound the $L^p$ norm of the restricted count by
$$
 C_p K^{10}\Pr(B_e>K/2)^{1/(2p)} .
$$
The sum is bounded by the arbitrary polynomial tails. Above the cutoff the deterministic $O(R)$ bound suffices by the same tails. Hence $\|F_e\|_p\le C_p$ uniformly, and summation over the mesh proves the upper bound.

For the lower bound fix a direction $e$ and $H\ge1$. At scales $R_j=2^j R$ consider angular tolerances in chord distance
$$
 \delta_j=H\,2^{j/6}R_j^{-1/3},
 \qquad \delta_{j+1}=2^{-1/6}\delta_j .
$$
A forbidden transition at scale $j$ is an ordered pair $z,w$ on a geodesic from 0 with $R_j\le |z|\le R_j+1$, $3R_j/2\le |w|\le 10R_j$, $|\widehat z-e|>\delta_j$ and $|\widehat w-e|\le\delta_{j+1}$. Its probability is bounded by $C_q(H\,2^{j/6})^{-q}$ for every fixed $q$. Indeed use a regular mesh of step $c_1 R_j^{-1/3}$ with $c_1$ small compared with $1-2^{-1/6}$. The allowed $w$ use at most $C H\,2^{j/6}$ mesh cells. The cells for forbidden $z$ are at scaled distances at least $c H\,2^{j/6}$ from the cell for $w$. Sum (15) with a sufficiently high power over these distances and the cells for $w$.

Summing over $j\ge0$, with probability at least $1-C_q H^{-q}$ no forbidden transition occurs. On that event take geodesics to lattice vertices nearest to $2R_j e$ for arbitrarily large $j$. Their endpoint directions satisfy the tolerance $\delta_{j+1}$. Descend from the endpoint through the first crossings at radii $R_j,R_{j-1},\dots,R$. Each pair lies in the prescribed radial ranges, so the first crossing at $R$ has forward direction from the origin within $\delta_0$ of $e$. A particular first edge occurs infinitely often and is therefore a highway edge.

Fix $H$ large enough for the probability to be at least $1/2$. Apply this separately in at least $c R^{1/3}/H$ directions separated by more than $2\delta_0$, for large $R$. Each successful direction supplies a distinct first contact, giving the expectation lower bound by linearity. Independence of directions is unnecessary.
