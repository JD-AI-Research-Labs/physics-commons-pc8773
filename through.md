# A pointwise estimate, including repeated crossings

Assume the [law and three inputs of the theorem](README.md). We use the [two corridor estimates (13) and (14)](sharp.md). In particular all moments below are bounded uniformly in the chosen direction. Write $\Gamma(x,z)$ for the unique shortest path, including its vertices.

**Pointwise bound.** For any nonzero lattice vector $v$ and $R=|v|$,
$$
 \Pr\bigl(\exists z:\ |z-v|\ge R/2,\ v\in\Gamma(0,z)\bigr)
 \le C R^{-2/3}. \tag{17}
$$
This includes the event that the highway tree from 0 visits $v$. It also bounds the probability that a prescribed geodesic visits a given interior vertex with both Euclidean end distances at least $R$, by choosing the closer end as origin. For the latter application $R$ can denote any lower bound on both distances. This is related to the [Benjamini–Kalai–Schramm midpoint question discussed by Dembin, Elboim and Peled](https://arxiv.org/pdf/2204.02332). We make no matching pointwise lower-bound claim.

A vertex may be visited by many different geodesics. The central observation is that two paths using the same two narrow slabs have a common middle segment if they meet in each of the slabs, in order. Planarity lets us count the contributions of all paths using just the disjoint-path bound on each side.

## 1. Translate the observation point

Take $R$ large and $e=v/R$, with signed coordinates chosen so $e_1\ge1/\sqrt 2$. Let
$$
 S=\{y\in\mathbb Z^2: |y_1|\le R/100,\
 \operatorname{dist}(y,\mathbb R e)\le R^{2/3}\}.
$$
Then $|S|\ge cR^{5/3}$ and $|y|\le R/20$ for all large $R$. For each $y\in S$, set $x=y-v$. Mark $y$ when some geodesic starting at $x$ passes through $y$ and continues to distance at least $R/2$ from $y$. Truncate such a path at its first vertex $z$ after $y$ at distance at least $R/2$ from $y$. Thus $|z-y|\le R/2+1$. The probability of a mark is the left side of (17) for every $y$. We will bound the expected number of marks by $CR$.

With probability at least $1-C\exp(-cR)$ all the truncated geodesics have at most $C_0R$ edges for a fixed sufficiently large $C_0$. Indeed the coordinate paths for all possible endpoint pairs have passage time at most $C'R$ except with exponentially small probability, by the finite exponential moment and a union bound over polynomially many pairs. The negative-exponential path count in the [overview](README.md) with budget $C'R$ then excludes all longer simple paths of such cost starting at any of the possible initial sites. On the exceptional event we can bound the number of marks by $|S|$.

## 2. Two separated crossings

Take $D>C_0+5$ and let $\mathcal B_K$ be the [corridor of (13)](sharp.md) with this $D$, origin zero and direction $e$. For a single random variable $H\ge1$ with every fixed moment bounded uniformly in $v$, we have simultaneously for all $K\ge1$
$$
 \max_{a,b\in\mathcal B_K}|T(a,b)-\nu(b-a)|
 \le H K R^{1/3}.
$$
Indeed use one plus twice the sum of the maxima divided by $2^j R^{1/3}$ at $K=2^j$, $j\ge0$. The moment bounds follow from (13) with $\epsilon=1/2$.

Consider a truncated geodesic on the length event of §1. For a vertex $w$ before $y$ put $u=y-w$. For one after $y$ put $u=w-y$. We claim that for $|u|\ge R/25$,
$$
 |\widehat u-e|\le C H R^{-1/3}. \tag{18}
$$
Write $h=|\widehat u-e|$. All three sites $x,y,w$ are in $\mathcal B_K$ with $K=1+C_0 R^{1/3}h$. In the first case the triangle excess for the geodesic from $x$ to $y$ through $w$ is at least $\nu(u)-L_e(u)\ge cRh^2$ by (2). In the second case the excess for the geodesic from $x$ to $w$ through $y$ is
$$
 \nu(v)+\nu(u)-\nu(v+u)\ge cRh^2 .
$$
Indeed use (2) on both terms with direction $\widehat{v+u}$ and add the two squared differences, using $|v|=R$ and $|u|\ge R/25$. Here $v+u\ne0$ by simplicity. In either case geodesic additivity bounds this excess by $3HK R^{1/3}$. Thus $(R^{1/3}h)^2\le C H(1+R^{1/3}h)$, proving (18). All these $w$ lie in $\mathcal B_{C_2H}$ for a fixed $C_2$.

Discard also the event $H>c_0 R^{1/3}$ for a sufficiently small fixed $c_0$. Its contribution to the expected number of marks is negligible by the moment bounds and the deterministic bound $|S|$. Now (18) for $z$ gives $z_1>R/5$. Also $x_1<-R/5$.

Use the two closed vertical slabs with first coordinates in
$$
 [-\lfloor R/6\rfloor,-\lfloor R/12\rfloor],
 \qquad [\lfloor R/12\rfloor,\lfloor R/6\rfloor].
$$
In each slab take the subpath from the last visit to its left column before the first visit to its right column, using only the section before $y$ in the negative slab and only the section after $y$ in the positive one. Its internal vertices are strictly inside the slab. Every vertex of the selected subpath has $|w-y|\ge R/25$, so it is in $\mathcal B_{C_2 H}$. Both subpaths qualify for (14) with $c=1/20$.

## 3. Covering the marks

Choose a marked vertex and one truncated geodesic witnessing its mark. As long as some marked vertex is not on any chosen geodesic, choose it and a witnessing geodesic. This yields a list whose union covers all marks. No two listed geodesics have their selected negative crossings intersecting **and** their selected positive crossings intersecting. Otherwise they have common vertices on either side of the later chosen mark. Lattice edges can intersect only by sharing vertices or whole edges. Uniqueness forces the geodesics to agree between those vertices, contrary to the choice of the later mark.

For a fixed slab, order its crossing arcs by declaring one smaller than another if they are disjoint and the first is below the second. This is a strict partial order. To see it, enclose the finite family in a rectangle between the slab boundaries with room above and below. Each simple crossing arc, meeting the vertical sides only at its endpoints, separates an upper and a lower component by the Jordan curve theorem. Disjoint arcs have the same strict vertical order on both sides, and each lies entirely on the corresponding side of the other. If one arc lies below a second and a third lies above the second, the first and third are therefore disjoint and ordered.

Apply this order to the negative crossings of the list. Put $N=N(\mathcal B_{C_2 H},1/20)$ as in (14). A chain has size at most $N$ since its crossings are vertex-disjoint. In an antichain all negative crossings meet pairwise. The positive crossings must then be pairwise disjoint, so the antichain also has size at most $N$. Partition the list by the length of the longest chain ending at each member. Each class is an antichain. Thus at most $N^2$ geodesics were chosen.

The random choice of width does not require independence. In fact with
$$
 U=\sum_{j\ge0}2^{-11j}N(\mathcal B_{2^j},1/20)
$$
all fixed moment norms are bounded by (14). Monotonicity gives $N\le C H^{11}U$. Thus $\mathbb E N^2\le C$ by Cauchy–Schwarz. On the retained event each chosen path contributes at most $C_0R+1$ vertices, so including the two exceptional events the expected number of marks is at most $CR$. Dividing by $|S|$ proves (17).

## 4. Mean highway count

For any real $r\ge2$ an edge meeting the circle has both endpoints within one in radius of $r$. There are at most $Cr$ such lattice sites by unit-square area comparison. Each highway edge has endpoints visited by a ray, so summing (17) and allowing four incident edges per vertex gives
$$
 \mathbb E f(r)\le C r^{1/3}.
$$
This counts all contacts, including repeated visits on a ray. Together with the [angular lower bound](sharp.md) it gives matching orders for the mean.
