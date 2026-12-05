# 1. Rolling circles

Normalize the radius of the fixed circle to one. Let the larger circle have radius $\delta\ge1$, and let a tracing point be attached to it at distance $\beta\delta$ from its center, with $\beta\ge0$. The circles are internally tangent, so their centers are separated by $a=\delta-1$.

Use angles measured clockwise from the positive vertical axis. If the moving center has orbital angle $u$, its velocity at the contact point is canceled by the rotation of the larger circle when $a\,du=\delta\,dv$, where $v$ is the orientation of the moving circle. This is the no-slip condition. Choose $u=\delta\phi$ and $v=(\delta-1)\phi$, with both initial angles zero.

The tracing point is the sum of the moving center and a rotating arm of length $\beta\delta$:

$$\begin{aligned}x(\phi)&=(\delta-1)\sin(\delta\phi)+\beta\delta\sin((\delta-1)\phi),\\y(\phi)&=(\delta-1)\cos(\delta\phi)+\beta\delta\cos((\delta-1)\phi).\end{aligned}$$

In complex notation, taking $z=y+ix$ and $R=\beta\delta$,

$$z(\phi)=a\exp(i\delta\phi)+R\exp(i(\delta-1)\phi).$$

The radius ratio controls both angular frequencies; the arm ratio controls the second amplitude. This is the geometry of an epitrochoid (up to the choice of orientation and phase).

# 2. Why the curve closes

Assume $\delta>1$ and $\beta>0$. A period $T$ must satisfy $z(\phi+T)=z(\phi)$ for every $\phi$. Subtracting and dividing by $\exp(i(\delta-1)\phi)$ gives

$$a(\exp(i\delta T)-1)\exp(i\phi)+R(\exp(i(\delta-1)T)-1)=0.$$

The functions $1$ and $\exp(i\phi)$ are linearly independent (evaluate at $\phi=0,\pi$). Thus both coefficients vanish. Necessarily, and sufficiently,

$$\delta T=2\pi m,\qquad (\delta-1)T=2\pi n,$$

for integers $m,n$. Subtracting yields $T=2\pi k$, where $k=m-n$ is a positive integer.

If $\delta=p/q$ in lowest terms, then $pk=qm$. Since $\gcd(p,q)=1$, Euclid's lemma implies $q\mid k$. The smallest possible positive $k$ is $q$, and it indeed satisfies both conditions. Therefore

$$\boxed{T_{\min}=2\pi q.}$$

Equivalently, using $\theta=\phi/q$, the two integer harmonics are $p$ and $p-q$, whose greatest common divisor is one.

| Radius ratio | Fundamental period |
|:--|:--|
| $2$ | $2\pi$ |
| $3/2$ | $4\pi$ |
| $4/3$ | $6\pi$ |
| $5/4$ | $8\pi$ |
| $1.33=133/100$ | $200\pi$ |

An irrational $\delta$ cannot have a positive common period: the same equations would imply $\delta=m/k$. Returning to a single point is not the definition of a period; a period repeats the entire parametrization. In this positive-amplitude model the starting point is also a maximum-radius point, so returning specifically to it requires both phases to return.

**Degenerate cases.** For $\beta=0$ and $\delta>1$, only the first harmonic remains, with period $2\pi/\delta$. For $\delta=1$, the point is constant, so there is no least positive period.

# 3. A family of polygonal rotors

Suppose the frequency ratio is an integer $N\ge2$:

$$\frac{\delta}{\delta-1}=N\quad\Longleftrightarrow\quad\boxed{\delta=\frac{N}{N-1}.}$$

Set $t=\phi/(N-1)$. Then

$$z(t)=a\exp(iNt)+R\exp(it),\qquad C(t)=a\exp(iNt).$$

Consider a rigid regular $N$-gon centered at $C(t)$, with circumradius $R$. Its vertices are

$$V_j(t)=C(t)+R\exp(i(t+2\pi j/N)),\quad j=0,\ldots,N-1.$$

Because $\exp(iN(t+2\pi j/N))=\exp(iNt)$, we obtain the exact identity

$$\boxed{V_j(t)=z(t+2\pi j/N).}$$

Every vertex is on the same housing curve at every orientation. Adjacent vertices are separated by the constant distance $2R\sin(\pi/N)$, so this really is rigid motion. The $N=2$ limit is a segment with two opposite endpoints, not an ordinary polygon.

The curve has rotational symmetry: $z(t+2\pi/(N-1))=\exp(2\pi i/(N-1))z(t)$. This is the origin of the usual $N-1$-lobe geometry. Symmetry alone does not guarantee a simple, non-self-intersecting housing for every arm length.

**Vertex contact is not a clearance proof.** The identity establishes apex contact, not that every point of every polygon edge lies inside a simple housing. Actual rotor flank profiles, clearance, seals and manufacturing constraints require a separate envelope analysis. The simulator is a kinematic visualization, not an engineering design validator.

# 4. The Wankel case

For a triangular rotor choose $N=3$, hence $\delta=3/2$. With $t=\phi/2$ and the default $\beta=2.33$,

$$z(t)=0.5\exp(3it)+3.495\exp(it),\qquad 0\le t\le2\pi.$$

The eccentricity is $a=0.5$, the apex radius is $R=3.495$, and the trochoid constant is

$$K=\frac{R}{a}=3\beta=6.99.$$

The center rotates three times for one revolution of the rotor. At $\phi=2\pi$ both harmonics reverse sign, so the tracing point is opposite its starting point. The full housing requires $\phi=4\pi$. The two extreme distances from the shaft center are $R+a=3.995$ and $R-a=2.995$.

A real Wankel rotor has curved flanks; the straight triangular outline and spokes in this visualization show its apex kinematics, not its manufactured shape. No combustion or thermodynamic model is included.

# 5. Explore the geometry

The explorer starts at $\delta=3/2$, $\beta=2.33$, with rational mode, circles and looping enabled. Orange denotes the fixed circle; blue denotes the moving circle, arms and rotor; turquoise denotes the traced path.

Try switching to continuous mode: the interval returns to $[0,2\pi]$. In rational mode the app chooses the nearest fraction subject to the maximum denominator and automatically traces a full period. A displayed decimal is not necessarily the fraction used internally. Changing the step changes the slider grid, and increasing the denominator limit can make the curve much more complicated. Try $\delta=2$ for the segment, $1.33$ with denominator limit 12 for the square, or $1.25$ for the pentagon. Vary $\beta$ to change proportions without changing the two-harmonic period.

The simulation uses floating-point trigonometry and finite curve sampling, so numerical rendering is approximate even when the frequency ratio is stored as an exact pair of integers.
