# The Legendre-Assouad Conjecture for Spherical and Curved Hypersurface Maximal Functions

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/roos-seeger-2511-11283-legendre-assouad>
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25403094>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

Let $d \ge 2$ and let $\Sigma = \partial\Omega_\Sigma \subset \R^d$ be a smooth hypersurface bounding a bounded convex domain $\Omega_\Sigma \ni 0$ with strictly positive Gaussian curvature, including $\Sph^{d-1}$. For any nonempty $E \subset [1,2]$ with upper Minkowski dimension $\beta$ and Legendre--Assouad function $\nu_E^\sharp$, we resolve Problems~5.1 and~5.4 of Roos and Seeger (arXiv:2511.11283) by proving that the closure of the $L^p \to L^q$ type set of $\mathcal{M}_E^\Sigma$ equals the convex region $S(E) \subset \mathcal{Q}(\beta,\beta)$ cut out by $\nu_E^\sharp$. We also establish sharp restricted weak-type equivalences on the oscillatory boundary regimes, strong-type bounds on open boundary edges (unconditionally on $(Q_1, Q_{4,\dim_{\mathrm{A}} E})$ and planar $(Q_{2,1}, Q_{4,1})$, and under finite characteristics on $(Q_{2,\beta}, Q_{3,\beta})$ for $\beta < 1$ and affine segments), and a complete local Lorentz characterization on $(Q_{2,1}, Q_{3,1})$ for $d \ge 3$. The proof pairs curved polar-dual $TT^*$ and planar conic bilinear restriction with a non-inductive two-dimensional closure combining a compact-Fourier majorant with Zahl's multiplicity bound.

## Introduction and Main Results

In their survey on spherical maximal functions, Roos and Seeger~\cite{RoosSeeger2025} formulate the determination of the closure $\overline{\mathcal{T}_E}$ of the $L^p \to L^q$ type set for the local spherical maximal operator $\mathcal{M}_E f(x) = \sup_{t \in E} |f * \sigma_t(x)|$ over an arbitrary compact dilation set $E \subset [1,2]$ as Problem~5.1, and isolate its central quantitative formulation as Problem~5.4. For the full interval $E = [1,2]$, the closure $\overline{\mathcal{T}_{[1,2]}} = \mathcal{Q}(1,1)$ was established by Schlag~\cite{Schlag1997} and Schlag and Sogge~\cite{SchlagSogge1997}, with endpoint estimates across all dimensions $d \ge 2$ by Sanghyuk Lee~\cite{Lee2003} and the strong-type endpoint at $Q_{4,1}$ on $\Sph^{d-1}$ completed by Sanghyuk Lee and Shuijiang Zhao~\cite{LeeZhao2026}. For general fractal sets $E \subset [1,2]$ with upper Minkowski dimension $\beta = \dim_{\mathrm{M}} E$ and quasi-Assouad dimension $\gamma = \dim_{\mathrm{qA}} E$, Anderson, Hughes, Roos, and Seeger~\cite{AHRS2021} and Roos and Seeger~\cite{RoosSeeger2023} established $\mathcal{Q}(\beta,\gamma) \subset \overline{\mathcal{T}_E} \subset \mathcal{Q}(\beta,\beta)$ and determined $\overline{\mathcal{T}_E}$ for $(\beta,\gamma)$-Assouad regular sets and finite unions thereof, leaving open the gap triangle $\mathcal{R}(\beta,\gamma) = \mathcal{Q}(\beta,\beta) \setminus \mathcal{Q}(\beta,\gamma)$ for arbitrary sets $E$.

Using intermediate spherical-cap Knapp examples, Roos and Seeger~\cite{RoosSeeger2025} derived a necessary condition in terms of the Legendre--Assouad function $\nu_E^\sharp$ introduced by Beltran, Roos, and Seeger~\cite{BeltranRoosSeeger2026} and Beltran, Roos, Rutar, and Seeger~\cite{BeltranRoosRutarSeeger2025}, and conjectured in Problem~5.4 that this necessary condition is also sufficient throughout $\mathcal{Q}(\beta,\beta)$. Intuitively, for each resolution $\delta$ and window scale $|J| \in [\delta, 1]$, the local covering number $N(E \cap J, \delta)$ measures how densely $E$ clusters at scale $\delta$ inside length-$|J|$ windows; weighting by $|J|^{-\alpha}$ interpolates continuously between global Minkowski packing ($\alpha = 0$) and local quasi-Assouad concentration ($\alpha \ge \gamma$), so the inequality $\Psi_E(1/p, 1/q) \le 0$ in~(eq:Psi-def) asserts precisely that no multi-scale spherical-cap packet breaks the $L^p \to L^q$ bound.

In this paper we resolve Problems~5.1 and~5.4 of Roos and Seeger~\cite{RoosSeeger2025} affirmatively across all dimensions $d \ge 2$, proving more generally that $\nu_E^\sharp$ governs the exact closure $\overline{\mathcal{T}_E^\Sigma}$ for every smooth strictly convex hypersurface $\Sigma = \partial\Omega_\Sigma \subset \R^d$ enclosing the origin (without central symmetry) and every nonempty subset $E \subset [1,2]$ (Theorem~(thm:main-local) and Corollary~(cor:laconj)). We also establish sharp quantitative restricted weak-type equivalences, open-edge strong-type upgrades, and the local Lorentz characterization on $(Q_{2,1}, Q_{3,1})$ along the boundary $\partial S(E)$ (Theorem~(thm:endpoints)). For a distinct problem from the same survey~\cite{RoosSeeger2025}, our sibling note~\cite{Le2026EndpointSparse} resolves Problem~4.3(i) on endpoint sparse domination along both open boundary edges of Lacey's quadrangle for the full Euclidean spherical maximal operator.

### Standing definitions and main theorems

Let $d \ge 2$ be an integer. An *admissible curved hypersurface* $\Sigma := \partial\Omega_\Sigma \subset \R^d$ is the $C^\infty$ boundary of a bounded convex open domain $\Omega_\Sigma \subset \R^d$ with everywhere strictly positive Gaussian curvature $K_\Sigma(\omega) > 0$, meaning that $\II_\Sigma(v,v) := \langle d\nu_\Sigma(v), v \rangle > 0$ on $T_\omega\Sigma \setminus \{0\}$ for the outward unit normal $\nu_\Sigma : \Sigma \to \Sph^{d-1}$; central symmetry $\Sigma = -\Sigma$ is never assumed. We equip $\Sigma$ with a smooth positive normalized surface measure $d\sigma_\Sigma(\omega) = w_\Sigma(\omega)\,d\mathcal{H}^{d-1}(\omega)$, where $w_\Sigma \in C^\infty(\Sigma)$, $w_\Sigma > 0$, and $\sigma_\Sigma(\Sigma) = 1$, and set $M_\Sigma := \max_{\omega \in \Sigma} |\omega| > 0$. Assuming $0 \in \Omega_\Sigma$, we fix radii $0 < r_{\min} \le r_{\max} < \infty$ such that $\overline{B(0,r_{\min})} \subset \Omega_\Sigma \subset B(0,r_{\max})$. For $\Sigma = \Sph^{d-1}$ with $w_{\Sph^{d-1}} \equiv \mathcal{H}^{d-1}(\Sph^{d-1})^{-1}$, the measure $\sigma_{\Sph^{d-1}} = \sigma$ is the normalized surface measure of Roos and Seeger~\cite{RoosSeeger2025}.

For $t > 0$ and $f \in C_c(\R^d)$ (or $\mathcal{S}(\R^d)$), set
\[
A_t^\Sigma f(x) := \int_\Sigma f(x + t\omega)\,d\sigma_\Sigma(\omega) = (f * (\widetilde{\sigma}_\Sigma)_t)(x),
\]
where $\widetilde{\sigma}_\Sigma(B) := \sigma_\Sigma(-B)$, and for any nonempty subset $E \subset [1,2]$ (not assumed closed) define $\mathcal{M}_E^\Sigma f(x) := \sup_{t \in E} |A_t^\Sigma f(x)|$. Following Beltran, Roos, and Seeger~\cite[\S1.3]{BeltranRoosSeeger2024} and Roos and Seeger~\cite[\S1, \S5]{RoosSeeger2025}, continuity of $(t,x) \mapsto A_t^\Sigma f(x)$ renders $\mathcal{M}_E^\Sigma f$ Borel measurable, and boundedness of $\mathcal{M}_E^\Sigma : L^p(\R^d) \to L^q(\R^d)$ (or $L^{p,r}(\R^d) \to L^{q,s}(\R^d)$) is understood via the a priori estimate on $C_c(\R^d)$, extending uniquely by density when $p,r < \infty$ (with $\|\mathcal{M}_E^\Sigma\|_{L^\infty \to L^\infty} = 1$). We write $\mathcal{M}_E := \mathcal{M}_E^{\Sph^{d-1}}$ and define the type sets
\[
\mathcal{T}_E^\Sigma := \Big\{\Big(\frac{1}{p},\frac{1}{q}\Big) \in [0,1]^2 : \mathcal{M}_E^\Sigma : L^p(\R^d) \to L^q(\R^d) \text{ is bounded}\Big\}, \qquad \mathcal{T}_E := \mathcal{T}_E^{\Sph^{d-1}}.
\]

For a bounded set $A \subset \R$ and $\delta > 0$, let $N(A,\delta)$ denote the minimal number of closed intervals of length $\delta$ needed to cover $A$ (arbitrary intervals of length $\delta$ change $N(A,\delta)$ by at most a factor of $2$). For $A \subset [1,2]$, $\delta \in (0,1]$, and $\alpha,\nu \in \R$, define
\[
\Lambda_\delta^{(A)}(\alpha) := \sup_{\delta \le |J| \le 1} |J|^{-\alpha} N(A \cap J, \delta), \qquad
\mathcal{L}_A(\alpha,\nu) := \sup_{0 < \delta \le 1} \delta^\nu \Lambda_\delta^{(A)}(\alpha),
\]
where the supremum runs over subintervals $J \subset [1,2]$ of length $\delta \le |J| \le 1$ (with $\Lambda_\delta^{(\emptyset)}(\alpha) := 0$). The special cases $\mathcal{M}^\nu(A) := \mathcal{L}_A(0,\nu) = \sup_{0 < \delta \le 1} \delta^\nu N(A,\delta)$ and $\mathcal{A}^\alpha(A) := \mathcal{L}_A(\alpha,\alpha)$ are the $\nu$-Minkowski and $\alpha$-Assouad characteristics. Define the *Legendre--Assouad function*~\cite[Problem~5.4]{RoosSeeger2025} of a nonempty set $E \subset [1,2]$ by
\[
\nu_E^\sharp(\alpha) := \limsup_{\delta \to 0^+} \frac{\log \Lambda_\delta^{(E)}(\alpha)}{\log(\delta^{-1})}, \qquad \alpha \in \R.
\]
We set $\beta_E := \nu_E^\sharp(0) = \dim_{\mathrm{M}} E \in [0,1]$, let $\dim_{\mathrm{qA}} E$ denote the quasi-Assouad dimension~\cite{RoosSeeger2025}, and put $\dim_{\mathrm{A}} E := \inf\{\alpha \ge 0 : \mathcal{A}^\alpha(E) < \infty\}$; by Lemma~(lem:invariance)\textup{(b)}, $0 \le \beta_E \le \dim_{\mathrm{qA}} E = \inf\{\alpha \ge 0 : \nu_E^\sharp(\alpha) = \alpha\} \le \dim_{\mathrm{A}} E \le 1$.

For $\beta \in [0,1]$, let $\mathcal{Q}(\beta,\beta) \subset [0,1]^2$ denote the closed convex quadrilateral with vertices
\begin{align*}
Q_1 &= (0,0), &
Q_{2,\beta} &= \Big(\frac{d-1}{d-1+\beta},\, \frac{d-1}{d-1+\beta}\Big), \\
Q_{3,\beta} &= \Big(\frac{d-\beta}{d-\beta+1},\, \frac{1}{d-\beta+1}\Big), &
Q_{4,\beta} &= \Big(\frac{d(d-1)}{d^2+2\beta-1},\, \frac{d-1}{d^2+2\beta-1}\Big).
\end{align*}
Throughout the paper we write $(u,v) = (1/p, 1/q)$. On the upper half-plane $H_+ := \{(u,v) \in \R^2 : v > 0\}$, define
\[
\alpha(u,v) := \frac{d-1}{2}\,\frac{1 - u - v}{v}, \qquad
\nu_{\mathrm{crit}}(u,v) := \frac{1}{v}\Big(\frac{d-1}{2} - \frac{d+1}{2}(u - v)\Big),
\]
and set
\begin{equation}
\Psi_E(u,v) := v\,\nu_E^\sharp\big(\alpha(u,v)\big) - \Big(\frac{d-1}{2} - \frac{d+1}{2}(u - v)\Big) = v\big(\nu_E^\sharp(\alpha(u,v)) - \nu_{\mathrm{crit}}(u,v)\big),
\end{equation}
extended continuously to $(0,0)$ by $\Psi_E(0,0) := 0$. Finally, put
\[
S(E) := \big\{(u,v) \in \mathcal{Q}(\beta_E, \beta_E) : \Psi_E(u,v) \le 0\big\}.
\]

**Theorem (Legendre--Assouad characterization for strictly convex hypersurfaces).** 
Let $d \ge 2$, let $\Sigma = \partial\Omega_\Sigma \subset \R^d$ be an admissible curved hypersurface with $0 \in \Omega_\Sigma$, and let $E \subset [1,2]$ be an arbitrary nonempty subset \textup{(}not necessarily closed\textup{)} with $\beta = \beta_E$. Then across the unit square $[0,1]^2$,
\begin{equation}
\Int(S(E)) \cup [Q_1, Q_{2,\beta}) \;\subset\; \mathcal{T}_E^\Sigma \;\subset\; \overline{\mathcal{T}_E^\Sigma} \;=\; S(E) \;=\; \big\{(u,v) \in \mathcal{Q}(\beta,\beta) : \Psi_E(u,v) \le 0\big\},
\end{equation}
where $\Int(S(E)) = \{(u,v) \in \Int(\mathcal{Q}(\beta,\beta)) : \Psi_E(u,v) < 0\}$ is nonempty.

Specializing Theorem~(thm:main-local) to the unit sphere resolves Problems~5.1 and~5.4 of Roos and Seeger~\cite{RoosSeeger2025}.

**Corollary (Resolution of Roos--Seeger Problem~5.4).** 
Let $d \ge 2$, let $\sigma$ be the normalized rotation-invariant surface measure on $\Sph^{d-1}$, and let $E \subset [1,2]$ be a nonempty compact set with upper Minkowski dimension $\beta = \dim_{\mathrm{M}} E$. For every $(1/p, 1/q) \in \mathcal{Q}(\beta,\beta)$, we have $(1/p, 1/q) \in \overline{\mathcal{T}_E}$ if and only if
\begin{equation}
\frac{1}{q}\,\nu_E^\sharp\!\left(\frac{q(d-1)}{2}\Big(1 - \frac{1}{p} - \frac{1}{q}\Big)\right) \le \frac{d-1}{2} - \frac{d+1}{2}\Big(\frac{1}{p} - \frac{1}{q}\Big).
\end{equation}

Beyond the closure $\overline{\mathcal{T}_E^\Sigma}$, our oscillatory engines determine exact restricted weak-type equivalences and strong-type upgrades on the boundary $\partial S(E)$. On a $\sigma$-finite measure space $(X,\mu)$ with decreasing rearrangement $f^*$, we use standard Lorentz spaces $L^{p,r}(X,\mu)$ normalized by
\[
\|f\|_{L^{p,1}} := \int_0^\infty \mu(\{|f| > \lambda\})^{1/p}\,d\lambda, \qquad
\|g\|_{L^{q,\infty}} := \sup_{\lambda > 0} \lambda\,\mu(\{|g| > \lambda\})^{1/q}
\]
($1 \le p,q < \infty$). For $1 < q < \infty$, we also use the equivalent Banach norm $\|g\|_{L^{q,\infty}}^* := \sup_{t > 0} t^{1/q - 1}\int_0^t g^*(s)\,ds$, which obeys $\|g\|_{L^{q,\infty}} \le \|g\|_{L^{q,\infty}}^* \le \frac{q}{q-1}\|g\|_{L^{q,\infty}}$~\cite[Ch.~V, \S3]{SteinWeiss1971}. Set $\gamma := \dim_{\mathrm{qA}} E$ and $\gamma_{\mathrm{A}} := \dim_{\mathrm{A}} E$.

Single-scale $TT^*$ estimates live on the $L^2$ line $u = 1/2$ and interpolate against the trivial $L^1 \to L^\infty$ bound at $(1,0)$ to reach points with $u_0 \in (\frac{1}{2}, 1)$, while the condition $u_0 + v_0 \le 1$ (equivalently $\alpha(u_0,v_0) \ge 0$) separates the lower-right boundary $\{\Psi_E = 0\}$ from the upper-right Minkowski edge $[Q_{2,\beta}, Q_{3,\beta})$. This motivates the *Regime~I boundary*
\[
\partial_{\mathrm{I}} S(E) := \Big\{(u_0,v_0) \in \partial S(E) : u_0 \in \Big(\frac{1}{2}, 1\Big),\; u_0 + v_0 \le 1\Big\},
\]
and, when $d = 2$, the *Regime~II boundary*
\[
\partial_{\mathrm{II}} S(E) := \Big\{(u_0,v_0) \in \partial S(E) : \Psi_E(u_0,v_0) = 0,\; \alpha_0 := \alpha(u_0,v_0) \in \Big(\frac{1}{3}, 1\Big],\; \nu_E^\sharp(\alpha_0) - \alpha_0 < \frac{1}{3}\Big\}.
\]
In dimensions $d \ge 3$, the union $\partial_{\mathrm{I}} S(E) \cup (Q_1, (\frac{1}{2}, \frac{1}{2d})]$ exhausts $(\partial S(E) \setminus ([Q_1, Q_{2,\beta}] \cup [Q_{2,\beta}, Q_{3,\beta}))) \cup \{Q_{3,\beta}\}$; in dimension $d = 2$, setting $q_0 := 1/v_0$, $\partial_{\mathrm{II}} S(E)$ is precisely the subset of the lower-right boundary $\{\Psi_E(u_0,v_0) = 0\}$ where $\alpha_0 \in (\frac{1}{3}, 1]$ and the conic bilinear restriction threshold $\frac{8}{3} + 2\alpha_0$ stays strictly below the target index $q_0 = 3 + 3\alpha_0 - \nu_E^\sharp(\alpha_0)$ (equivalently $\nu_E^\sharp(\alpha_0) - \alpha_0 < \frac{1}{3}$).

**Theorem (Quantitative boundary endpoints and local Lorentz characterization).** 
Under the hypotheses of Theorem~(thm:main-local), the following hold:

- *Universal quantitative necessity.* For every $(u_0,v_0) = (1/p_0,1/q_0) \in [0,1]^2 \setminus \{(0,0)\}$ such that $\mathcal{M}_E^\Sigma : L^{p_0,1}(\R^d) \to L^{q_0,\infty}(\R^d)$ is bounded, we have $(u_0,v_0) \in S(E)$, $v_0 > 0$, and
\begin{equation}
\begin{aligned}
&\mathcal{L}_E\big(\alpha(u_0,v_0), \nu_{\mathrm{crit}}(u_0,v_0)\big)^{v_0}
+ \sup_{0 < \delta \le 1} \delta^{d - 1 + v_0 - d u_0} N(E,\delta)^{v_0} \\
&\qquad\qquad \lesssim_{d,\Sigma,u_0,v_0}\; \|\mathcal{M}_E^\Sigma\|_{L^{p_0,1} \to L^{q_0,\infty}}.
\end{aligned}
\end{equation}
In particular, whenever $\gamma < \gamma_{\mathrm{A}}$, every point of $(Q_{4,\gamma_{\mathrm{A}}}, Q_{4,\gamma}] \subset \partial S(E)$ \textup{(}for example $(Q_{4,1}, Q_{4,0}]$ for $E = \{1 + 2^{-\sqrt{n}} : n \ge 1\} \cup \{1\}$\textup{)} has $\mathcal{A}^{\alpha(u_0,v_0)}(E) = \infty$ and fails restricted weak type $(p_0,q_0)$. Moreover, when $d \ge 3$, boundedness of $\mathcal{M}_{[1,2]}^\Sigma : L^{d/(d-1), r}(\R^d) \to L^{q_0,\infty}(\R^d)$ fails for every $1 < r \le \infty$ across $[Q_{2,1}, Q_{3,1}]$.

- *Two-sided equivalences, local $(Q_{2,1*, Q_{3,1})$ Lorentz characterization, and open-edge strong type.}

- *Oscillatory boundary equivalences.* For every $(u_0,v_0) = (1/p_0,1/q_0)$ in $\partial_{\mathrm{I}} S(E)$ \textup{(}or in $(Q_1, (\frac{1}{2}, \frac{1}{2d})]$ when $d \ge 3$, where strong type holds with norm $\sim 1 \sim \mathcal{A}^{\alpha(u_0,v_0)}(E)^{v_0}$\textup{)} and, when $d = 2$, every $(u_0,v_0) \in \partial_{\mathrm{I}} S(E) \cup \partial_{\mathrm{II}} S(E)$ \textup{(}including kinks of $\nu_E^\sharp$\textup{)}, $\mathcal{M}_E^\Sigma : L^{p_0,1}(\R^d) \to L^{q_0,\infty}(\R^d)$ is bounded if and only if $\mathcal{L}_E(\alpha(u_0,v_0), \nu_E^\sharp(\alpha(u_0,v_0))) < \infty$, with
\begin{equation}
\|\mathcal{M}_E^\Sigma\|_{L^{p_0,1}(\R^d) \to L^{q_0,\infty}(\R^d)} \;\sim_{d,\Sigma,u_0,v_0}\; \mathcal{L}_E\big(\alpha(u_0,v_0), \nu_E^\sharp(\alpha(u_0,v_0))\big)^{v_0}.
\end{equation}

- *The edge $[Q_{2,\beta*, Q_{3,\beta}]$ and local $(Q_{2,1}, Q_{3,1})$ Lorentz bounds.} On $[Q_{2,\beta}, Q_{3,\beta}]$ with $\beta < d - 1$, we have $\|\mathcal{M}_E^\Sigma\|_{L^{p_0,1} \to L^{q_0,\infty}} \sim_{d,\Sigma,u_0,v_0} \mathcal{M}^\beta(E)^{v_0}$; when $\beta < 1$ and $\mathcal{M}^\beta(E) < \infty$, strong type $L^{p_0} \to L^{q_0}$ holds on $(Q_{2,\beta}, Q_{3,\beta})$. When $d \ge 3$, the strong Lorentz bound $\|\mathcal{M}_E^\Sigma\|_{L^{d/(d-1), 1}(\R^d) \to L^{q_0,1}(\R^d)} \lesssim_{d,\Sigma,q_0} 1$ holds unconditionally on $(Q_{2,1}, Q_{3,1})$ for every nonempty $E \subset [1,2]$, so $\mathcal{M}_{[1,2]}^\Sigma : L^{d/(d-1), r} \to L^{q_0, s}$ is bounded on $(Q_{2,1}, Q_{3,1})$ if and only if $r = 1$ and $1 \le s \le \infty$.

- *Open-edge strong-type upgrades.* Strong type $L^{p_0} \to L^{q_0}$ holds unconditionally on $(Q_1, Q_{4,\gamma_{\mathrm{A}}})$ for all $d \ge 2$ and all $\gamma_{\mathrm{A}} \in [0,1]$, and when $d = 2$ for $\mathcal{M}_{[1,2]}^\Sigma$ on $(Q_{2,1}, Q_{4,1}) = ((\frac{1}{2},\frac{1}{2}), (\frac{2}{5},\frac{1}{5}))$, extending Sanghyuk Lee~\cite{Lee2003} to all admissible curved $\Sigma$. It also holds on the open segment $(P_1, P_2)$ for every nondegenerate affine segment $[P_1, P_2] \subset \partial S(E)$ whose endpoints lie in $\partial_{\mathrm{I}} S(E)$ \textup{(}$d \ge 3$\textup{)} or $\partial_{\mathrm{I}} S(E) \cup \partial_{\mathrm{II}} S(E)$ \textup{(}$d = 2$\textup{)} and have finite Legendre--Assouad characteristics.

### Intuition and proof architecture

The proof splits naturally along the vertical line $u = 1/2$, reflecting a sharp dimensional transition between $d \ge 3$ and the plane $d = 2$. On the single-scale side, differentiating in $t$ on a $2^{-j}$-grid before Fourier-expanding the stationary-phase amplitude produces a polar-dual $TT^*$ bound from $L^2$ to $L^{q_0}$ ($2 \le q_0 < \infty$) governed directly by $\Lambda_{2^{-j}}^{(E)}(\alpha_0)$ (Proposition~(prop:ttstar)). Interpolating with $(1,0)$ and $(1,1)$ via linearized Riesz--Thorin and a unified Bourgain $J$-split (Lemma~(lem:interp)) closes all of $\partial_{\mathrm{I}} S(E)$ in every dimension $d \ge 2$ and all of $S(E) \cap \{u \ge 1/2\}$ whenever $\beta < d - 1$ (in the sole remaining case $d = 2, \beta = 1$, where $S(E) \cap \{u \ge 1/2\} = \{Q_{2,1}\} = \{(\frac{1}{2}, \frac{1}{2})\}$ has zero $L^2$ dyadic decay, $Q_{2,1}$ is closed by interpolating with the $L^5$ decay of Proposition~(prop:bilinear-2d)\textup{(c)}). In dimensions $d \ge 3$, the corner $Q_{4,1} = (\frac{d(d-1)}{d^2+1}, \frac{d-1}{d^2+1})$ already satisfies $u(Q_{4,1}) > 1/2$, so the entire vertical segment $\{\frac{1}{2}\} \times [\frac{1}{2d}, \frac{1}{2}]$ lies inside $S(E)$; interpolating any $(u,v) \in S(E)$ with $0 < u < 1/2$ along the ray from $Q_1 = (0,0)$ through $(\frac{1}{2}, \frac{v}{2u})$ therefore finishes every $d \ge 3$ immediately.

\begin{figure}[htbp]
\centering
\begin{tikzpicture}[scale=0.80, every node/.style={font=\footnotesize}]
  
  \begin{scope}[shift={(0,0)}]
    \node[anchor=west, font=\small\bfseries] at (-0.25, 4.35) {(a) Type set $S(E)$ ($d = 2$)};
    \draw[->, thin] (0,0) -- (3.65,0) node[right] {$u$};
    \draw[->, thin] (0,0) -- (0,3.45) node[above] {$v$};
    
    \draw[densely dotted, blue!55!black, thick] (2.700,0) -- (2.700,2.700);
    \node[blue!55!black, font=\scriptsize, anchor=north] at (2.700,-0.08) {$u = \frac{1}{2}$};
    
    
    \coordinate (Q1) at (0,0);
    \coordinate (Q2) at (3.068,3.068);
    \coordinate (Q3) at (2.989,2.411);
    \coordinate (Pmid) at (2.700,1.855);
    \coordinate (Phard) at (2.478,1.487);
    \coordinate (Q4g) at (2.160,1.080);
    \coordinate (Q4b) at (2.389,1.195);
    
    \fill[gray!14] (Q1) -- (Q2) -- (Q3) -- (Q4b) -- cycle;
    \fill[blue!14] (Q1) -- (Q2) -- (Q3) -- (2.904,2.241) -- (2.829,2.094) -- (2.761,1.967) -- (Pmid)
      -- (2.637,1.746) -- (2.580,1.649) -- (2.527,1.563) -- (Phard)
      -- (2.387,1.355) -- (2.305,1.247) -- (2.230,1.156) -- (Q4g) -- cycle;
    \draw[densely dashed, gray!70] (Q4g) -- (Q4b) -- (Q3);
    
    \draw[densely dotted, gray!55] (Q1) -- (Phard);
    
    \draw[thick, blue!60!black] (Q1) -- (Q2);
    \draw[thick, orange!80!black] (Q2) -- (Q3);
    \draw[thick, blue!70!black] (Q3) -- (2.904,2.241) -- (2.829,2.094) -- (2.761,1.967) -- (Pmid);
    \draw[very thick, red!75!black] (Pmid) -- (2.637,1.746) -- (2.580,1.649) -- (2.527,1.563) -- (Phard);
    \draw[thick, teal!65!black] (Phard) -- (2.387,1.355) -- (2.305,1.247) -- (2.230,1.156) -- (Q4g);
    \draw[thick, green!50!black] (Q1) -- (Q4g);
    
    \fill[black] (Q1) circle (1.5pt) node[below left, font=\scriptsize] {$Q_1$};
    \fill[black] (Q2) circle (1.5pt) node[above right, font=\scriptsize, xshift=1pt] {$Q_{2,\beta}$};
    \fill[black] (Q3) circle (1.5pt);
    \fill[black!70] (Q4b) circle (1.3pt);
    \fill[black] (Q4g) circle (1.5pt);
    \fill[red!75!black] (Pmid) circle (1.4pt);
    \fill[teal!65!black] (Phard) circle (1.4pt);
    
    \node[blue!65!black, font=\scriptsize, anchor=east] at (1.05,2.05) {$S(E)$};
    \draw[blue!65!black, thin] (1.08,2.00) -- (1.62,1.38);
    \node[font=\scriptsize, anchor=west] at (3.68,2.64) {$Q_{3,\beta}$};
    \draw[black!65, thin] (3.64,2.62) -- (3.04,2.42);
    \node[blue!70!black, font=\scriptsize, anchor=west] at (3.68,2.14) {$\partial_{\mathrm{I}} S$ ($TT^*$)};
    \draw[blue!70!black, thin] (3.64,2.12) -- (2.86,2.12);
    \node[teal!65!black, font=\scriptsize, anchor=west] at (3.68,1.62) {$\partial_{\mathrm{II}} S$ (bilinear)};
    \draw[teal!65!black, thin] (3.64,1.60) -- (2.34,1.28);
    \node[gray!65!black, font=\scriptsize, anchor=west] at (3.68,1.10) {$Q_{4,\beta}$};
    \draw[gray!65!black, thin] (3.64,1.10) -- (2.43,1.19);
    \node[font=\scriptsize, anchor=west] at (3.68,0.58) {$Q_{4,\gamma}$};
    \draw[black!65, thin] (3.64,0.60) -- (2.20,1.06);
    \node[red!75!black, font=\scriptsize, anchor=west] at (0.18,3.02) {\S\ref*{sec:2d-hard}: $K_\delta + \textup{Zahl}$};
    \draw[red!75!black, thin] (1.38,2.80) -- (2.56,1.67);
  \end{scope}

  
  \begin{scope}[shift={(7.35,0)}]
    \node[anchor=west, font=\small\bfseries] at (0.05, 4.35) {(b) Planar $r$-cancellation ($d = 2$, $u < \frac{1}{2}$)};
    \node[draw=blue!55!black, fill=blue!6, rounded corners=3pt, align=center, inner sep=4pt, font=\scriptsize, minimum height=1.80cm] (IL) at (2.25,2.72) {**Local $L^2 \to L^{q_1**$}\\[2pt]Majorant $K_\delta$ + $TT^*$\\[3pt]$|E_B| \lesssim \cdots\, r^{\frac{\alpha_0+\nu_0-1}{3-2\nu_0}}\mu^{-2}$};
    \node[draw=teal!55!black, fill=teal!6, rounded corners=3pt, align=center, inner sep=4pt, font=\scriptsize, minimum height=1.80cm] (ZL) at (7.55,2.72) {**Zahl Multiplicity**\\[2pt]Two-ends $C^2$ $r$-ball\\[3pt]$|E_B| \lesssim \cdots\, r^{-1/2}\mu^{-3/2}$};
    \node[draw=red!65!black, fill=red!6, rounded corners=3pt, align=center, inner sep=5pt, font=\scriptsize] (GM) at (4.90,-0.32) {**Geometric Mean** $(eq:I-local)^{1-\phi}\cdot(eq:zahl-local)^\phi$\\[3pt]at $\phi = \frac{2(\alpha_0+\nu_0-1)}{2\alpha_0+1} \in (0,1)$:\\[2pt]exponent of $r$ vanishes $\;\Longrightarrow\;$ $|E_0| \lesssim K_*^{p_0'} \mu^{-p_0'}$};
    \coordinate (midY) at ($(IL.south)!0.5!(IL.south |- GM.north)$);
    \draw[-{Stealth[length=5pt]}, thick, blue!55!black] (IL.south) -- (IL.south |- midY) -| ($(GM.north)+(-1.4,0)$);
    \draw[-{Stealth[length=5pt]}, thick, teal!55!black] (ZL.south) -- (ZL.south |- midY) -| ($(GM.north)+(1.4,0)$);
  \end{scope}
\end{tikzpicture}
\caption{Geometric overview of the proof: (a)~an authentic convex type set $S(E) \subset \mathcal{Q}(\beta,\beta)$ in $d = 2$ ($\beta = 0.76$, $\gamma = 1$, $\nu_E^\sharp(\alpha) = 0.76 + 0.24\alpha^2$ for $\alpha \in [0,1]$), showing the $u = 1/2$ boundary separating the $TT^*$ regime $\partial_{\mathrm{I}} S(E)$ from the planar $u < 1/2$ boundary split along the threshold ray $v = \frac{3}{5}u$ ($\nu_0 - \alpha_0 = \frac{1}{3}$) between the compact-Fourier majorant paired with Zahl's multiplicity bound and conic bilinear restriction ($\partial_{\mathrm{II}} S(E)$); (b)~the non-inductive $r$-cancellation mechanism of Section~(sec:2d-hard).}

\end{figure}

In dimension $d = 2$, however, $u(Q_{4,1}) = \frac{2}{5} < \frac{1}{2}$, so the $u \ge 1/2$ half-plane misses the lower-left portion of $S(E)$ (Figure~(fig:geometry)\textup{(a)}). For a planar lower-right boundary point $(u_0,v_0)$ with parameter $\alpha_0 := \alpha(u_0,v_0) \in (0,1]$ and $\nu_0 := \nu_E^\sharp(\alpha_0) = \nu_{\mathrm{crit}}(u_0,v_0)$, curved two-dimensional conic bilinear restriction at $q_\circ \in (\frac{10}{3}, 4)$ (via Candy~\cite{Candy2019} and Jungjin Lee~\cite{LeeJ2011}) gives both the sharp Regime~II boundary $\partial_{\mathrm{II}} S(E)$ and the $L^5$ decay needed to close the diagonal at $\beta = 1$ (Proposition~(prop:bilinear-2d)), yet it requires $q_0 = 3 + 3\alpha_0 - \nu_0 > \frac{8}{3} + 2\alpha_0$.

Thus direct single-point application of Proposition~(prop:bilinear-2d)\textup{(a)} fails whenever $\nu_0 - \alpha_0 \ge \frac{1}{3}$, with a strict shortfall $\nu_0 - \alpha_0 - \frac{1}{3} > 0$ on $\{\nu_0 - \alpha_0 > \frac{1}{3}\}$. For $E = [1,2]$ (where $\nu_E^\sharp \equiv 1$ on $[0,1]$), this direct condition fails across $\alpha_0 \in (0, \frac{2}{3}]$ (strictly on $(0, \frac{2}{3})$), yet the edge $(Q_{2,1}, Q_{4,1})$ is affine and Proposition~(prop:single-scale-closure) still closes it by interpolating $Q_{2,1}$ with $Q_{4,1} \in \partial_{\mathrm{II}} S([1,2])$. For general fractal sets $E$, by contrast, strict convexity or kinks of $\nu_E^\sharp$ push the boundary arc in $\{u_0 < \frac{1}{2},\, \nu_0 - \alpha_0 \ge \frac{1}{3}\}$ strictly outside $\conv\big((S(E) \cap \{u \ge \frac{1}{2}\}) \cup \partial_{\mathrm{II}} S(E)\big)$ (the red arc in Figure~(fig:geometry)\textup{(a)}), creating a genuine barrier inside $\mathcal{R}(\beta,\gamma)$.

Section~(sec:2d-hard) resolves the entire $d = 2$, $u < 1/2$ regime without induction on scales: passing to the positive $\delta$-tubular operator $M_E^{\Sigma,(\delta)}$ via a compact-Fourier nonnegative majorant $K_\delta$, we pair a scale-$r$ localized $L^2 \to L^{q_1}$ estimate (at $q_1 = 2(3 - 2\nu_0)$, where $TT^*$ has zero frequency growth) with Zahl's localized two-ends multiplicity bound~\cite{Zahl2026} so that the cluster radius $r \in [\delta, 2]$ cancels identically at the geometric-mean weight $\phi = \frac{2(\alpha_0 + \nu_0 - 1)}{2\alpha_0 + 1}$ (Figure~(fig:geometry)\textup{(b)}). Section~(sec:geometry) first sets up closure invariance, perspective convexity of $\Psi_E$, and quantitative spherical-cap necessity.

## Invariance, Convexity of \texorpdfstring{$\Psi_E$
{Psi}, and Quantitative Necessity}

**Lemma (Closure invariance and convexity of $\nu_E^\sharp$).** 
Let $d \ge 2$, let $\Sigma \subset \R^d$ be an admissible curved hypersurface, and let $E \subset [1,2]$ be nonempty with closure $\overline{E} \subset [1,2]$ and $\beta = \beta_E \in [0,1]$.

- For every $f \in C_c(\R^d)$, we have $\mathcal{M}_E^\Sigma f = \mathcal{M}_{\overline{E}}^\Sigma f$ everywhere \textup{(}hence $\mathcal{T}_E^\Sigma = \mathcal{T}_{\overline{E}}^\Sigma$ and $\|\mathcal{M}_E^\Sigma\|_{L^{p,1} \to L^{q,\infty}} = \|\mathcal{M}_{\overline{E}}^\Sigma\|_{L^{p,1} \to L^{q,\infty}}$\textup{)}, and $\Lambda_\delta^{(E)}(\alpha) \le \Lambda_\delta^{(\overline{E})}(\alpha) \le 6\,\Lambda_\delta^{(E)}(\alpha)$ for all $\alpha \in \R$ and $\delta \in (0,1]$, so $\nu_E^\sharp = \nu_{\overline{E}}^\sharp$ and $\mathcal{L}_E(\alpha,\nu) \sim \mathcal{L}_{\overline{E}}(\alpha,\nu)$.

- The function $\nu_E^\sharp : \R \to \R$ is convex and obeys $0 \le \nu_E^\sharp(\alpha_2) - \nu_E^\sharp(\alpha_1) \le \alpha_2 - \alpha_1$ for all $\alpha_1 \le \alpha_2$, with $\nu_E^\sharp(\alpha) = \beta$ for $\alpha \le 0$, $\alpha \le \nu_E^\sharp(\alpha) \le 1$ on $[0,1]$, and $\nu_E^\sharp(\alpha) = \alpha$ for $\alpha \ge \dim_{\mathrm{qA}} E$ \textup{(}where $\inf\{\alpha \ge 0 : \nu_E^\sharp(\alpha) = \alpha\} = \dim_{\mathrm{qA}} E$\textup{)}. Moreover, for every $\alpha \in \R$ and $\eta > 0$,
\[
A_E(\alpha,\eta) := \sup_{\delta \in (0,1]} \delta^{\nu_E^\sharp(\alpha) + \eta} \Lambda_\delta^{(E)}(\alpha) < \infty,
\]
so $\Lambda_\delta^{(\overline{E})}(\alpha) \le 6\,A_E(\alpha,\eta)\,\delta^{-(\nu_E^\sharp(\alpha) + \eta)}$ uniformly for $\delta \in (0,1]$.

**Proof.** 
For~\textup{(a)}, continuity of $t \mapsto |A_t^\Sigma f(x)|$ gives $\mathcal{M}_E^\Sigma f = \mathcal{M}_{\overline{E}}^\Sigma f$. For any subinterval $J = [a,b] \subset [1,2]$ with $|J| \ge \delta$, put $J_{+,1/2} := [a - \delta/2, b + \delta/2] \cap [1,2]$. Then $|J_{+,1/2}| \le |J| + \delta \le 2|J|$, so $J_{+,1/2}$ is covered by at most two subintervals of $[1,2]$ of length $|J|$, and every $x \in \overline{E} \cap J$ lies within $\delta/2$ of some $y \in E \cap J_{+,1/2}$.

Expanding each closed $\delta$-interval $[c, c+\delta]$ in a cover of $E \cap J_{+,1/2}$ by $\delta/2$ on both sides yields an interval of length $2\delta$ covered by two closed $\delta$-intervals, giving $N(\overline{E} \cap J, \delta) \le 4|J|^\alpha \Lambda_\delta^{(E)}(\alpha)$ and hence $\Lambda_\delta^{(\overline{E})}(\alpha) \le 4\Lambda_\delta^{(E)}(\alpha) \le 6\Lambda_\delta^{(E)}(\alpha)$.

For~\textup{(b)}, monotonicity and $1$-Lipschitzness follow from $1 \le |J|^{-(\alpha_2 - \alpha_1)} \le \delta^{-(\alpha_2 - \alpha_1)}$ for $\alpha_1 \le \alpha_2$ and $\delta \le |J| \le 1$, while convexity follows from H\"older's inequality in $\alpha$ applied to $|J|^{-\alpha} N(E \cap J, \delta)$.

For the boundary values, when $\alpha \le 0$ the supremum over $J$ is attained at $J = [1,2]$, giving $\nu_E^\sharp(\alpha) = \beta$. Picking $J = [t_0, t_0 + \delta]$ at $t_0 \in E$ (or $[t_0 - \delta, t_0]$ if $t_0 = 2$) gives $\nu_E^\sharp(\alpha) \ge \alpha$, while $N(E \cap J, \delta) \le 2|J|/\delta$ gives $\nu_E^\sharp(\alpha) \le \max(1,\alpha)$. Splitting subintervals according to $|J| \ge \delta^{1-\eta}$ versus $|J| < \delta^{1-\eta}$ identifies $\inf\{\alpha \ge 0 : \nu_E^\sharp(\alpha) = \alpha\}$ with $\dim_{\mathrm{qA}} E$, and finiteness of $A_E(\alpha,\eta)$ follows from the $\limsup$ definition combined with part~\textup{(a)}.

**Lemma (Half-spaces of $\mathcal{Q}(\beta,\beta)$ and convexity of $\Psi_E$).** 
Let $d \ge 2$, let $E \subset [1,2]$ be nonempty, and set $\beta = \beta_E \in [0,1]$.

- With the four affine functionals
\begin{align*}
E_1(u,v) &:= v - u, & E_2(u,v) &:= u - d v, \\
E_3(u,v) &:= d u - (1-\beta)v - (d-1), & E_{4,\beta\beta}(u,v) &:= 2\beta v - (d-1) + (d+1)(u-v),
\end{align*}
we have $\mathcal{Q}(\beta,\beta) = \{(u,v) \in \R^2 : E_1, E_2, E_3, E_{4,\beta\beta} \le 0\}$ \textup{(}which degenerates to a triangle when $\beta = 0$, where $Q_{3,0} = Q_{4,0} = (\frac{d}{d+1}, \frac{1}{d+1})$, or when $d = 2$ and $\beta = 1$, where $Q_{2,1} = Q_{3,1} = (\frac{1}{2}, \frac{1}{2})$\textup{)}. Moreover, $u(Q_{3,\beta}) - u(Q_{2,\beta}) = -\frac{(1-\beta)(d-1-\beta)}{(d-\beta+1)(d-1+\beta)} \le 0$ and $u(Q_{4,\beta}) < u(Q_{2,\beta})$, so $1 + \frac{\beta}{d-1} < p < q < \infty$ throughout $\Int(\mathcal{Q}(\beta,\beta))$.

- The functional $\Psi_E$ in~(eq:Psi-def) is continuous and jointly convex on $H_+$, equals $u - d v$ whenever $\nu_E^\sharp(\alpha(u,v)) = \alpha(u,v)$, and extends continuously to $\mathcal{Q}(\beta,\beta)$ via $\Psi_E(0,0) = 0$. The set $S(E)$ is compact and convex, contains the quadrilateral $\mathcal{Q}(1,1)$ \textup{(}which has positive area $\frac{(d-1)((d-2)(d^2+2)+2)}{2 d^2(d^2+1)}$\textup{)}, and satisfies
\begin{equation}
\overline{\Int(S(E))} = S(E), \qquad \Int(S(E)) = \big\{(u,v) \in \Int(\mathcal{Q}(\beta,\beta)) : \Psi_E(u,v) < 0\big\}.
\end{equation}

**Proof.** 
Part~\textup{(a)} follows by evaluating $E_1, E_2, E_3, E_{4,\beta\beta}$ at the vertices $Q_1, Q_{2,\beta}, Q_{3,\beta}, Q_{4,\beta}$.

For~\textup{(b)}, writing $L(u,v) := \frac{d-1}{2}(1 - u - v)$, perspective convexity of $(u,v) \mapsto v\,\nu_E^\sharp(L(u,v)/v)$ on $\{v > 0\}$ (with weights $\mu_1 = \frac{\lambda v_1}{v}$ and $\mu_2 = \frac{(1-\lambda)v_2}{v}$ for $v = \lambda v_1 + (1-\lambda)v_2$) shows that $\Psi_E$ is jointly convex on $H_+$. Near $(0,0)$ inside $\mathcal{Q}(\beta,\beta)$ we have $\alpha(u,v) \ge 1$, so Lemma~(lem:invariance)\textup{(b)} gives $\Psi_E(u,v) = u - d v$, proving continuity and convexity at $(0,0)$ via approximation along $(\eta,\eta) \to (0,0)$. Since $(u_\circ, v_\circ) := (\frac{1}{10}, \frac{1}{12}) \in \Int(\mathcal{Q}(1,1))$ obeys $\Psi_E(u_\circ, v_\circ) < 0$, ray extrapolation from $(u_\circ, v_\circ)$ proves~(eq:S-interior).

**Proposition (Quantitative necessity for curved hypersurfaces).** 
Let $d \ge 2$, let $\Sigma = \partial\Omega_\Sigma \subset \R^d$ be an admissible curved hypersurface with $0 \in \Omega_\Sigma$, and let $E \subset [1,2]$ be nonempty. For every $(u,v) = (1/p, 1/q) \in [0,1]^2 \setminus \{(0,0)\}$ such that $C := \|\mathcal{M}_E^\Sigma\|_{L^{p,1} \to L^{q,\infty}} < \infty$ \textup{(}interpreted as $L^\infty$ when $q = \infty$\textup{)}, we have $(u,v) \in S(E)$, $v > 0$, and~(eq:quant-nec). In particular, Theorem~(thm:endpoints)\textup{(a)} and $\overline{\mathcal{T}_E^\Sigma} \subset S(E)$ hold.

**Proof.** 
For any set $A \subset \R^d$ and $\rho > 0$, write $A^\rho := \{z \in \R^d : \dist(z, A) < \rho\}$ for its open $\rho$-neighborhood. Fix a point $\omega_1 \in \operatorname{argmax}_{\omega \in \Sigma} |\omega|$, so $|\omega_1| = M_\Sigma > 0$. Rotating coordinates so that $\nu_\Sigma(\omega_1) = e_d$, we have $h_0 := \langle \omega_1, e_d \rangle = M_\Sigma$, and by smoothness and strict convexity there exist constants $c_0, c_\Sigma, C_\Sigma > 0$ depending only on $\Sigma$ such that the cap $\Sigma_1 := \Sigma \cap B(\omega_1, c_0)$ is parameterized as $\omega(s') = \omega_1 + (s', \psi(s'))$ for $|s'| \le c_\Sigma$, where $\psi(0) = 0$, $\nabla\psi(0) = 0$, $|\psi(s')| \le C_\Sigma |s'|^2$, $|\nabla\psi(s')| \le C_\Sigma |s'|$, and $\langle \omega, \nu_\Sigma(\omega) \rangle \ge \frac{1}{2}M_\Sigma$ on $\Sigma_1$.

Since $0 \in \Omega_\Sigma$, the Minkowski gauge $\rho_\Sigma(z) := \inf\{t > 0 : z \in t\Omega_\Sigma\}$ lies in $C^\infty(\R^d \setminus \{0\})$ and satisfies $r_{\max}^{-1}|z| \le \rho_\Sigma(z) \le r_{\min}^{-1}|z|$ together with $\dist(z, t\Sigma) \sim_\Sigma |\rho_\Sigma(z) - t|$ for all $t \in [1,2]$.

By $C_c$-approximation, the restricted weak-type bound yields $\|\mathcal{M}_E^\Sigma \one_U\|_{L^{q,\infty}} \le C |U|^u$ for every bounded open set $U \subset \R^d$. Testing $U = B(0,R)$ as $R \to \infty$ gives $v \le u$ (so $E_1 \le 0$). For a fixed $t_0 \in E$ and $c_1 = c_1(\Sigma) > 0$, testing the thickened hypersurface $U := (t_0\Sigma)^{2 c_1 \delta}$ gives $A_{t_0}^\Sigma \one_U \equiv 1$ on $B(0, c_1\delta)$, and letting $\delta \to 0^+$ forces $u \le d v$ (so $E_2 \le 0$ and $v > 0$).

To establish the Minkowski term of~(eq:quant-nec) and $E_3 \le 0$, choose $c_0' = c_0'(\Sigma) > 0$ sufficiently small, take $\delta \in (0, c_0')$, and let $F_\delta \subset E$ be a maximal $\frac{8\delta}{M_\Sigma}$-separated subset, so $\# F_\delta \gtrsim_\Sigma N(E,\delta)$. For each $t \in F_\delta$, define the far cap-shell
\[
S_t^{\mathrm{far}} := \Big\{-t\omega' + s\nu_\Sigma(\omega') : \omega' \in \Sigma_1,\; \frac{5}{4}\delta < s < \frac{7}{4}\delta\Big\}.
\]
For distinct $t_1 < t_2$ in $F_\delta$, supporting-hyperplane separation of $\Omega_\Sigma$ gives $\dist(S_{t_1}^{\mathrm{far}}, S_{t_2}^{\mathrm{far}}) \ge \frac{1}{2}M_\Sigma(t_2 - t_1) - \frac{7}{4}\delta > 2\delta$. Thus the shells $\{S_t^{\mathrm{far}}\}_{t \in F_\delta}$ are pairwise disjoint, have total measure $\sim_\Sigma N(E,\delta)\delta$, and satisfy $A_t^\Sigma \one_{B(0,2\delta) \setminus \overline{B(0,\delta)}} \gtrsim_\Sigma \delta^{d-1}$ on $S_t^{\mathrm{far}}$, yielding $\delta^{d-1}(N(E,\delta)\delta)^v \lesssim_\Sigma C \delta^{d u}$. This establishes the second term of~(eq:quant-nec) and $E_3 \le 0$.

To prove the Legendre--Assouad bound, choose sufficiently small constants $c_0'' = c_0''(\Sigma) > 0$ and $c_2 = c_2(\Sigma) > 0$, let $\delta \in (0, c_0'')$, and let $J = [a_0, b_0] \subset [1,2]$ satisfy $\delta \le |J| \le 1$ and $E \cap J \ne \emptyset$. Set $\rho := \delta/|J| \in (0,1]$ and choose a maximal $\frac{4 c_2}{h_0}\delta$-separated subset $F_{J,\delta} \subset E \cap J$, so $\# F_{J,\delta} \gtrsim_\Sigma N(E \cap J, \delta)$. Define the thickened cap $U := \{a_0\omega(y') : |y'| \le \frac{1}{2}c_\Sigma \sqrt{\rho}\}^{2\delta}$ of measure $|U| \sim_\Sigma \delta\rho^{\frac{d-1}{2}}$, and for each $t \in F_{J,\delta}$ define the dual slab
\[
\Omega_t := \Big\{(a_0 - t)\omega_1 + (x', \eta_d) : |x'| \le c_2\frac{\delta}{\sqrt{\rho}},\; |\eta_d| \le c_2\delta\Big\}.
\]
The slabs $\{\Omega_t\}_{t \in F_{J,\delta}}$ are pairwise disjoint in the $e_d$-coordinate and have total measure $\sim_\Sigma N(E \cap J, \delta)\delta(\delta/\sqrt{\rho})^{d-1}$. For $x \in \Omega_t$ and $|s'| \le c_2\sqrt{\rho}$, setting $y' := \frac{t}{a_0}s' + \frac{1}{a_0}x'$ yields $|y'| \le \frac{1}{2}c_\Sigma\sqrt{\rho}$ and $|(x + t\omega(s')) - a_0\omega(y')| < \delta$ for $c_2$ sufficiently small. Hence $A_t^\Sigma \one_U(x) \gtrsim_\Sigma \rho^{\frac{d-1}{2}}$ on $\bigsqcup_{t \in F_{J,\delta}} \Omega_t$, which implies
\begin{equation}
\delta^{\nu_{\mathrm{crit}}(u,v)} |J|^{-\alpha(u,v)} N(E \cap J, \delta) \;\le\; (C_\Sigma'' C)^{1/v}
\end{equation}
for a constant $C_\Sigma'' = C_\Sigma''(\Sigma) > 0$. Taking the supremum over $J$ and $\delta$ in~(eq:cap-nec) proves~(eq:quant-nec) and $\Psi_E(u,v) \le 0$. Since $\nu_E^\sharp \ge \beta$ gives $E_{4,\beta\beta} \le 2\Psi_E \le 0$, we conclude $(u,v) \in S(E)$ and $\overline{\mathcal{T}_E^\Sigma} \subset S(E)$.

On the bottom edge $u = d v$, we have $\alpha(u,v) = \nu_{\mathrm{crit}}(u,v)$, so~(eq:quant-nec) forces $\mathcal{A}^{\alpha(u,v)}(E) < \infty$ and refutes restricted weak type throughout $(Q_{4,\gamma_{\mathrm{A}}}, Q_{4,\gamma}]$. For $E = \{1 + 2^{-\sqrt{n}} : n \ge 1\} \cup \{1\}$, evaluating covering numbers on $J_N = [1 + 2^{-\sqrt{N + \lfloor \sqrt{N} \rfloor}},\, 1 + 2^{-\sqrt{N}}]$ gives $\gamma = 0 < 1 = \gamma_{\mathrm{A}}$ and $\mathcal{A}^\alpha(E) = \infty$ for all $\alpha < 1$.

Finally, when $d \ge 3$, let $f_\varepsilon \in C_c(\R^d)$ be scale-$(\varepsilon/4)$-smoothed truncations of
\[
y \longmapsto |y|^{-(d-1)}\big(\log(e/|y|)\big)^{-1}\one_{\{\varepsilon \le |y| \le 1/2\}}(y).
\]
For every $1 < r \le \infty$, these truncations obey $\sup_{\varepsilon > 0} \|f_\varepsilon\|_{L^{d/(d-1), r}} < \infty$. Evaluating at $t(x) = \rho_\Sigma(-x)$ on the positive-measure annulus $\{\frac{9}{8} \le \rho_\Sigma(-x) \le \frac{15}{8}\}$ yields $\mathcal{M}_{[1,2]}^\Sigma f_\varepsilon(x) \gtrsim \log\log(1/\varepsilon) \to \infty$, refuting $L^{d/(d-1), r} \to L^{q_0,\infty}$ on $[Q_{2,1}, Q_{3,1}]$.

## Polar-Dual \texorpdfstring{$TT^*$
{TT*}, Conic Bilinear Restriction, and Proof of Theorem~(thm:endpoints)}

Assume $0 \in \Omega_\Sigma$ throughout this section. We normalize the Fourier transform by $\widehat{f}(\xi) = \int_{\R^d} f(x) e^{-i\langle x,\xi\rangle}\,dx$. Fix a radial cutoff $\chi \in C_c^\infty(\{\frac{1}{2} \le |\xi| \le 2\})$ with $0 \le \chi \le 1$ and $\sum_{j \in \Z} \chi(2^{-j}\xi) = 1$ for $\xi \ne 0$, and put $\chi_0(\xi) := 1 - \sum_{j=1}^\infty \chi(2^{-j}\xi) \in C_c^\infty(\{|\xi| \le 2\})$ and $\chi_j(\xi) := \chi(2^{-j}\xi)$ for $j \ge 1$. Set $A_t^{\Sigma,j} f := A_t^\Sigma(\check{\chi}_j * f)$ and $M_E^{\Sigma,j} f(x) := \sup_{t \in E} |A_t^{\Sigma,j} f(x)|$, so that $\mathcal{M}_E^\Sigma f(x) \le \sum_{j=0}^\infty M_E^{\Sigma,j} f(x)$ for every $f \in \mathcal{S}(\R^d)$.

**Lemma (Polar-dual curvature, stationary phase, and $q$-th power FTC transfer).** 
Let $d \ge 2$ and let $\Sigma = \partial\Omega_\Sigma \subset \R^d$ be admissible with $0 \in \Omega_\Sigma$.

- *Support functions and stationary phase.* For $\xi \ne 0$, set $h_+(\xi) := \max_{\omega \in \Sigma} \langle \omega,\xi \rangle$ and $h_-(\xi) := h_+(-\xi)$. Both functions are smooth, positive, and $1$-homogeneous with $r_{\min}|\xi| \le h_\pm(\xi) \le r_{\max}|\xi|$ and $\nabla h_+(\xi) = \nu_\Sigma^{-1}(\xi/|\xi|) \in \Sigma$. Each polar dual $\Sigma_\pm^\circ := \{h_\pm = 1\}$ is smooth and encloses $0$ with $\II_{\Sigma_\pm^\circ} > 0$, whence $\langle \nabla^2 h_\pm(\xi) v, v \rangle \ge c_1(\Sigma)|\xi|^{-1}|v|^2$ for all $v \in \xi^\perp$. Moreover, for $|\eta| \ge \frac{1}{8}$ and every multi-index $\kappa \in \Z_{\ge 0}^d$,
\begin{equation}
\begin{aligned}
\widehat{\sigma_\Sigma}(-\eta) &= \int_\Sigma e^{i\langle \omega,\eta\rangle}\,d\sigma_\Sigma(\omega) = e^{i h_+(\eta)} b_+(\eta) + e^{-i h_-(\eta)} b_-(\eta), \\
|\partial_\eta^\kappa b_\pm(\eta)| &\le C_{\kappa,\Sigma}|\eta|^{-\frac{d-1}{2} - |\kappa|}.
\end{aligned}
\end{equation}

- *Unified $q$-th power FTC transfer and elementary $L^1$/$L^2$ bounds.* For $h \in (0,1]$, partition $[1,2]$ into $M_h := \lceil h^{-1} \rceil$ intervals $I_{k,h} = [a_k, a_k + \tilde{h}]$ of length $\tilde{h} := M_h^{-1} \in [\frac{1}{2}h, h]$, and set $\mathcal{E}_{(h)} := \{a_k : I_{k,h} \cap E \ne \emptyset\}$ \textup{(}so $\#\mathcal{E}_{(h)} \le 3 N(E,h)$\textup{)} and $F_{(h)}^{(s)} := \mathcal{E}_{(h)} + s$ for $s \in [0,\tilde{h}]$ \textup{(}writing $F_j^{(s)} := F_{(2^{-j})}^{(s)}$\textup{)}. For every $1 \le q < \infty$ and $f \in \mathcal{S}(\R^d)$, equipping $Y_s := (\R^d \times F_{(h)}^{(s)}, dx \times \#)$ with the product of Lebesgue and counting measure,
\begin{equation}
\begin{aligned}
\|M_E^{\Sigma,j} f\|_{L^q(\R^d)}^q
&\le \|A_t^{\Sigma,j} f\|_{L^q(Y_0)}^q
+ q\left(\int_0^{\tilde{h}} \|A_t^{\Sigma,j} f\|_{L^q(Y_s)}^q\,ds\right)^{\!\frac{q-1}{q}} \\
&\qquad \times \left(\int_0^{\tilde{h}} \|\partial_t A_t^{\Sigma,j} f\|_{L^q(Y_s)}^q\,ds\right)^{\!\frac{1}{q}}.
\end{aligned}
\end{equation}
Consequently, with a constant $C = C(d,\Sigma,\chi)$: \textup{(i)}~$\|M_{[1,2]}^{\Sigma,0} f\|_{L^q} \le C\|f\|_{L^p}$ for all $1 \le p \le q \le \infty$; and \textup{(ii)}~for every $j \ge 1$,
\begin{align*}
\|M_{[1,2]}^{\Sigma,j} f\|_{L^\infty} &\le C 2^j\|f\|_{L^1}, \qquad
\|M_E^{\Sigma,j} f\|_{L^1} \le C N(E,2^{-j})\|f\|_{L^1}, \\
\|M_E^{\Sigma,j} f\|_{L^2} &\le C 2^{-j\frac{d-1}{2}} N(E,2^{-j})^{1/2}\|f\|_{L^2}.
\end{align*}

**Proof.** 
For~\textup{(a)}, the Gauss polarity map $\Pi(\omega) := \frac{\nu_\Sigma(\omega)}{\langle \omega, \nu_\Sigma(\omega) \rangle}$ is a diffeomorphism $\Sigma \xrightarrow{\sim} \Sigma_+^\circ$ satisfying $\II_{\Sigma_+^\circ}(d\Pi_\omega v, d\Pi_\omega v) = \frac{\II_\Sigma(v,v)}{|\omega|\langle \omega,\nu_\Sigma(\omega)\rangle} > 0$, which yields $\nabla^2 h_\pm(\xi)|_{\xi^\perp} \ge c_1(\Sigma)|\xi|^{-1} I_{d-1}$ by $1$-homogeneity and compactness of $\Sph^{d-1}$. Stationary phase~\cite[Ch.~VIII, \S3, Theorem~1]{Stein1993} then proves~(eq:stat-phase).

For~\textup{(b)}, applying the fundamental theorem of calculus to $t \mapsto |A_t^{\Sigma,j} f(x)|^q$ on each interval $I_{k,h}$, summing over $a_k \in \mathcal{E}_{(h)}$, integrating over $x \in \R^d$ by Tonelli's theorem, and applying H\"older's inequality yield~(eq:q-ftc). Differentiating the multiplier gives
\begin{equation}
\partial_t\big[\chi(2^{-j}\xi)\widehat{\sigma_\Sigma}(-t\xi)\big]
= 2^j \sum_{a=1}^d \big[i(2^{-j}\xi_a)\widetilde{\chi}(2^{-j}\xi)\big]\big[\chi(2^{-j}\xi)\widehat{(\omega_a \sigma_\Sigma)}(-t\xi)\big],
\end{equation}
where $\widetilde{\chi} \in C_c^\infty(\{\frac{1}{4} \le |\xi| \le 4\})$ equals $1$ on $\supp\chi$ and each signed measure splits as $\omega_a \sigma_\Sigma = (\omega_a + 2 M_\Sigma)\sigma_\Sigma - 2 M_\Sigma\sigma_\Sigma$ into smooth positive measures on $\Sigma$. Evaluating~(eq:q-ftc) at $(j,h) = (0,1)$ and $(j,2^{-j})$ for $q \in \{1,2\}$, together with the graph-patch kernel bound $\|(\widetilde{\sigma}_\Sigma)_t * \check{\chi}_j\|_{L^\infty} \lesssim_\Sigma 2^j$ (integrating $|\check{\chi}_j(z)| \lesssim 2^{jd}(1 + 2^j|z|)^{-(d+1)}$ over $(d-1)$ tangential coordinates), proves~\textup{(i)} and~\textup{(ii)}.

To keep the oscillatory phase decoupled from the smooth amplitude in $t$ without incurring unwanted derivatives of the Fourier series, we apply the fundamental theorem of calculus on $2^{-j}$-grids *before* expanding the stationary-phase amplitude in $t$, then execute a shift-invariant $TT^*$ argument on $\R^d \times F_j^{(s)}$.

**Proposition (Curved polar-dual single-scale $TT^*$ estimate).** 
Let $d \ge 2$, let $\Sigma \subset \R^d$ be admissible with $0 \in \Omega_\Sigma$, let $2 \le q_0 < \infty$, and put $\alpha_0 := \frac{d-1}{2}(\frac{q_0}{2} - 1) \ge 0$. There exists $C = C(d,\Sigma,q_0) > 0$ \textup{(}independent of $j$ and $E$\textup{)} such that for every nonempty $E \subset [1,2]$, every $j \ge 1$, and every $f \in L^2(\R^d)$,
\begin{equation}
\|M_E^{\Sigma,j} f\|_{L^{q_0}(\R^d)} \le C\, j^{1/2}\, 2^{j\left(\frac{d+1}{2}\left(\frac{1}{2}-\frac{1}{q_0}\right)-\frac{d-1}{2}\right)} \big(\Lambda_{2^{-j}}^{(E)}(\alpha_0)\big)^{1/q_0} \|f\|_{L^2(\R^d)}.
\end{equation}
Moreover, whenever $q_0 > 2$ \textup{(}equivalently $\alpha_0 > 0$\textup{)}, the $j^{1/2}$ factor drops in weak-$L^{q_0}$:
\begin{equation}
\|M_E^{\Sigma,j} f\|_{L^{q_0,\infty}(\R^d)} \le C\, 2^{j\left(\frac{d+1}{2}\left(\frac{1}{2}-\frac{1}{q_0}\right)-\frac{d-1}{2}\right)} \big(\Lambda_{2^{-j}}^{(E)}(\alpha_0)\big)^{1/q_0} \|f\|_{L^2(\R^d)}.
\end{equation}

**Proof.** 
By Lemma~(lem:invariance)\textup{(a)} we may assume $E$ is compact and $f \in \mathcal{S}(\R^d)$. First apply the fundamental theorem of calculus on each interval $I_{k,2^{-j}}$ to $t \mapsto A_t^{\Sigma,j} f(x)$, expressing $\partial_t A_t^{\Sigma,j} f$ via~(eq:dt-mult) in terms of the smooth positive measures $\sigma' \in \{\sigma_\Sigma, (\omega_a + 2 M_\Sigma)\sigma_\Sigma\}$ and the $L^2$-bounded Fourier multipliers $\widehat{R_{j,a} g}(\xi) := i(2^{-j}\xi_a)\widetilde{\chi}(2^{-j}\xi)\widehat{g}(\xi)$ ($1 \le a \le d$).

Next fix $\psi_0 \in C_c^\infty((\frac{1}{2}, 4))$ with $\psi_0 \equiv 1$ on $[1,2]$, so that $|2^j t \zeta| \ge \frac{1}{2}$ on $\supp\psi_0 \times \supp\chi$ for all $j \ge 1$. Expand $t \mapsto \psi_0(t)\chi(\zeta) 2^{j\frac{d-1}{2}} b_\pm^{\sigma'}(2^j t \zeta)$ in a $6$-periodic Fourier series on $(0,6)$. Integrating by parts three times in $t$ and using~(eq:stat-phase) shows that the Fourier coefficients satisfy $|\partial_\zeta^\kappa a_{j,\pm,n}^{\sigma'}(\zeta)| \lesssim_{\kappa,\Sigma} (1 + |n|)^{-3}$ uniformly in $j$ for every multi-index $\kappa \in \Z_{\ge 0}^d$, so the corresponding multipliers $A_{j,\pm,n}^{\sigma'}$ satisfy $\|A_{j,\pm,n}^{\sigma'}\|_{L^p \to L^p} \lesssim (1 + |n|)^{-3}$ uniformly in $j$.

Now fix $\varphi_1 \in C_c^\infty(\{\frac{1}{4} \le |\xi| \le 4\})$ equal to $1$ on $\supp\chi$, set $g_{n,\sigma'} := A_{j,\pm,n}^{\sigma'} f$, and write $U_\pm^j g(x,t) := (e^{\pm i t h_\pm(D)}\varphi_1(2^{-j}D) g)(x)$. Combining the grid estimate with the Fourier series yields
\begin{equation}
\begin{aligned}
\sup_{t \in E} |A_t^{\Sigma,j} f(x)|
\lesssim 2^{-j\frac{d-1}{2}} \sum_{\pm, n, \sigma'} \Bigg(&\sup_{t' \in F_j^{(0)}} |U_\pm^j g_{n,\sigma'}(x,t')| \\[-2pt]
&+ 2^j \int_0^{2^{-j}} \sum_{a=1}^d \sup_{t' \in F_j^{(s)}} |U_\pm^j R_{j,a} g_{n,\sigma'}(x,t')|\,ds\Bigg).
\end{aligned}
\end{equation}
Applying Minkowski's inequality to~(eq:ftc-before-fourier) in $L^{q_0}(\R^d)$ and in the normable space $\|\cdot\|_{L^{q_0,\infty}}^*$ ($q_0 > 1$), followed by $\|\sup_{t' \in F_j^{(s)}} |H(\cdot,t')|\|_{L^{q_0,\infty}} \le \|H\|_{L^{q_0,\infty}(X_s)}$ on the product space $X_s := (\R^d \times F_j^{(s)}, dx \times \#)$, reduces~(eq:ttstar-strong)--(eq:ttstar-weak) to estimating $U_\pm^j$ from $L^2(\R^d)$ to $L^{q_0}(X_s)$ and $L^{q_0,\infty}(X_s)$ uniformly in $s \in [0, 2^{-j}]$.

Put $X := X_s$ with product measure $\mu := dx \times \#$, set $F := F_j^{(s)}$, and write $\mathcal{T}_j g(x,t) := U_\pm^j g(x,t)$. Partition $F \times F$ into $\mathcal{Z}_{0,j}(t) := \{t' \in F : |t - t'| < 2^{-j}\}$ and $\mathcal{Z}_{n,j}(t) := \{t' \in F : 2^{n-j-1} \le |t - t'| < 2^{n-j}\}$ for $1 \le n \le j + 1$. Then $S^j := \mathcal{T}_j \mathcal{T}_j^* = \sum_{n=0}^{j+1} S_{n,j}$, where $S_{n,j}$ has kernel $2^{jd} \mathcal{K}(2^j(x - x'), 2^j(t - t'))$ with
\[
\mathcal{K}(W,T) := (2\pi)^{-d} \int_{\R^d} |\varphi_1(\xi)|^2 e^{i(\pm T h_\pm(\xi) + \langle W,\xi\rangle)}\,d\xi.
\]
By Lemma~(lem:basic-osc)\textup{(a)}, $h_\pm$ is smooth and $1$-homogeneous with $r_{\min}|\xi| \le h_\pm(\xi) \le r_{\max}|\xi|$ and $\nabla^2 h_\pm(\xi)|_{\xi^\perp} \ge c_1(\Sigma)|\xi|^{-1} I_{d-1}$. Passing to $h_\pm$-polar coordinates $\xi = r\zeta$ ($\zeta \in \Sigma_\pm^\circ$, where $|\zeta| \le r_{\min}^{-1}$), $d$-fold radial integration by parts when $|W| \le \frac{r_{\min}}{2}|T|$ and stationary phase on the strictly convex level sets $\{h_\pm = r\}$ when $|W| > \frac{r_{\min}}{2}|T|$ yield $|\mathcal{K}(W,T)| \lesssim_\Sigma 2^{-n\frac{d-1}{2}}$ (trivial on $\mathcal{Z}_{0,j}$). Hence $\|S_{n,j}\|_{L^1(X) \to L^\infty(X)} \lesssim 2^{jd} 2^{-n\frac{d-1}{2}}$.

On the other hand, covering $[t - 2^{n-j} - 2^{-j}, t + 2^{n-j} + 2^{-j}] \cap [1,2]$ by at most $4$ subintervals of length $\min(1, 2^{n-j})$ shows that $\#\mathcal{Z}_{n,j}(t) \lesssim 2^{(n-j)\alpha_0}\Lambda_{2^{-j}}^{(E)}(\alpha_0)$ uniformly in $t \in F$. By spatial unitarity and Schur's test, $\|S_{n,j}\|_{L^2(X) \to L^2(X)} \lesssim 2^{(n-j)\alpha_0}\Lambda_{2^{-j}}^{(E)}(\alpha_0)$.

Setting $B := 2^{j\frac{d+1}{2}(\frac{1}{2} - \frac{1}{q_0})}(\Lambda_{2^{-j}}^{(E)}(\alpha_0))^{1/q_0}$, Riesz--Thorin interpolation on $X$ cancels $n$ identically to give $\|S_{n,j}\|_{L^{q_0'}(X) \to L^{q_0}(X)} \lesssim B^2$; summing $0 \le n \le j + 1$ yields $\|\mathcal{T}_j\|_{L^2 \to L^{q_0}(X)} \lesssim j^{1/2} B$ and proves~(eq:ttstar-strong).

When $q_0 > 2$, we have $\alpha_0 > 0$. For any finite-measure subset $\Omega \subset X$ and any measurable function $H$ on $X$ with $|H| \le \one_\Omega$, set $R := (2^{j(d + \alpha_0)}\mu(\Omega)/\Lambda_{2^{-j}}^{(E)}(\alpha_0))^{\frac{4}{(d-1)q_0}}$ and split
\[
\langle S^j H, H \rangle = \sum_{2^n < R} \langle S_{n,j} H, H \rangle + \sum_{2^n \ge R} \langle S_{n,j} H, H \rangle.
\]
Using the $L^2 \to L^2$ bound for $2^n < R$ and the $L^1 \to L^\infty$ bound for $2^n \ge R$ yields $\|\mathcal{T}_j^* H\|_{L^2(\R^d)}^2 = \langle S^j H, H \rangle \lesssim B^2 \mu(\Omega)^{2/q_0'}$. Applying this to $\Omega := \{|\mathcal{T}_j g| > \lambda\}$ and $H := \operatorname{sgn}(\mathcal{T}_j g)\one_\Omega$ for any $g \in L^2(\R^d)$ and $\lambda > 0$ gives $\lambda\mu(\Omega) \le \langle g, \mathcal{T}_j^* H \rangle \lesssim B\|g\|_{L^2}\mu(\Omega)^{1/q_0'}$, which removes the $j^{1/2}$ loss and proves~(eq:ttstar-weak).

We now assemble the interpolation and Bourgain $J$-split machinery needed to pass from dyadic bounds to interior strong type and sharp boundary restricted weak-type estimates.

**Lemma (Linearized Riesz--Thorin and unified Bourgain $J$-split).** 
The following hold:

- Let $d \ge 2$ and let $\Sigma \subset \R^d$ be admissible with $0 \in \Omega_\Sigma$. For any nonempty $E \subset [1,2]$, $(u,v) \in [\frac{1}{2}, 1) \times (0,1]$ with $u + v \le 1$, $\alpha_0 = \alpha(u,v)$, and constants $A > 0$, $\nu_0 \ge 0$, $\eta > 0$ obeying $\Lambda_{2^{-j}}^{(E)}(\alpha_0) \le A\,2^{j(\nu_0 + \eta)}$ \textup{(}$j \ge 1$\textup{)}, setting $\Psi^{\nu_0}(u,v) := v\nu_0 - (\frac{d-1}{2} - \frac{d+1}{2}(u-v))$, we have
\[
\|M_E^{\Sigma,j}\|_{L^p \to L^q} \le C(d,\Sigma,u,v,\eta)\, A^v\, 2^{j(\Psi^{\nu_0}(u,v) + \eta)}.
\]
Likewise, if $A > 0$, $\beta \ge 0$, $\eta > 0$, $N(E, 2^{-j}) \le A\,2^{j(\beta + \eta)}$, and $u \in [\frac{1}{2}, 1)$, then
\[
\|M_E^{\Sigma,j}\|_{L^p \to L^p} \le C(d,\Sigma,u,\eta)\, A^u\, 2^{j(\beta u - (d-1)(1-u) + \eta)}.
\]

- *Unified Bourgain $J$-split.* Let $(X,\mu)$ and $(Y,\nu)$ be $\sigma$-finite measure spaces, and put $\|g\|_{X_q} := \|g\|_{L^1}$ for $q = 1$, $\|g\|_{L^{q,\infty}}^*$ for $1 < q < \infty$, and $\|g\|_{L^\infty}$ for $q = \infty$. Suppose nonnegative sublinear operators $\{T_j\}_{j \ge 1}$ \textup{(}monotone or $L^1 \cap L^\infty$-continuous\textup{)} satisfy
\[
\|T_j \one_F\|_{X_{q_a}(Y,\nu)} \le M_a 2^{j\delta_a}\mu(F)^{u_a}, \qquad
\|T_j \one_F\|_{X_{q_b}(Y,\nu)} \le M_b 2^{-j\delta_b}\mu(F)^{u_b}
\]
for every finite-measure measurable set $F \subset X$, where $1 \le q_a, q_b \le \infty$, $(q_a, q_b) \notin \{(1,1), (\infty,\infty)\}$, and $\delta_a, \delta_b > 0$. Setting $\tau := \frac{\delta_a}{\delta_a + \delta_b}$, $u_0 := (1-\tau)u_a + \tau u_b$, $v_0 := (1-\tau)/q_a + \tau/q_b \in (0,1)$, and $(p_0, q_0) := (1/u_0, 1/v_0)$, we have
\[
\Big\|\sum_{j=1}^\infty T_j\Big\|_{L^{p_0,1}(X,\mu) \to L^{q_0,\infty}(Y,\nu)} \;\lesssim_{q_a,q_b,\delta_a,\delta_b}\; M_a^{1-\tau} M_b^\tau.
\]

**Proof.** 
Applying Riesz--Thorin interpolation on finite Borel-selector linearizations between Lemma~(lem:basic-osc)\textup{(b)} at $(1,0)$ (or $(1,1)$) and estimate~(eq:ttstar-strong) of Proposition~(prop:ttstar) (absorbing $j^{1/2}$ into $2^{j\eta}$) proves part~\textup{(a)}.

For~\textup{(b)}, fix measurable $F \subset X$ with $0 < \mu(F) < \infty$ and $\lambda > 0$, set $A_F := \lambda^{-1} M_a \mu(F)^{u_a}$ and $B_F := \lambda^{-1} M_b \mu(F)^{u_b}$, and split $\sum_{j=1}^\infty T_j \one_F = \sum_{1 \le j \le J} T_j \one_F + \sum_{j > J} T_j \one_F$. When $q_a, q_b < \infty$, define $J_* \in \R$ by $2^{J_*(\delta_a q_a + \delta_b q_b)} = B_F^{q_b} / A_F^{q_a}$ and take $J := \max(0, \lfloor J_* \rfloor)$.

When $q_a = \infty$ (respectively $q_b = \infty$), define $J_*$ so that the head sum (respectively tail sum) is bounded pointwise by $\lambda/2$ and take $J := \max(0, \lfloor J_* \rfloor)$ (respectively $J := \max(0, \lceil J_* \rceil)$). Applying Markov's inequality in $X_{q_a}$ and $X_{q_b}$ gives $\|\sum_{j=1}^\infty T_j \one_F\|_{L^{q_0,\infty}(Y,\nu)} \lesssim M_a^{1-\tau} M_b^\tau \mu(F)^{u_0}$, which upgrades from characteristic functions to $L^{p_0,1}(X,\mu) \to L^{q_0,\infty}(Y,\nu)$ by Stein--Weiss~\cite[Ch.~V, Theorem~3.13]{SteinWeiss1971}.

In dimension $d = 2$, single-scale $TT^*$ stops at $u = 1/2$, while $q_\circ = 4$ Plancherel yields zero Sobolev decay. To penetrate $u < 1/2$ on $\partial_{\mathrm{II}} S(E)$ and obtain the $L^5$ decay required on the diagonal at $\beta = 1$, we use two-dimensional conic bilinear restriction at $q_\circ \in (\frac{10}{3}, 4)$ via Candy~\cite{Candy2019} and Jungjin Lee~\cite{LeeJ2011} (extending Sanghyuk Lee~\cite{LeeS2006} without $\varepsilon$-loss in the oscillatory scale).

**Proposition (Curved 2D conic bilinear restriction, Regime~II equivalence, and $L^5$ decay).** 
Let $d = 2$, let $\Sigma \subset \R^2$ be admissible with $0 \in \Omega_\Sigma$, and let $E \subset [1,2]$ be nonempty.

- For every $\alpha_0 \in (\frac{1}{3}, 1]$, every $q \in (\frac{8}{3} + 2\alpha_0, \infty)$ with $\frac{1}{p} = 1 - \frac{1 + 2\alpha_0}{q}$, and every $j \ge 1$,
\begin{equation}
\|M_E^{\Sigma,j} f\|_{L^q(\R^2)}
\;\lesssim_{\Sigma,\alpha_0,q}\; \big(\Lambda_{2^{-j}}^{(E)}(\alpha_0)\big)^{1/q}\, 2^{j\left(1 - \frac{3 + 3\alpha_0}{q}\right)} \|f\|_{L^p(\R^2)}.
\end{equation}

- For every $(u_0,v_0) \in \partial_{\mathrm{II}} S(E)$ \textup{(}so $\alpha_0 = \alpha(u_0,v_0) \in (\frac{1}{3}, 1]$, $\nu_0 = \nu_E^\sharp(\alpha_0) = \nu_{\mathrm{crit}}(u_0,v_0)$, and $\nu_0 - \alpha_0 < \frac{1}{3}$\textup{)}, we have $\|\mathcal{M}_E^\Sigma\|_{L^{p_0,1} \to L^{q_0,\infty}} \lesssim_{\Sigma,u_0,v_0} \mathcal{L}_E(\alpha_0,\nu_0)^{v_0}$.

- For every $j \ge 1$,
\begin{equation}
\begin{aligned}
\|A_t^{\Sigma,j} f\|_{L^5(\R^2 \times [1,2])} + 2^{-j}\|\partial_t A_t^{\Sigma,j} f\|_{L^5(\R^2 \times [1,2])} &\;\lesssim_{\Sigma}\; 2^{-\frac{1}{4}j}\|f\|_{L^5(\R^2)}, \\
\|M_{[1,2]}^{\Sigma,j} f\|_{L^5(\R^2)} &\;\lesssim_{\Sigma}\; 2^{-\frac{1}{20}j}\|f\|_{L^5(\R^2)}.
\end{aligned}
\end{equation}

**Proof.** 
Assume $N := 2^j \ge 16$, as Lemma~(lem:basic-osc)\textup{(b)} handles $1 \le j \le 3$. Along the interpolation line $\frac{2}{p} = \frac{q_\circ}{q}$ between the bilinear $L^2 \times L^2 \to L^{q_\circ/2}$ estimate~(eq:bilinear-scale) below and $(\infty,\infty)$, the angular power of $\theta$ vanishes at the unique index $q_* = \frac{1}{2}(q_\circ + 2 + 4\alpha_0)$, placing $(1/p_*, 1/q_*)$ on the target ray $L_{\alpha_0} := \{(u,v) : u + (1 + 2\alpha_0)v = 1\}$. Choosing $q_\circ \in (\frac{10}{3}, \min(4, 2 + 4\alpha_0, 2q - 2 - 4\alpha_0))$ ensures simultaneously that $q_\circ > \frac{10}{3}$ (for conic bilinear restriction), $p_* > 2$ (since $q_* > q_\circ$), and $q_* < q$ (allowing real interpolation with $(1,0)$ to reach $(1/p, 1/q)$):
\begin{equation}
\begin{aligned}
q_\circ &:= \frac{1}{2}\Big(\frac{10}{3} + \min\big(4,\; 2+4\alpha_0,\; 2q - 2 - 4\alpha_0\big)\Big) \in \Big(\frac{10}{3}, 4\Big), \\
q_* &:= \frac{q_\circ + 2 + 4\alpha_0}{2} \in (q_\circ, q), \qquad
p_* := \frac{2 q_*}{q_\circ} \in (2, q_*).
\end{aligned}
\end{equation}

We first prove the curved two-dimensional conic bilinear restriction bound at scale $(N,\theta)$. Write $U_m f_m(x,t) := (e^{\pm i t h_\pm(D)} f_m)(x)$ (the minus branch reduces to $e^{+i t h_+(D)}$ by complex conjugation alone via the Fourier change of variables $\xi \mapsto -\xi$, giving $\overline{(e^{-i t h_-(D)} f)(x)} = (e^{+i t h_+(D)} \overline{f})(x)$). We claim there exists $c_0 = c_0(\Sigma) \in (0, \frac{1}{400}]$ such that for all $q_\circ \in (\frac{10}{3}, 4)$, all $\theta \in [N^{-1/2}, c_0]$, all arcs $\Theta_1, \Theta_2 \subset \Sph^1$ of length at most $2\theta$ with $\dist(\Theta_1,\Theta_2) \in [\frac{1}{2}\theta, 12\theta]$ (or $\le 12\theta$ if $\theta \le 2 N^{-1/2}$), and all $f_m$ with $\supp\widehat{f_m} \subset \{\frac{1}{4}N \le |\xi| \le 4N,\, \xi/|\xi| \in \Theta_m\}$,
\begin{equation}
\begin{aligned}
\|(U_1 f_1)(U_2 f_2)\|_{L^{q_\circ/2}(\R^2 \times [1,2])} &\;\lesssim_{\Sigma,q_\circ}\; N^{2 - \frac{6}{q_\circ}} \theta^{1 - \frac{6}{q_\circ}} \|f_1\|_{L^2}\|f_2\|_{L^2}, \\
\|(U_1 f_1)(U_2 f_2)\|_{L^\infty(\R^2 \times [1,2])} &\;\lesssim_{\Sigma}\; N\theta^2 \|f_1\|_{L^\infty}\|f_2\|_{L^\infty}.
\end{aligned}
\end{equation}
The $(\infty,\infty)$ bound follows by covering $\Theta_m$ by $O(\theta N^{1/2})$ caps of width $N^{-1/2}$ and performing $3$-fold integration by parts in rotated parabolic coordinates, while Plancherel and Cauchy--Schwarz yield the $L^{q_\circ/2}$ bound when $\theta \le 2 N^{-1/2}$.

For $2 N^{-1/2} < \theta \le c_0$, set $r := q_\circ/2 \in (\frac{5}{3}, 2)$ and $\tilde{\lambda} := N\theta^2 \ge 4$. Partition $\Theta_m$ into $c_{\mathrm{sub}}\theta$-subarcs, where $c_{\mathrm{sub}} = c_{\mathrm{sub}}(\Sigma) \in (0, \frac{1}{20}]$ is chosen small enough for the normal-variation hypotheses of Candy~\cite[Lemma~2.1]{Candy2019} on each pair of subarcs, rotate the center of the first subarc to $e_1$ via $R_{\omega_0} \in SO(2)$, and define $\tilde{x} := R_{\omega_0}^T x$, $F_{\omega_0}(s) := h_+(R_{\omega_0}(1,s))$, and $c_\Sigma := F_{\omega_0}''(0) \ge c_{\min}(\Sigma) > 0$.

Substituting $\xi = N R_{\omega_0}(\eta_1, \theta\eta_2)$, setting $g_m(\eta) := \widehat{f_m}(N R_{\omega_0}(\eta_1, \theta\eta_2))$ with smooth localization cutoffs $\tilde{a}_m \in C_c^\infty$ equal to $1$ on $\supp g_m$, and changing variables to
\[
(\tilde{y}_1, \tilde{y}_2, \tau) := \Big(\theta^{-2}\big(\tilde{x}_1 + t F_{\omega_0}(0)\big) - 100\tau,\; \theta^{-1}\big(\tilde{x}_2 + t F_{\omega_0}'(0)\big),\; \frac{1}{2} c_\Sigma t\Big)
\]
gives $dx\,dt \sim \theta^3 d\tilde{y}\,d\tau$, $\|g_m\|_{L^2(d\eta)} \sim N^{-1}\theta^{-1/2}\|f_m\|_{L^2}$, and $U_m f_m(x,t) = N^2\theta\,(\mathcal{W}_m^{\tilde{\lambda}} g_m)(\tilde{y},\tau)$, where $\mathcal{W}_m^{\tilde{\lambda}} g_m(\tilde{y},\tau) := (2\pi)^{-2}\int e^{i\tilde{\lambda}\widetilde{\Psi}_\theta(\tilde{y},\tau;\eta)} \tilde{a}_m(\eta) g_m(\eta)\,d\eta$ has the $1$-homogeneous cone phase
\[
\widetilde{\Psi}_\theta(\tilde{y},\tau;\eta) = \langle \tilde{y},\eta \rangle + \tau\Big(100\eta_1 + \frac{\eta_2^2}{\eta_1}\Big) + \tau\theta\eta_1 \tilde{r}_\theta\Big(\frac{\eta_2}{\eta_1}\Big) = \langle \tilde{y},\eta \rangle + \tau q_\theta(\eta),
\]
with smooth $\tau$-independent remainder $\tilde{r}_\theta$ from the second-order Taylor expansion of $F_{\omega_0}(\theta s)$ at $0$ and $\tau$-independent dispersion relation $q_\theta(\eta) := 100\eta_1 + \frac{\eta_2^2}{\eta_1} + \theta\eta_1 \tilde{r}_\theta(\frac{\eta_2}{\eta_1})$. This phase obeys $\operatorname{rank}\partial_{\tilde{y}\eta}^2 \widetilde{\Psi}_\theta = 2$, $\partial_{\eta_2}^2 q_\theta(\eta) = \frac{2}{\eta_1} + O(\theta) \ge \frac{1}{4}$, and for any $\eta^{(m)} = (\eta_1^{(m)}, \eta_2^{(m)}) \in \supp g_m$ with slopes $s_m := \eta_2^{(m)}/\eta_1^{(m)}$ ($|s_2 - s_1| \gtrsim 1$) the transversality lower bound
\[
\Big|\Big\langle \frac{\eta^{(m)}}{|\eta^{(m)}|},\, \nabla_\eta q_\theta(\eta^{(2)}) - \nabla_\eta q_\theta(\eta^{(1)}) \Big\rangle\Big| = \frac{(s_2 - s_1)^2}{\sqrt{1+s_m^2}} + O(\theta) \ge c_1 > 0.
\]

To invoke the local bilinear theorem on $\tau \in [\tau_{\min}, \tau_{\max}] := [\frac{1}{2}c_\Sigma, c_\Sigma]$, fix a sufficiently small localization radius $\epsilon_0 = \epsilon_0(\Sigma) > 0$, partition $[\tau_{\min}, \tau_{\max}]$ into $O_{\Sigma,\epsilon_0}(1)$ intervals of length at most $\epsilon_0$, and tile $\R^2_{\tilde{y}} = \bigsqcup_{k \in \Z^2} \epsilon_0(k + [0,1)^2)$ via the inverse Fourier transform
\[
\tilde{f}_m(\tilde{w}) := \Big(\frac{\tilde{\lambda}}{2\pi}\Big)^{\!2} \int e^{i\tilde{\lambda}\langle \tilde{w},\eta\rangle} g_m(\eta)\,d\eta,
\]
retaining the cutoffs $\tilde{a}_m(\eta)$ inside $\mathcal{W}_m^{\tilde{\lambda}}$.

Choosing $C_2 = C_2(\Sigma) > 0$ larger than $\sup|\nabla_\eta \widetilde{\Psi}_\theta|$ on the support of $\tilde{a}_m$, ten-fold $\eta$-integration by parts controls the non-stationary tails outside $\{|\tilde{w} - \epsilon_0 k| \le 4 C_2\}$. Applying Candy~\cite[Assumption~1.1, Lemma~2.1, and Theorem~1.2]{Candy2019} (see also Jungjin Lee~\cite[Theorem~1.1]{LeeJ2011}, extending Sanghyuk Lee~\cite[Theorem~1.2]{LeeS2006} without $\tilde{\lambda}^\varepsilon$-loss at $r \ge \frac{5}{3}$) together with $\ell^1 \hookrightarrow \ell^r$ then establishes~(eq:bilinear-scale).

We now deduce parts~\textup{(a)}, \textup{(b)}, and~\textup{(c)}. Fix $w \in [0, N^{-1}]$ and put $E_j := F_j^{(w)}$, so $\#(E_j \cap I) \le 9|I|^{\alpha_0}\Lambda_{N^{-1}}^{(E)}(\alpha_0)$ for every interval $I$ of length $|I| \ge N^{-1}$. Under the common $L^{q/2}_x$-isometric shift $\tilde{x} \mapsto \tilde{x} - t(F_{\omega_0}(0), F_{\omega_0}'(0))$, the residual phase $\widetilde{\phi}(t,\xi) := t h_+(\xi) - t\langle(F_{\omega_0}(0), F_{\omega_0}'(0)), R_{\omega_0}^T\xi\rangle$ on both $c_{\mathrm{sub}}\theta$-subarcs satisfies $\partial_t \widetilde{\phi} = O(N\theta^2)$ independently of $\tilde{x}$, entering as a smooth $(\tau,\eta)$-amplitude inside $\mathcal{W}_m^{\tilde{\lambda}}$ for the discrete-$E_j$ Sobolev step on intervals of length $\min(\frac{1}{4}, N^{-1}\theta^{-2})$.

Interpolating~(eq:bilinear-scale) with $(\infty,\infty)$ along $\frac{2}{p} = \frac{q_\circ}{q}$ yields
\[
\|(U_1 f_1)(U_2 f_2)\|_{L^{q/2}(\R^2 \times E_j)} \;\lesssim\; \Lambda_{N^{-1}}^{(E)}(\alpha_0)^{2/q} N^{2(\frac{1}{2} + \frac{1}{p} - \frac{2+\alpha_0}{q})} \theta^{2(1 - \frac{1}{p} - \frac{1+2\alpha_0}{q})} \|f_1\|_{L^p}\|f_2\|_{L^p}.
\]
Restrict $T f := U_\pm^j f$ to a $c_0$-arc of $\Sph^1$ and expand $(Tf)^2 = \sum_{\ell=1}^{\ell_\circ+1} B^\ell(f,f)$ via a Whitney dyadic angular decomposition into bilinear terms $B^\ell$ at separation $\theta \sim 2^{-\ell}$ (with $2^{-\ell_\circ} \sim N^{-1/2}$ and diagonal term $B^{\ell_\circ+1}$, where $\frac{1}{p_*} + \frac{1}{q_*} > \frac{1}{2}$ by~(eq:q-circ-choice)).

Balancing this sum in $\|\cdot\|_{L^{q_*,\infty}}^*$ yields a restricted weak-type bound at $(1/p_*, 1/q_*)$, which upgrades to strong type at $(1/p, 1/q)$ by real interpolation with the $(1,0)$ estimate of norm $N^{3/2}$. Finally, applying the Fourier-series amplitude decomposition of Proposition~(prop:ttstar) (which contributes the stationary-phase decay $N^{-1/2}$) and substituting the resulting bound into~(eq:q-ftc) at $h = N^{-1}$ yield~(eq:2d-bilinear-single).

For~\textup{(b)}, apply Lemma~(lem:interp)\textup{(b)} between Lemma~(lem:basic-osc)\textup{(b)} at $(1,0)$ and~(eq:2d-bilinear-single) at $q_1 \in (\frac{8}{3} + 2\alpha_0, q_0)$.

For~\textup{(c)}, interpolate~(eq:bilinear-scale) at $q_\circ = \frac{7}{2}$ with $(\infty,\infty)$ using weights $(\frac{7}{10}, \frac{3}{10})$ (giving $p = \frac{20}{7}$ and positive angular exponent $\theta^{+1/10}$), sum the Whitney decomposition, and apply the Fourier-series amplitude decomposition of Proposition~(prop:ttstar).

Next tile $\R^2 = \bigsqcup_{m \in \Z^2}(m + [0,1)^2)$ with $B_m := B(m, 4 r_{\max} + 10)$: H\"older's inequality ($\frac{20}{7} < 5$) bounds $\one_{B_m} f$, while rapid kernel decay $2^{-10 j}(1 + |y-m|)^{-12}$ bounds $\one_{B_m^c} f$, yielding the first estimate of~(eq:2d-L5). Substituting it into~(eq:q-ftc) at $q = 5$, $h = 1$, and $E = [1,2]$---using $\|A_1^{\Sigma,j}\|_{L^5 \to L^5} \lesssim 2^{-j/5}$ by Riesz--Thorin between $L^2 \to L^2$ ($2^{-j/2}$) and $L^\infty \to L^\infty$ ($O(1)$)---proves the second estimate of~(eq:2d-L5).

**Proposition (Sufficiency for $d \ge 3$ and $d = 2, u \ge \frac{1}{2}$, and proof of Theorem~(thm:endpoints)).** 
Under the hypotheses of Theorem~(thm:main-local), we have $S(E) \cap \{u \ge \frac{1}{2}\} \subset \overline{\mathcal{T}_E^\Sigma}$ and $[Q_1, Q_{2,\beta}) \subset \mathcal{T}_E^\Sigma$ for all $d \ge 2$, $S(E) \subset \overline{\mathcal{T}_E^\Sigma}$ for all $d \ge 3$, and Theorem~(thm:endpoints) holds in full.

**Proof.** 
We first establish the closure inclusions. When $d = 2$ and $\beta = 1$, interpolating $\|M_{[1,2]}^{\Sigma,j}\|_{L^2 \to L^2} \lesssim 1$ (from Lemma~(lem:basic-osc)\textup{(b)(ii)}) with estimate~(eq:2d-L5) of Proposition~(prop:bilinear-2d)\textup{(c)} and $(0,0)$ yields $[Q_1, Q_{2,1}) \subset \mathcal{T}_E^\Sigma$ and $(\frac{1}{2},\frac{1}{2}) \in \overline{\mathcal{T}_E^\Sigma}$.

When $\beta < d - 1$ and $u \ge \frac{1}{2}$, Lemma~(lem:invariance)\textup{(b)} and Lemma~(lem:interp)\textup{(a)} close $[Q_1, Q_{2,\beta})$ and $S(E) \cap \{u \ge \frac{1}{2}\}$ via $\conv\{(\frac{1}{2},\frac{1}{2}), Q_{2,\beta}, Q_{3,\beta}\}$. For $d \ge 3$ and $0 < u < \frac{1}{2}$, every $(u,v) \in S(E)$ satisfies $(\frac{1}{2}, \frac{v}{2u}) \in \{\frac{1}{2}\} \times [\frac{1}{2d}, \frac{1}{2}] \subset S(E)$, so interpolating $(\frac{1}{2}, \frac{v}{2u})$ with $(0,0)$ closes all of $S(E)$.

We now prove Theorem~(thm:endpoints). Part~\textup{(a)} is Proposition~(prop:necessity), and the upper bound on $\partial_{\mathrm{II}} S(E)$ is Proposition~(prop:bilinear-2d)\textup{(b)}.

On $\partial_{\mathrm{I}} S(E)$, put $\tau := 2(1 - u_0)$ and $q_1 := \frac{2(1 - u_0)}{v_0} \ge 2$ (so $\frac{\tau}{q_1} = v_0$). Applying Lemma~(lem:interp)\textup{(b)} between Lemma~(lem:basic-osc)\textup{(b)} at $(1,0)$ and estimate~(eq:ttstar-weak) of Proposition~(prop:ttstar) (or Lemma~(lem:basic-osc)\textup{(b)(ii)} when $q_1 = 2$), together with the $j = 0$ bound, gives $\|\mathcal{M}_E^\Sigma\|_{L^{p_0,1} \to L^{q_0,\infty}} \lesssim_{d,\Sigma,u_0,v_0} \mathcal{L}_E(\alpha_0,\nu_0)^{v_0}$, establishing~(eq:rwt-equiv) via~(eq:quant-nec).

On $(Q_1, Q_{4,\gamma_{\mathrm{A}}})$, choosing $\gamma' \in (\gamma_{\mathrm{A}}, \min(1,\alpha(u_0,v_0)))$ (or $\gamma' = 1$ if $\gamma_{\mathrm{A}} = 1$) places $Q_{4,\gamma'} \in \partial_{\mathrm{I}} S(E) \cup \partial_{\mathrm{II}} S(E)$ with $\mathcal{A}^{\gamma'}(E) < \infty$, so off-diagonal Marcinkiewicz interpolation~\cite[Ch.~V, Theorem~3.15]{SteinWeiss1971}, \cite[Theorem~1.4.19]{Grafakos2014} with $(0,0)$ yields unconditional strong type.

In particular, when $d \ge 3$ we have $u(Q_{4,1}) = \frac{d(d-1)}{d^2+1} > \frac{1}{2}$, so $(Q_1, (\frac{1}{2}, \frac{1}{2d})] \subset (Q_1, Q_{4,1}) \subset (Q_1, Q_{4,\gamma_{\mathrm{A}}})$. Interpolating $(0,0)$ with $Q_{4,1} \in \partial_{\mathrm{I}} S(E)$ (where $1 \le \mathcal{A}^1(E) \le 2$) gives strong type with norm $\sim_{d,\Sigma,u_0,v_0} 1 \sim \mathcal{A}^{\alpha(u_0,v_0)}(E)^{v_0}$ throughout $(Q_1, (\frac{1}{2}, \frac{1}{2d})]$.

Next consider the corners $Q_{3,\beta}$ and $Q_{2,\beta}$ for $\beta < d - 1$. At $Q_{3,0} = (\frac{d}{d+1}, \frac{1}{d+1})$, Lemma~(lem:interp)\textup{(b)} with $\tau = \frac{2}{d+1}$ between $(1,0)$ (norm $2^j$) and $(\frac{1}{2},\frac{1}{2})$ (norm $(\# E)^{1/2} 2^{-j\frac{d-1}{2}}$ by $\ell^2$-summation over $t \in E$) gives restricted weak-type norm $\lesssim (\# E)^{\frac{1}{d+1}} = \mathcal{M}^0(E)^{v_0}$. For $\beta \in (0, d - 1)$ at $Q_{3,\beta} = (\frac{d-\beta}{d-\beta+1}, \frac{1}{d-\beta+1})$, Lemma~(lem:interp)\textup{(b)} with $\tau = \frac{2}{d+1-\beta}$ between $(1,0)$ and $(\frac{1}{2},\frac{1}{2})$ (norm $\mathcal{M}^\beta(E)^{1/2} 2^{-j\frac{d-1-\beta}{2}}$ via Lemma~(lem:basic-osc)\textup{(b)(ii)}) yields restricted weak-type norm $\lesssim \mathcal{M}^\beta(E)^{v_0}$.

At $Q_{2,0} = (1,1)$, Tonelli's theorem gives $L^1 \to L^1$ norm at most $\# E = \mathcal{M}^0(E)$. For $\beta \in (0, d - 1)$ at $Q_{2,\beta} = (u_2, u_2)$, applying Lemma~(lem:interp)\textup{(b)} with $\tau = \frac{2\beta}{d-1+\beta}$ between $(1,1)$ and $(\frac{1}{2},\frac{1}{2})$ yields restricted weak-type norm $\lesssim \mathcal{M}^\beta(E)^{u_2}$.

We now upgrade the open edge $(Q_{2,\beta}, Q_{3,\beta})$ and open affine boundary segments. When $\beta < 1$, we have $u(Q_{2,\beta}) \ne u(Q_{3,\beta})$, so off-diagonal Marcinkiewicz interpolation~\cite[Ch.~V, Theorem~3.15]{SteinWeiss1971} upgrades $(Q_{2,\beta}, Q_{3,\beta})$ to strong type $L^{p_0} \to L^{q_0}$ with norm $\lesssim \mathcal{M}^\beta(E)^{v_0}$.

Independently of $\beta \in [0,1]$, let $[P_1, P_2] \subset \partial S(E)$ be any nondegenerate affine segment with endpoints $P_i = (1/p_i, 1/q_i)$ in $\partial_{\mathrm{I}} S(E)$ ($d \ge 3$) or $\partial_{\mathrm{I}} S(E) \cup \partial_{\mathrm{II}} S(E)$ ($d = 2$) having finite Legendre--Assouad characteristics. Along any affine segment of $\{\Psi_E = 0\}$, $\nu_E^\sharp(\alpha) = c + s\alpha$ with $s \in [0,1]$ and $c \le 1$ by Lemma~(lem:invariance)\textup{(b)}, giving strictly positive finite slope
\[
\frac{dv}{du} = \frac{\frac{d+1}{2} - s\frac{d-1}{2}}{\frac{d+1}{2} + s\frac{d-1}{2} - c} \in (0,\infty).
\]
Thus $p_1 \ne p_2$ and $q_1 \ne q_2$, so off-diagonal Marcinkiewicz interpolation~\cite[Ch.~V, Theorem~3.15]{SteinWeiss1971} upgrades $(P_1, P_2)$ to strong type $L^{p_0} \to L^{q_0}$ with norm controlled by the geometric mean of the endpoint Legendre--Assouad characteristics.

When $\beta = 1$ and $d \ge 3$ (so $p_0 = \frac{d}{d-1}$ and $1 \le \mathcal{M}^1(E) \le 2$), off-diagonal Marcinkiewicz fails here because $u(Q_{2,1}) = u(Q_{3,1}) = (d-1)/d$. Instead, set $A_2 := \|\mathcal{M}_E^\Sigma f\|_{L^{p_0,\infty}}$ and $A_3 := \|\mathcal{M}_E^\Sigma f\|_{L^{d,\infty}}$, so that $A_2, A_3 \lesssim_{d,\Sigma} \|f\|_{L^{p_0,1}}$ from the $Q_{2,1}$ and $Q_{3,1}$ restricted weak-type bounds. Splitting the integral $\frac{1}{q_0}\int_0^\infty t^{1/q_0 - 1} (\mathcal{M}_E^\Sigma f)^*(t)\,dt$ at $t_* := (A_2/A_3)^{d/(d-2)}$ yields $\|\mathcal{M}_E^\Sigma f\|_{L^{q_0,1}} \lesssim_{d,\Sigma,q_0} \|f\|_{L^{p_0,1}}$, which combines with Proposition~(prop:necessity) to prove the exact Lorentz equivalence on $(Q_{2,1}, Q_{3,1})$.

Finally, on the curved planar edge $(Q_{2,1}, Q_{4,1})$, we combine the $L^2$-bound $\|M_{[1,2]}^{\Sigma,j}\|_{L^2 \to L^2} \lesssim 1$ at $P = (\frac{1}{2},\frac{1}{2})$ with estimate~(eq:2d-bilinear-single) of Proposition~(prop:bilinear-2d)\textup{(a)} for $E = [1,2]$ and $\alpha_0 = 1$ at the anchors $A_{\mathrm{L}} = (\frac{23}{59}, \frac{12}{59})$ and $B_{\mathrm{L}} = (\frac{1}{2}, \frac{1}{6})$. These bracket $Q_{4,1} = (\frac{2}{5}, \frac{1}{5})$ along $u = 1 - 3v$, at $q = \frac{59}{12} \in (\frac{14}{3}, 5)$ with decay $2^{-j/59}$ and at $q = 6 > 5$ with growth $2^{+j/6}$.

Applying Lemma~(lem:interp)\textup{(b)} along $A_s = (1-s)P + s A_{\mathrm{L}}$ and $B_s = (1-s)P + s B_{\mathrm{L}}$ at $(1-s)P + s Q_{4,1} = \frac{59}{65} A_s + \frac{6}{65} B_s$ for $s \in (0,1]$, followed by off-diagonal Marcinkiewicz interpolation~\cite[Ch.~V, Theorem~3.15]{SteinWeiss1971}, establishes strong type on $(Q_{2,1}, Q_{4,1})$.

## Non-Inductive Two-Dimensional Sufficiency for \texorpdfstring{$u < 1/2$
{u < 1/2}}

Throughout this section, fix $d = 2$ and an admissible curved hypersurface $\Sigma \subset \R^2$ with $0 \in \Omega_\Sigma$. To overcome the planar bilinear barrier $\nu_0 - \alpha_0 \ge \frac{1}{3}$ without induction on scales, we pass from oscillatory Littlewood--Paley pieces to a positive $\delta$-tubular maximal operator, whose positivity enables geometric curve-neighborhood multiplicity bounds while still admitting domination by frequency-localized pieces of $|f| * K_\delta$. For $\delta \in (0, \frac{1}{2}]$, write $(x + t\Sigma)^\delta := \{y \in \R^2 : \dist(y, x + t\Sigma) < \delta\}$ and define
\[
M_E^{\Sigma,(\delta)} f(x) := \sup_{t \in E} \frac{1}{\delta} \int_{(x + t\Sigma)^\delta} |f(y)|\,dy,
\]
which obeys $\|M_E^{\Sigma,(\delta)} f\|_{L^\infty} \le B_\Sigma \|f\|_{L^\infty}$ for a constant $B_\Sigma = B_\Sigma(\Sigma) > 0$. Fix $\alpha_0 \in (0,1]$ and $\nu_0 \in [\alpha_0, 1]$ with $\alpha_0 + \nu_0 > 1$. Along the ray $L_{\alpha_0} = \{(u,v) : u + (1 + 2\alpha_0)v = 1\}$, set
\begin{equation}
\begin{aligned}
v_0 &:= \frac{1}{3 + 3\alpha_0 - \nu_0}, &
u_0 &:= \frac{2 + \alpha_0 - \nu_0}{3 + 3\alpha_0 - \nu_0} < \frac{1}{2}, \\
(p_0, q_0) &:= \Big(\frac{1}{u_0}, \frac{1}{v_0}\Big), &
p_0' &:= \frac{p_0}{p_0 - 1} = \frac{3 + 3\alpha_0 - \nu_0}{2\alpha_0 + 1} \in (1,2).
\end{aligned}
\end{equation}
To cancel the cluster radius $r$ against the $r^{-1/2}$ factor in Proposition~(prop:zahl-local), we pass to the unique exponent $q_1$ on the $L^2$ line where single-scale $TT^*$ at covering exponent $\nu_0$ has zero $2^k$-growth, and localize $\Lambda_{2^{-k}}^{(E)}(\alpha_1)$ to scale $r$ so that it extracts the exact positive power $r^{\alpha_0 + \nu_0 - 1}$:
\begin{equation}
q_1 := 2(3 - 2\nu_0) \in [2,4), \qquad
v_1 := \frac{1}{q_1} \in \Big(\frac{1}{4}, \frac{1}{2}\Big], \qquad
\alpha_1 := 1 - \nu_0 \in [0, \alpha_0),
\end{equation}
noting that $2 v_0 - u_0 = v_0(\nu_0 - \alpha_0) \ge 0$.

**Theorem (Non-inductive restricted weak-type $\delta$-tubular bound).** 
Under~(eq:2d-params)--(eq:2d-aux-params), for every $\varepsilon > 0$ there exist $\eta_\varepsilon = \eta_\varepsilon(\Sigma,\varepsilon) > 0$ and $C_\varepsilon = C(\alpha_0,\nu_0,\varepsilon,\Sigma) < \infty$ such that for every $\delta \in (0,\frac{1}{2}]$, every $A_0 \ge 1$, every nonempty $E \subset [1,2]$ obeying
\[
\Lambda_{2^{-k}}^{(E)}(\alpha_0) \le A_0\, 2^{k(\nu_0 + \eta_\varepsilon)} \qquad \text{for all } k \ge 0,
\]
every finite-measure measurable set $F \subset \R^2$, and every $\lambda > 0$,
\begin{equation}
\lambda \cdot \big|\{x \in \R^2 : M_E^{\Sigma,(\delta)} \one_F(x) > \lambda\}\big|^{1/q_0}
\;\le\; C_\varepsilon\, A_0^{v_0}\, \delta^{-\varepsilon}\, |F|^{1/p_0}.
\end{equation}

**Lemma (Compact-Fourier positive majorant and local-$r$ $L^2 \to L^{q_1}$ estimate).** 
Under~(eq:2d-aux-params) and the covering hypothesis of Theorem~(thm:tubular) with $\eta_\varepsilon = \eta'/2$ \textup{(}$\eta' \in (0,1)$\textup{)}, for every $r \in (0, 4]$, $\delta \in (0, \min(r, \frac{1}{2})]$, length-$r$ interval $I_r \subset \R$, radius-$r$ ball $B_r \subset \R^2$, and $f \in L^2(\R^2)$,
\begin{equation}
\big\|M_{E \cap I_r}^{\Sigma,(\delta)} f\big\|_{L^{q_1}(B_r)}
\;\le\; C_{\mathrm{A}}(\alpha_0,\nu_0,\eta',\Sigma)\, A_0^{v_1}\, \delta^{-\eta'}\, r^{(\alpha_0 + \nu_0 - 1)v_1}\, \|f\|_{L^2(\R^2)}.
\end{equation}

**Proof.** 
Set $E_r := E \cap I_r$ and $r_0 := \min(r, 1)$. Fix a radial nonnegative function $\psi \in C_c^\infty(B(0,1))$ with $\int \psi = 1$, put $\Phi_0 := \psi * \psi \in C_c^\infty(B(0,2))$, and set
\[
K_\delta(w) := (2\delta)^{-2} \check{\Phi}_0\Big(\frac{w}{2\delta}\Big) \ge 0.
\]
Because $K_\delta(w) \ge (64\pi^2\delta^2)^{-1}$ on $|w| \le 2\delta$, we have $\int_\Sigma K_\delta(x + t\omega - y)\,d\sigma_\Sigma(\omega) \ge c_2(\Sigma)\delta^{-1}$ whenever $y \in (x + t\Sigma)^\delta$. Since $\widehat{K_\delta}(\xi) = \Phi_0(2\delta\xi)$ vanishes for $|\xi| \ge \delta^{-1}$, the smoothed nonnegative function $g := |f| * K_\delta$ satisfies $\|g\|_{L^2} \le \|\psi\|_{L^2}^2 \|f\|_{L^2}$ and
\begin{equation}
M_{E_r}^{\Sigma,(\delta)} f(x) \;\le\; c_2(\Sigma)^{-1} \sum_{\substack{k \ge 0 \\ 2^k < 2\delta^{-1}}} M_{E_r}^{\Sigma,k} g(x).
\end{equation}

We now bound each frequency block of~(eq:majorant-dom) in $L^{q_1}(B_r)$. For $k = 0$, Lemma~(lem:basic-osc)\textup{(b)(i)} and H\"older's inequality on $B_r$ yield a bound $\lesssim r^{2 v_1}\|g\|_{L^2} \lesssim r^{(\alpha_0 + \nu_0 - 1)v_1}\|g\|_{L^2}$, since $r \le 4$ and $2 > \alpha_0 + \nu_0 - 1$.

For intermediate frequencies $1 \le 2^k \le r_0^{-1}$, Bernstein's inequality in $\R^2$ together with the fixed-time $L^2$ decay $2^{-k/2}$ from~(eq:stat-phase) gives $\|A_t^{\Sigma,k}\|_{L^2 \to L^4} \lesssim_\Sigma 1$ uniformly in $t \in [1,2]$. Applying~(eq:q-ftc) at $(q,h) = (4, r_0)$ and H\"older's inequality on $B_r$ gives a per-block contribution $\lesssim_\Sigma r^{2(v_1 - 1/4)}(1 + 2^{k/4} r_0^{1/4})\|g\|_{L^2} \lesssim_\Sigma r^{2 v_1 - 1/2}\|g\|_{L^2}$. Summing the at most $\log_2(2/r_0) \le \log_2(2/\delta)$ blocks and using the exact identity $2 v_1 - \frac{1}{2} = (\alpha_0 + \nu_0 - 1)v_1 + (\nu_0 - \alpha_0)v_1$ together with $r \le 4$ and $\nu_0 \ge \alpha_0$ yields $\lesssim_{\Sigma,\eta'} \delta^{-\eta'} r^{(\alpha_0 + \nu_0 - 1)v_1}\|g\|_{L^2}$.

Finally, for high frequencies $r_0^{-1} < 2^k < 2\delta^{-1}$, we localize the covering functional to $E_r$: for any subinterval $J \subset [1,2]$ of length $2^{-k} \le |J| \le 1$, comparing $|J| \le r_0$ against $|J| > r_0$ (using $\alpha_0 - \alpha_1 = \alpha_0 + \nu_0 - 1 > 0$, $\alpha_1 \ge 0$, and $2^{-k} \le r_0$) gives
\[
\Lambda_{2^{-k}}^{(E_r)}(\alpha_1) \;\le\; r_0^{\alpha_0 + \nu_0 - 1} \Lambda_{2^{-k}}^{(E)}(\alpha_0) \;\le\; A_0\, r_0^{\alpha_0 + \nu_0 - 1} 2^{k(\nu_0 + \eta_\varepsilon)}.
\]
Applying estimate~(eq:ttstar-strong) of Proposition~(prop:ttstar) at $q_0 = q_1$ has exact $2^k$-exponent $\frac{3}{2}(\frac{1}{2} - \frac{1}{q_1}) - \frac{1}{2} + \frac{\nu_0}{q_1} = \frac{1 - 2\nu_0 + 2\nu_0 - 1}{2(3 - 2\nu_0)} = 0$. Summing the at most $\log_2(2/\delta)$ dyadic scales and recalling $A_0 \ge 1$ completes~(eq:local-L2-q1).

Arbitrary curve families can cluster inside a small $C^2$-ball of radius $r \ll 1$, violating global two-ends non-concentration until rescaled to unit diameter. We therefore localize Zahl's multiplicity bound~\cite[Proposition~4.4]{Zahl2026} to an arbitrary $C^2$-ball of radius $r$ via a two-ends reduction and vertical affine rescaling. To state this precisely, equip $C^k([0,1])$ with the norm $\|g\|_{C^k} := \sum_{i=0}^k \|g^{(i)}\|_{L^\infty}$, write $g^{\rho,\mathrm{v}}(I) := \{(y_1, y_2) \in I \times \R : |y_2 - g(y_1)| \le \rho\}$ and $g^{\rho,\mathrm{v}} := g^{\rho,\mathrm{v}}([0,1])$ for vertical $\rho$-neighborhoods, and recall from Zahl~\cite[Definition~2.1]{Zahl2026} that a $(\rho; 2; T)$ tangency rectangle ($T \ge 1$, $T\rho \le 1$) is a set $h^{\rho,\mathrm{v}}(I)$ with $\|h\|_{C^2} \le 1$ and $|I| = (T\rho)^{1/2}$.

**Proposition (Localized $r$-ball multiplicity bound via Zahl~\cite{Zahl2026}).** 
Let $\mathcal{F} \subset C^\infty([0,1])$ have $C^2$-doubling constant at most $D$ and satisfy, for constants $M_m < \infty$ \textup{(}$m \ge 0$, with $M_3 \le \frac{1}{2}$ so $\mathcal{F}$ has $C^2$-diameter at most $1$\textup{)}, $C_1 \ge 1$, and $c \in (0,1]$,
\[
\sup_{f \in \mathcal{F}} \|f\|_{C^m} \le M_m, \qquad
\|f - g\|_{C^3} \le C_1 \|f - g\|_{C^2}, \qquad
\inf_{[0,1]} \sum_{i=0}^2 |f^{(i)} - g^{(i)}| \ge c\|f - g\|_{C^2}
\]
for all $f, g \in \mathcal{F}$. Then for every $\varepsilon_1 \in (0, \frac{1}{20})$, there exist $\delta_0(\mathcal{F},\varepsilon_1) \in (0, \frac{1}{8}]$ and $C_2(\mathcal{F},\varepsilon_1) > 0$ such that for all $\delta \in (0,\delta_0]$, finite $\delta$-separated $\mathcal{C} \subset \mathcal{F}$, and $\mu \ge 1$, the multiplicity level set $E_0 := \{\mu \le \sum_{f \in \mathcal{C}} \one_{f^{\delta,\mathrm{v}}} < 2\mu\}$ admits a dyadic scale $r \in [\delta, 2]$, an $O_D(1)$-overlapping cover $\mathcal{B}_r$ of $\mathcal{C}$ by $C^2$ $r$-balls, and measurable subsets $E_B \subset E_0$ \textup{(}$B \in \mathcal{B}_r$, $F_B := \mathcal{C} \cap 3B$, $M_B := \# F_B$\textup{)} obeying
\[
|E_0| \lesssim |\log\delta| \sum_{B \in \mathcal{B}_r} |E_B|, \qquad
\sum_{B \in \mathcal{B}_r} M_B \lesssim_D \#\mathcal{C}, \qquad
\sum_{f \in F_B} \one_{f^{\delta,\mathrm{v}}} \ge \frac{1}{4}\delta^{\varepsilon_1}\mu \quad \text{on } E_B
\]
\textup{(}hence also $\sum_{f \in F_B} \one_{f^{3\delta,\mathrm{v}}} \ge \frac{1}{4}\delta^{\varepsilon_1}\mu$ on $E_B$\textup{)}, together with the localized multiplicity bound
\begin{equation}
|E_B| \;\le\; C_2\, \delta^{-8\varepsilon_1}\, \delta^{3/2}\, r^{-1/2}\, M_B^{3/2}\, \mu^{-3/2}.
\end{equation}

**Proof.** 
Let $\eta_{\mathrm{Z}} = \eta(2,4,1,\varepsilon_1) > 0$ be the parameter from Zahl~\cite[Proposition~4.4]{Zahl2026}. By Jackson's approximation theorem, each $f \in \mathcal{C}$ admits a polynomial $P_f$ of degree at most $K(\mathcal{F},\varepsilon_1)\delta^{-5\varepsilon_1\eta_{\mathrm{Z}}}$ obeying $\|f - P_f\|_{C^3} \le \frac{c}{16}\delta$.

To enforce two-ends non-concentration, for each $y \in E_0$ let $\mathcal{C}(y) := \{f \in \mathcal{C} : y \in f^{\delta,\mathrm{v}}\}$, and pick $r(y) \in [\delta, 1]$ and $g_y \in \mathcal{C}(y)$ maximizing $s^{-\varepsilon_1}\#(\mathcal{C}(y) \cap B_{C^2}(g,s))$ up to a factor of $4$.

Pigeonholing the dyadic scale $r \in [\delta, 2]$ containing $r(y)$ and covering $\mathcal{C}$ by an $O_D(1)$-overlapping family $\mathcal{B}_r$ of $C^2$ $r$-balls produces subsets $E_B \subset E_0$ ($B \in \mathcal{B}_r$) obeying $|E_0| \lesssim |\log\delta|\sum_{B \in \mathcal{B}_r} |E_B|$, $\sum_{B \in \mathcal{B}_r} M_B \lesssim_D \#\mathcal{C}$, and
\[
\sum_{f \in F_B} \one_{f^{3\delta,\mathrm{v}}} \ge \sum_{f \in F_B} \one_{P_f^{2\delta,\mathrm{v}}} \ge \sum_{f \in F_B} \one_{f^{\delta,\mathrm{v}}} \ge \frac{1}{4}\delta^{\varepsilon_1}\mu \qquad \text{on } E_B.
\]
Moreover, setting $F_B(y) := F_B \cap \mathcal{C}(y)$, every $y \in E_B$ obeys the two-ends bound $\#(F_B(y) \cap B_{C^2}(g, \lambda r)) \le 4(2\lambda)^{\varepsilon_1}\# F_B(y)$ for all $\lambda \in [\delta/r, 1]$.

If $r \le \delta^{1 - 10\varepsilon_1}$, the trivial volume bound $|E_B| \lesssim \delta^{-\varepsilon_1}\delta M_B / \mu$ immediately implies~(eq:zahl-local), since $M_B \ge \frac{1}{4}\delta^{\varepsilon_1}\mu$ and $(\delta/r)^{1/2} \ge \delta^{5\varepsilon_1}$.

Otherwise $r > \delta^{1 - 10\varepsilon_1}$, so $\tilde{\delta} := \frac{\delta}{16 r} \le \delta^{10\varepsilon_1}$. Fix a center $f_B \in F_B$ and define the vertical affine rescaling
\[
\phi_B(y_1, y_2) := \Big(y_1,\, \frac{y_2 - P_{f_B}(y_1)}{32 r} + \frac{1}{2}\Big), \qquad
\tilde{P}_f(y_1) := \frac{P_f(y_1) - P_{f_B}(y_1)}{32 r} + \frac{1}{2} \qquad (f \in F_B),
\]
together with the restricted shading $Y(\tilde{P}_f) := \phi_B(E_B \cap f^{\delta,\mathrm{v}}) \subset \tilde{P}_f^{\tilde{\delta},\mathrm{v}}$ for each $f \in F_B$, which is automatically a $\tilde{\delta}$-thick shading striped by the $(\tilde{\delta}, 1; 2)$-set $[0,1]$ for $\alpha = 1$. For every $z = \phi_B(y) \in \phi_B(E_B)$, the curves $\tilde{P}_f$ whose shading $Y(\tilde{P}_f)$ contains $z$ are precisely those with $f \in F_B(y)$, so both the multiplicity lower bound $\frac{1}{4}\delta^{\varepsilon_1}\mu$ and the two-ends bound apply directly to $\{Y(\tilde{P}_f)\}_{f \in F_B}$.

To verify the cardinality bound of Zahl~\cite[Proposition~4.4]{Zahl2026} at parameters $(k, N, \alpha, \varepsilon) = (2, 4, 1, \varepsilon_1)$ and scale $\tilde{\delta}$, observe that the cinematic separation hypothesis $\inf_{[0,1]} \sum_{i=0}^2 |f^{(i)} - g^{(i)}| \ge c\|f - g\|_{C^2}$ makes $f \mapsto (f(0), f'(0), f''(0))$ a bi-Lipschitz embedding of $(\mathcal{F}, \|\cdot\|_{C^2})$ into $\R^3$, giving $M_B \lesssim_c (r/\delta)^3 \sim \tilde{\delta}^{-3} \le \tilde{\delta}^{-4}$ for $\delta \le \delta_0(\mathcal{F},\varepsilon_1)$ (shrinking $\delta_0$ if needed).

For the tangency-rectangle hypothesis, whenever $|\tilde{P}_f - \tilde{P}_g| \le 2\rho$ on an interval $I$ of length $(T\rho)^{1/2}$, Taylor's theorem on a subinterval of length $L_0 = \min(|I|, \frac{c}{4 C_1}, 1)$ together with cinematic separation forces $\|\tilde{P}_f - \tilde{P}_g\|_{C^2} \lesssim_{\mathcal{F}} T^{-1}$. Applying Zahl~\cite[Proposition~4.4]{Zahl2026} to $\{(\tilde{P}_f, Y(\tilde{P}_f))\}_{f \in F_B}$ and pulling back by $\phi_B^{-1}$ yield~(eq:zahl-local).

**Proof (Proof of Theorems~(thm:tubular) and~(thm:main-local) and Corollary~(cor:laconj)).** 
Cover $\Sigma$ by finitely many rotated graph arcs $\Sigma_a : z_2 = \phi_a(z_1)$ with $|\phi_a'| \le \frac{1}{2}$ and $-\phi_a'' \ge \kappa_{\min} > 0$, together with middle subarcs $\Sigma_a^{\mathrm{mid}}$. For the unnormalized curve family $g_{x,t}(y_1) := x_2 + t\phi_a(\frac{y_1 - x_1}{t})$, a direct calculation gives the nonvanishing cinematic Wronskian
\[
\det\frac{\partial(g_{x,t}, g'_{x,t}, g''_{x,t})}{\partial(x_2, x_1, t)} = \frac{(\phi_a'')^2}{t^3} \ge \frac{1}{8}\kappa_{\min}^2 > 0.
\]
Choose $\rho_0(\Sigma) \in (0, 1]$ small enough that on every box $Q_0 \times I_b \subset \R^2 \times [1,2]$ of side length $\frac{1}{4}\rho_0(\Sigma)$, the curves $g_{x,t}$ ($x \in Q_0$, $t \in I_b$) remain graphs over a common fixed interval $I_{a,b}$ containing the $y_1$-projection of $x + t\Sigma_a^{\mathrm{mid}}$ in its interior with margin $\gtrsim_\Sigma 1$.

Applying a fixed invertible affine map $\Phi_{a,b}$ that rescales $I_{a,b}$ to $[0,1]$ and normalizes the vertical coordinate by a factor $\sigma_{a,b} \sim_\Sigma 1$ so that $M_3 \le \frac{1}{2}$, the normalized curves $f_{x,t}$ form a family $\mathcal{F}_{a,b} \subset C^\infty([0,1])$ satisfying the hypotheses of Proposition~(prop:zahl-local) with $\|f_{x,t} - f_{x',t'}\|_{C^2} \sim_\Sigma |(x,t) - (x',t')|$. Tiling $\R^2 \times [1,2]$ into such boxes reduces~(eq:tubular-rwt) to bounding $\Omega := \{x \in Q_0 : M_{E \cap I_b}^{\Sigma_a^{\mathrm{mid}},(\delta)}\one_F(x) > \lambda\}$ for $\lambda \in (0, B_\Sigma]$.

Put $\varepsilon_1 := \frac{\varepsilon}{30}$ and $\eta_\varepsilon := \frac{\varepsilon_1}{2}$. Because $|\phi_a'| \le \frac{1}{2}$ gives vertical thickness $\sqrt{1 + (\phi_a')^2}\delta \le \frac{\sqrt{5}}{2}\delta$ and $\Phi_{a,b}$ rescales vertically by $\sigma_{a,b}$, fix $C_0(\Sigma) \ge 1$ and $C''(\Sigma) > 3\sigma_{a,b}^{-1} C_0(\Sigma) + \sqrt{2}$, and set $\delta_1 := C_0(\Sigma)\delta$. Shrinking the constant $\delta_0(\mathcal{F}_{a,b},\varepsilon_1)$ from Proposition~(prop:zahl-local) if needed so that $C''(\Sigma)\delta \le \frac{1}{2}$ and $(x + t\Sigma_a^{\mathrm{mid}})^\delta$ projects into $I_{a,b}$ whenever $\delta_1 < \delta_0(\mathcal{F}_{a,b},\varepsilon_1)$, we obtain the inclusions
\[
\Phi_{a,b}\big((x + t\Sigma_a^{\mathrm{mid}})^\delta\big) \subset f_{x,t}^{\delta_1,\mathrm{v}}, \qquad
\Phi_{a,b}^{-1}\big(f_{x,t}^{3\delta_1,\mathrm{v}}\big) \subset (x' + t\Sigma)^{C''\delta}
\]
for all $(x,t) \in Q_0 \times I_b$ and all $|x' - x| \le \sqrt{2}\delta$.

If $\delta_1 \ge \delta_0(\mathcal{F}_{a,b},\varepsilon_1)$ or $|\Omega| \le 100\delta^2$, the trivial bound $|F| > \lambda\delta$ and $2 v_0 - u_0 \ge 0$ directly yield~(eq:tubular-rwt). Otherwise, a $9$-parity $\delta$-square selection produces pairwise disjoint $\delta$-squares $Q_i$ intersecting $\Omega$ with chosen points $(x_i, t_i) \in (\Omega \cap Q_i) \times (E \cap I_b)$ whose curves are $c_{\mathrm{sep}}(\Sigma)\delta$-separated in $C^2$ (by the lower bi-Lipschitz bound) and satisfy $|F \cap (x_i + t_i\Sigma_a^{\mathrm{mid}})^\delta| > \lambda\delta$. Passing via $C^2$-doubling of $\mathcal{F}_{a,b}$ to a maximal $\delta_1$-separated subfamily yields $\mathcal{C} = \{f_{x_i, t_i}\}_{i=1}^M \subset \mathcal{F}_{a,b}$ with $M\delta^2 \gtrsim_\Sigma |\Omega|$.

For each dyadic multiplicity $\mu \in [1, M]$, apply Proposition~(prop:zahl-local) at scale $\delta_1$ to $E_0 := \{\mu \le \sum_{f \in \mathcal{C}} \one_{f^{\delta_1,\mathrm{v}}} < 2\mu\}$ to obtain a dyadic scale $r \in [\delta_1, 2]$, balls $B \in \mathcal{B}_r$, and subsets $E_B \subset E_0$ satisfying~(eq:zahl-local) at scale $\delta_1 \sim_\Sigma \delta$.

On each ball $B \in \mathcal{B}_r$, set $r_{\mathrm{eff}} := \min(4, C_{\mathrm{geo}}(\Sigma) r) \sim_\Sigma r$ with $C_{\mathrm{geo}}(\Sigma)$ large enough that $C''(\Sigma)\delta \le r_{\mathrm{eff}}$ and---by the bi-Lipschitz equivalence and $\rho_0(\Sigma) \le 1$---a ball $B_{r_{\mathrm{eff}}}$ of radius $r_{\mathrm{eff}}$ covers the $\delta$-squares $Q_i$ of $F_B$ while a length-$r_{\mathrm{eff}}$ interval $I_{r_{\mathrm{eff}}}$ contains $\{t_i : f_{x_i, t_i} \in F_B\}$.

Set $\widetilde{E}_B := \Phi_{a,b}^{-1}(E_B)$ (so $|\widetilde{E}_B| \sim_\Sigma |E_B|$). Applying Lemma~(lem:majorant) at tubular scale $C''\delta \in (0, \min(r_{\mathrm{eff}}, \frac{1}{2})]$, radius $r_{\mathrm{eff}} \in (0, 4]$, and $\eta' = \varepsilon_1$ to $\one_{\widetilde{E}_B}$, and using $\sum_{f \in F_B} \one_{f^{3\delta_1,\mathrm{v}}} \ge \frac{1}{4}\delta_1^{\varepsilon_1}\mu$ on $E_B$ together with averaging over the disjoint $\delta$-squares $Q_i \subset B_{r_{\mathrm{eff}}}$ and H\"older's inequality, gives
\begin{equation}
|E_B| \;\lesssim_{\Sigma,\varepsilon_1}\; A_0^{2 v_1}\, \delta^{-4\varepsilon_1}\, \delta^{2 - 4/q_1}\, M_B^{2 - 2/q_1}\, r^{\frac{\alpha_0 + \nu_0 - 1}{3 - 2\nu_0}}\, \mu^{-2}.
\end{equation}
Taking the geometric mean $(eq:I-local)^{1-\phi} \cdot (eq:zahl-local)^\phi$ at the weight
\[
\phi := \frac{2(\alpha_0 + \nu_0 - 1)}{2\alpha_0 + 1} \in (0,1)
\]
cancels the cluster radius $r$ identically. Indeed, $(1-\phi)\frac{\alpha_0 + \nu_0 - 1}{3 - 2\nu_0} - \frac{\phi}{2} = 0$, the $\delta$-exponent equals $(1-\phi)(2 - \frac{4}{q_1}) + \frac{3}{2}\phi = \frac{1 + 3\alpha_0 - \nu_0}{2\alpha_0 + 1} = p_0'(1 - \frac{2}{q_0})$, the exponent of $M_B$ simplifies to $p_0'(1 - \frac{1}{q_0}) > 1$ (so $\sum_B M_B^{p_0'(1 - 1/q_0)} \le (\sum_B M_B)^{p_0'(1 - 1/q_0)} \lesssim M^{p_0'(1 - 1/q_0)}$ by superadditivity), and the exponent of $\mu$ equals $-p_0'$.

Summing over $B \in \mathcal{B}_r$ yields $|E_0| \lesssim K_*^{p_0'} \mu^{-p_0'}$ with
\[
K_* := C'\, A_0^{v_0}\, \delta^{-\varepsilon/2}\, \delta^{1 - 2/q_0}\, M^{1 - 1/q_0}
\]
for a constant $C' = C'(\alpha_0,\nu_0,\varepsilon,\Sigma) > 0$, and summing this bound over dyadic multiplicities $2^k \ge \mu$ gives the upper level-set bound $|\{\sum_{f \in \mathcal{C}} \one_{f^{\delta_1,\mathrm{v}}} \ge \mu\}| \lesssim K_*^{p_0'} \mu^{-p_0'}$ for all $\mu \ge 1$. Putting $\widetilde{F} := \Phi_{a,b}(F)$ (so $|\widetilde{F}| \sim_\Sigma |F|$ and $|\widetilde{F} \cap f_{x_i,t_i}^{\delta_1,\mathrm{v}}| \gtrsim_\Sigma |F \cap (x_i + t_i\Sigma_a^{\mathrm{mid}})^\delta| > \lambda\delta$) and integrating the multiplicity distribution against $\widetilde{F}$ give
\[
M\lambda\delta \;\lesssim_\Sigma\; \int_{\widetilde{F}} \sum_{f \in \mathcal{C}} \one_{f^{\delta_1,\mathrm{v}}}(\tilde{y})\,d\tilde{y} \;\lesssim\; \int_0^\infty \min\big(|\widetilde{F}|,\, K_*^{p_0'} \mu^{-p_0'}\big)\,d\mu \;\sim_\Sigma\; |F|^{1/p_0} K_*,
\]
and rearranging with $M\delta^2 \gtrsim_\Sigma |\Omega|$ establishes~(eq:tubular-rwt) and proves Theorem~(thm:tubular).

We now deduce Theorem~(thm:main-local) and Corollary~(cor:laconj). By Propositions~(prop:necessity) and~(prop:single-scale-closure), only the two-dimensional region $0 < u < \frac{1}{2}$ remains. Fix $\alpha_0 \in (0,1]$ with $\nu_0 = \nu_E^\sharp(\alpha_0) > 1 - \alpha_0$ and let $(u_0,v_0)$ be given by~(eq:2d-params). Applying Lemma~(lem:invariance)\textup{(b)} and Theorem~(thm:tubular) (with $A_0 = A_E(\alpha_0, \eta_\varepsilon) \ge 1$) gives
\[
\|M_E^{\Sigma,(\delta)}\|_{L^{p_0,1} \to L^{q_0,\infty}} \;\lesssim_\varepsilon\; \delta^{-\varepsilon} \qquad \text{for all } \varepsilon > 0.
\]

To pass from tubular bounds to Littlewood--Paley pieces, off-diagonal Marcinkiewicz interpolation~\cite[Ch.~V, Theorem~3.15]{SteinWeiss1971} with the trivial $L^\infty \to L^\infty$ bound upgrades this to $\|M_E^{\Sigma,(\delta)}\|_{L^{p_\tau} \to L^{q_\tau}} \lesssim_{\tau,\varepsilon} \delta^{-\varepsilon}$ at $(u_\tau, v_\tau) = (1-\tau)(u_0, v_0)$ for every $\tau \in (0,1)$. Because $|\check{\chi}_j(z)| \lesssim 2^{2j}(1 + 2^j|z|)^{-12}$ is dominated by a rapidly decaying radial sum of rescaled $2^{-j}$-annuli, we deduce $\|M_E^{\Sigma,j}\|_{L^{p_\tau} \to L^{q_\tau}} \lesssim_{\tau,\varepsilon} 2^{j\varepsilon}$.

Interpolating with estimate~(eq:2d-L5) of Proposition~(prop:bilinear-2d)\textup{(c)} at $(1/5, 1/5)$ sums the Littlewood--Paley series and places $(u_0,v_0) \in \overline{\mathcal{T}_E^\Sigma}$. By Riesz--Thorin convexity of $\mathcal{T}_E^\Sigma$ together with $(0,0)$ and Proposition~(prop:single-scale-closure), we obtain $\overline{\mathcal{T}_E^\Sigma} = S(E)$; since $\mathcal{T}_E^\Sigma \subset S(E)$ is convex and dense in the compact convex set $S(E)$, it contains $\Int(S(E))$, establishing~(eq:main-local). Specializing Theorem~(thm:main-local) to $\Sigma = \Sph^{d-1}$ with normalized surface measure $w_{\Sph^{d-1}} \equiv \mathcal{H}^{d-1}(\Sph^{d-1})^{-1}$ and compact $E \subset [1,2]$ establishes~(eq:laconj) of Corollary~(cor:laconj).

## Verification and Acknowledgments

The language models Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject. This note is not formalized in Lean.

## References

- **[AHRS2021]** T.~Anderson, K.~Hughes, J.~Roos, and A.~Seeger, *$L^p \to L^q$ bounds for spherical maximal operators*, Math. Z. **297** (2021), no.~3--4, 1057--1074.

- **[BeltranRoosRutarSeeger2025]** D.~Beltran, J.~Roos, A.~Rutar, and A.~Seeger, *A fractal local smoothing problem for the wave equation*, Bull. Lond. Math. Soc. **57** (2025), no.~12, 3667--3690.

- **[BeltranRoosSeeger2024]** D.~Beltran, J.~Roos, and A.~Seeger, *Multi-scale sparse domination*, Mem. Amer. Math. Soc. **298** (2024), no.~1491, v+104~pp.

- **[BeltranRoosSeeger2026]** D.~Beltran, J.~Roos, and A.~Seeger, *Spherical maximal operators with fractal sets of dilations on radial functions*, Studia Math. **289** (2026), no.~1, 1--32.

- **[Candy2019]** T.~Candy, *Multi-scale bilinear restriction estimates for general phases*, Math. Ann. **375** (2019), no.~1--2, 777--843.

- **[Grafakos2014]** L.~Grafakos, *Classical Fourier Analysis*, 3rd ed., Grad. Texts in Math., vol.~249, Springer, New York, 2014.

- **[Le2026EndpointSparse]** L.~V.~H.~Le, *Endpoint sparse domination on both open boundary edges for the spherical maximal operator*, Hexagon preprint 2612.04093, Zenodo, 2026, <https://doi.org/10.5281/zenodo.25399541>.

- **[LeeJ2011]** J.~Lee, *Endpoint estimates for bilinear oscillatory integral operators related to restriction to the cone*, Trans. Amer. Math. Soc. **363** (2011), no.~2, 763--800.

- **[Lee2003]** S.~Lee, *Endpoint estimates for the circular maximal function*, Proc. Amer. Math. Soc. **131** (2003), no.~5, 1433--1442.

- **[LeeS2006]** S.~Lee, *Linear and bilinear estimates for oscillatory integral operators related to restriction to hypersurfaces*, J. Funct. Anal. **241** (2006), no.~1, 56--98.

- **[LeeZhao2026]** S.~Lee and S.~Zhao, *The strong type endpoint estimate for the local spherical maximal function*, preprint (2026), [arXiv:2610.27803](https://arxiv.org/abs/2610.27803).

- **[RoosSeeger2023]** J.~Roos and A.~Seeger, *Spherical maximal functions and fractal dimensions of dilation sets*, Amer. J. Math. **145** (2023), no.~4, 1077--1110.

- **[RoosSeeger2025]** J.~Roos and A.~Seeger, *Problems on spherical maximal functions*, to appear in Bull. Amer. Math. Soc., [arXiv:2511.11283](https://arxiv.org/abs/2511.11283) (v2, May 2026).

- **[Schlag1997]** W.~Schlag, *A generalization of Bourgain's circular maximal theorem*, J. Amer. Math. Soc. **10** (1997), no.~1, 103--122.

- **[SchlagSogge1997]** W.~Schlag and C.~D.~Sogge, *Local smoothing estimates related to the circular maximal theorem*, Math. Res. Lett. **4** (1997), no.~1, 1--15.

- **[Stein1993]** E.~M.~Stein, *Harmonic Analysis: Real-Variable Methods, Orthogonality, and Oscillatory Integrals*, Princeton Math. Ser., vol.~43, Princeton Univ. Press, Princeton, NJ, 1993.

- **[SteinWeiss1971]** E.~M.~Stein and G.~Weiss, *Introduction to Fourier Analysis on Euclidean Spaces*, Princeton Math. Ser., vol.~32, Princeton Univ. Press, Princeton, NJ, 1971.

- **[Zahl2026]** J.~Zahl, *On maximal functions associated to families of curves in the plane*, Duke Math. J. **175** (2026), no.~2, 199--286.
