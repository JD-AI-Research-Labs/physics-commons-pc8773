# An exponential bound for disjoint fast paths

Use the [point estimates and supporting forms](README.md). Work in any signed permutation of the coordinates. For $-1\le m\le1$ let $e=\widehat{(1,m)}$ and abbreviate $L=L_e$. We give the tilted version of the exterior-target argument of [PC-8772, boxes §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc8772/blob/9a262285c67aa65f1fd46c237b5cc61c5eb0e3e8/boxes.md) and [fluctuations §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc8772/blob/9a262285c67aa65f1fd46c237b5cc61c5eb0e3e8/fluctuations.md). A uniform estimate for the spatially varying linear cost will be important.

## 1. Joining an interval to a target

If a displacement $(s,b)$ has $s\ge1$ and $|b-ms|\le D s^{2/3}$, then for every fixed $p\ge1$
$$
 \|T(x,x+(s,b))-L(s,b)\|_p\le C_{D,p}s^{1/3}.
 \tag{3}
$$
This follows by (2) and the point tails. Throughout, the constants are uniform in $m$.

Take a column interval $I$ of at most $\lfloor l^{2/3}\rfloor$ consecutive sites and choose one site $x_*$ of it. Put $v=x_*+(l,\lfloor ml\rfloor)$. Then
$$
 \left\|\max_{x\in I}\bigl(T(x,v)-L(v-x)\bigr)_+\right\|_p
 \le C_p l^{1/3}. \tag{4}
$$
The corresponding bound for a target behind the interval, with the costs measured in the forward direction, follows by central inversion and reversal.

For the proof translate the column to coordinate zero. For dyadic $1\le r\le r_0$, with $l/4\le r_0\le l/2$, connect $x=(0,y)$ through the successive sites
$$
 x_r=(r,\lfloor mr\rfloor+d_r\lfloor y/d_r\rfloor),
 \qquad d_r=\lceil r^{2/3}\rceil,
$$
and finally to $v$. Small $l$ can be absorbed in the constant. The displacement from scale $r$ to $2r$ has first coordinate $r$ and second coordinate $mr+O(r^{2/3})$. At most $C(l/r)^{2/3}$ distinct ordered pairs occur at that scale, since each grid row has boundedly many possible successor rows. This count includes the initial step with $r=1$ upon enlarging $C$. The last step has boundedly many possibilities and satisfies (3) at scale comparable to $l$.

The maximum positive excess at each scale therefore has $L^p$ norm at most $C_p(l/r)^{2/(3p)}r^{1/3}$ by summing $p$-th moments. Sum over scales using the triangle inequality for $T$ and additivity of $L$. The sum is $O_p(l^{1/3})$ for $p>2$, which suffices for all smaller $p$ too.

## 2. A positive probability that every path is slow

There exist constants $\eta,b,p_*>0$ such that the following holds for all sufficiently large integers $s$. Take two column intervals $I,J$ at horizontal separation $s$, the second to the right of the first, each of at most $\eta s^{2/3}$ sites. Then
$$
 \Pr\bigl(T(x,y)\ge L(y-x)+b s^{1/3}
 \text{ for every } x\in I,\ y\in J\bigr)\ge p_* .
 \tag{5}
$$
There is no restriction on the relative heights of the two intervals.

For any displacement $z$ with $|z|\ge s$ put $Y=T(0,z)-\nu(z)$. The lower mean input and the second-moment upper bound give
$$
 \Pr(Y\ge c |z|^{1/3}/2)\ge p_0>0
$$
by Cauchy–Schwarz applied to the contribution above that threshold. In particular with probability at least $p_0$ the time exceeds $L(z)$ by at least $c s^{1/3}/2$.

Let $l=\lfloor\epsilon s\rfloor$ for small fixed $\epsilon>0$. Put exterior targets $a=x_*-(l,\lfloor ml\rfloor)$ and $d=y_*+(l,\lfloor ml\rfloor)$ using representatives from the two intervals. Choose $\eta$ small enough that (4) applies. By first taking $\epsilon$ sufficiently small and then choosing $\eta$, the worst excesses of $T(a,x)$ over $L(x-a)$ and $T(y,d)$ over $L(d-y)$ are each at most $c s^{1/3}/8$ except with probability at most $p_0/4$ apiece. Subtract these two costs from $T(a,d)$ on its slow event. Linearity gives (5) with $p_*=p_0/2$ and $b=c/4$. The same event controls every choice of endpoints.

## 3. Disjoint paths

Call a finite path between $x\in I$ and $y\in J$ fast if its sum of edge weights is strictly below $L(y-x)+b s^{1/3}$. Its intermediate vertices may go anywhere. The probability of $k$ edge-disjoint fast paths between the two intervals is at most
$$
 (1-p_*)^k . \tag{6}
$$

This is the [van den Berg–Kesten inequality](https://sites.math.northwestern.edu/~auffing/papers/vBK.pdf) with paths as disjoint witnesses. We include the reduction to fair bits to cover general continuous laws and unbounded paths.

For increasing events $A,B$ of finitely many independent fair bits let $A\square B$ mean that disjoint sets of fixed bits force the respective events. For increasing events only bits set to one need be used. Then $\Pr(A\square B)\le\Pr(A)\Pr(B)$. Indeed condition on the last bit, writing subscripts 0,1 for sections. At zero the section is $A_0\square B_0$. At one it is contained in the union of $A_1\square B_0$ and $A_0\square B_1$, whose intersection contains $A_0\square B_0$. Thus by induction from zero bits,
$$
 \Pr(A\square B)
 \le \tfrac12\bigl(\Pr(A_1)\Pr(B_0)+\Pr(A_0)\Pr(B_1)\bigr)
 \le \Pr(A)\Pr(B),
$$
the last step by monotonicity of both section probabilities. Iteration applies to any number of disjoint witnesses, since their union forces their disjoint occurrence.

Represent each weight as a quantile of an independent uniform variable. First use a finite box and round each uniform upwards to a dyadic mesh. The weights can only increase, allowing infinite weight at quantile one. Existence of a fast path is increasing in the complemented binary digits of the uniforms used for the rounding. Its probability is bounded by $1-p_*$ by (5), and edge-disjoint paths have disjoint digit witnesses. This gives (6) on each mesh. With finer dyadic meshes the rounded weights decrease to the actual weights almost surely, by almost-everywhere continuity of the quantile function. Strict inequalities on finitely many paths persist under sufficiently fine approximation. Increase the boxes to recover all finite paths. This proves (6).
