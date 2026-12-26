# The planar highway count has exponent one third

A proposed result for [Physics Commons PC-8773](https://openrsi.foundation/openrsi-physics/#commons/p/PC-8773) and [Auffinger, Damron and Hanson, Question 30](https://arxiv.org/pdf/1511.03262#page=97).

Consider undirected nearest-neighbor first-passage percolation on $\mathbb Z^2$ with iid nonnegative edge weights of a continuous law with a finite exponential moment. Write $T(x,y)$ for the minimum passage time. An edge belongs to the highway tree if it lies on the geodesics from 0 to infinitely many vertices. Let $f(r)$ count all such edges meeting the Euclidean circle of radius $r$, including endpoint contacts.

**Theorem.** For each $M>0$ there are $0<c<C<\infty$ such that with probability at least $1-CR^{-M}$ the following bounds hold simultaneously for all real $r\in[R,2R]$ when $R$ is a sufficiently large integer.
$$
 c\frac{R^{1/3}}{\log R}\ \le\ f(r)\ \le\ C R^{1/3}(\log R)^{13}.
 \tag{1}
$$
Consequently, almost surely,
$$
 \lim_{r\to\infty}\frac{\log f(r)}{\log r}=\frac13 .
$$
For a fixed real radius the **mean and all positive moments have matching orders without logarithmic loss**. For every $0<p<\infty$ and all $r\ge2$,
$$
 c_p r^{1/3}\le (\mathbb E f(r)^p)^{1/p}\le C_p r^{1/3}.
$$
The proof also gives a pointwise $O(|v|^{-2/3})$ bound on the probability that a geodesic starting at 0 visits a specified vertex $v\ne0$ and continues at least $|v|/2$ in Euclidean distance beyond it.

This identifies the growth exponent under the stated moment hypothesis. The logarithmic gap in the simultaneous almost-sure bounds, asymptotic constants and the case of continuous laws without an exponential moment remain outside the conclusion.

## Inputs and proof outline

Write $\nu$ for the time norm, $|x|$ for Euclidean length and $\widehat x=x/|x|$ for $x\ne0$. The proof uses the following three inputs from [*Fluctuations and curvature in planar first-passage percolation*, Theorem A](https://hexagonmath.org/pdf/2612.02098v1#page=1), with exact source links and verification scope in the [research notes](log.md). The law is useful in the terminology there because it has no atoms.

* For every nonzero lattice vector $z$, $\mathbb E T(0,z)-\nu(z)\ge c |z|^{1/3}$.
* For $v\ge1$,
$$
 \Pr\bigl(|T(0,z)-\nu(z)|>C v^2 |z|^{1/3}\bigr)\le e^{-v}.
$$
* The function $g(t)=\nu(1,t)$ is $C^2$, with $c\le g''(t)\le C$ for $|t|\le1$.

All constants may depend on the law. Norm equivalence in the first two bounds only changes constants. In particular every fixed moment norm of $T(0,z)-\nu(z)$ is at most a constant times $|z|^{1/3}$.

We use the supporting linear form $L_e=\nabla\nu(e)\cdot(\,\cdot\,)$ for a Euclidean unit vector $e$. Uniformly for $x\ne0$,
$$
 c |x|\,|\widehat x-e|^2
 \le \nu(x)-L_e(x)
 \le C |x|\,|\widehat x-e|^2 . \tag{2}
$$
Indeed square-lattice symmetries and homogeneity give $C^2$ regularity away from zero. On $x_1>0$, differentiating $x_1g(x_2/x_1)$ gives Hessian quadratic form
$g''(t)(v_2-tv_1)^2/x_1$, $t=x_2/x_1$. Thus on the unit circle the Hessian is uniformly positive on tangent vectors, by using a dominant coordinate. Taylor expansion gives (2) locally. Away from the diagonal the gap is strictly positive by the same curvature along any chord between noncollinear directions, and directly for opposite directions. Compactness and homogeneity finish the proof.

We work on the probability-one event of unique finite geodesics for all pairs. For existence, some $b>0$ makes $4\mathbb E e^{-b\tau}<1$ for an edge weight $\tau$, since $\Pr(\tau=0)=0$. Thus the probability of any self-avoiding length-$m$ path from a fixed vertex costing at most $K$ is at most $e^{bK}(4\mathbb E e^{-b\tau})^m$. Use all integer $K$ and countably many vertices. Distinct simple paths with the same ordered endpoints cannot tie, by conditioning on an edge in their symmetric difference. The geodesics from 0 form a rooted tree, and its highway edges are exactly the edges on infinite rays by finite branching. Every subpath of a ray realizes its passage time.

1. [Disjoint fast paths](fast.md). Subtract a supporting form, so deviations telescope even on paths with arbitrary backtracking. Between short row intervals on two columns, all paths have a positive chance to be slow. The van den Berg–Kesten inequality then gives an exponential bound on the number of disjoint fast paths.
2. [Counting highway edges](count.md). The point tails and (2) first give the lower bound and control of repeated intersections of each ray. For the upper bound we count disjoint descendant rays. Split a long portion of each ray into order $(\log R)^3$ parts. At least one part must be fast, and there are few possible pairs of small intervals for its endpoints. This permits direct use of the first estimate.
3. [Uniform corridor estimates](sharp.md) remove the logarithmic loss for first contacts using moment norms of the local passage-time errors and transitions between direction cells.
4. [Pointwise bound](through.md) translates a fixed origin-to-vertex displacement through a corridor. Planarity and uniqueness allow all possible visits to be covered by a small number of geodesics.
5. [Multiple contacts](multiple.md) controls every fixed moment of the full count. Rare errors in a neighborhood can force many returns to one circle. Counting the sites with such errors on every candidate path avoids conditioning the weights on the geodesic.

For $p\ge1$ the lower moment bound follows already from the mean. For $0<p<1$ the upper bound follows from the mean by concavity. The mean lower bound and the second moment upper bound give a uniformly positive probability of $f(r)\ge c r^{1/3}$ by Cauchy–Schwarz, proving the remaining lower bounds.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
