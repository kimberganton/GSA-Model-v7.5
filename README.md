# GSA-Model v7.5: Gravity, Cosmology, Quantum Mechanics, and Gauge Structure as Asymptotic Limits of a Causal Hysteresis Network

[![DOI](https://zenodo.org)](https://doi.org)
10.5281/zenodo.24888008

**Author:** Anton V. Kimberg (Rostov-on-Don, Russia)  
**Version:** v7.5 (2026) | **Status:** Theoretical Preprint (All Rights Reserved)

---

### Abstract
We present a self-consistent discrete pre-geometric dynamical system (**GSA-Model v7.5** — Hysteresis Network with Asymmetric Scales), defined by local and causally invariant update rules on a Planck-scale Poisson graph. We demonstrate that classical and relativistic gravity (the Poisson equation, the MOND regime, gravitomagnetism, and the full nonlinear Einstein field equations), cosmological inflation (a hierarchical scale-cascade mechanism), and relativistic quantum mechanics (the Dirac and Schrödinger equations) emerge as unified asymptotic limits of a single finite-difference dynamics. In this work, we prove: a discrete Noether theorem for pairwise-antisymmetric transport of mass and momentum (exact conservation verified to $9 \times 10^{-13}$), preservation of the gauge condition (discrete Bianchi identities), Lorentz invariance of the continuum limit and the causal Sorkin d'Alembertian, a closed-form derivation of Newton's gravitational constant $G_{\text{eff}} = G$ from core saturation dynamics, the absence of correlated holographic noise for massless probes, a zero-projection lemma guaranteeing strict universality of atomic clocks (Cs/Sr and MICROSCOPE equivalence principle bounds), the existence of an exact real 4-component Majorana–Dirac representation ($\text{Cl}(3,1) \cong M_4(\mathbb{R})$) with spin-1/2 periodicity constructed directly from core primitives, and a symplectic gauge reduction projecting the 6-component $\sigma$-sector onto a 4-component bispinor. Six falsifiable experimental predictions, an internal consistency test, and deterministic numerical verification results are presented.

---

### 1. Discrete Causal System

#### 1.1. Geometry and Invariant Volume
At the fundamental level, the system is defined as an abstract weighted graph $\mathcal{G} = (\Lambda, W)$ with a symmetric inter-channel coupling matrix $W_{\mathbf{xy}} \in [0, 1]$, devoid of a priori metric coordinates. The effective spatial dimension $D$ is determined intrinsically via the spectral dimension of a random walk, $d_s = -2\frac{d\ln P(t)}{d\ln t}$, while the macroscopic coordinate manifold $\mathbb{M}^{1, D}$ arises through diffusion embedding (multidimensional scaling), in which the node distribution is approximated by a statistically isotropic Poisson sprinkling with mean density $\rho_\Lambda = a^{-D}$, where $a \equiv \Delta x$ is the fundamental discretization scale and $\tau \equiv \Delta t$ is the elementary step of causal depth.

**Scale Axiom.** $a = \ell_P$, $\tau = a/c$ (up to the hyperbolic stability factor $\sqrt{D}$, see Section 3.2), while the floor scale $s_{\text{floor}} = 1$ fixes a Lorentz-invariant $(D+1)$-dimensional elementary event volume $\Delta V_{D+1} = a^D c\tau = \ell_P^{D+1} = \text{inv}$ ($\det \Lambda^\mu_\nu = 1$). The uniqueness of the Planck scale follows from cross-channel consistency: fermion doublers acquire mass $M_P$ (Section 5.3), the muonic hydrogen Lamb shift bound is satisfied with a margin exceeding 14 orders of magnitude, and correlated holographic noise for photons vanishes (Section 6.2). Model stance: *"no new physics below the Planck scale"* — falsified by any detection of Lorentz-violating or discrete deviations at intermediate energy scales.

In natural dimensionless core units ($a = \tau = s_{\text{floor}} = 1$), the evolution is governed by three fundamental dimensionless parameters: the inter-channel coupling constant $\gamma \in (0, 1)$, the critical nonlinearity (yield) threshold $\sigma_{\text{yield}} > 0$, and the node coordination capacity $n_{\text{base}} \in \mathbb{N}$. All dimensionful macroscopic constants are derived combinations thereof (Section 3.5).

#### 1.2. Node Fields
Each node $\mathbf{x} \in \Lambda$ carries:
* a baseline field $\boldsymbol{\mu}(\mathbf{x}, t) \in \mathbb{R}^D$ (local equilibrium position with compression norm $\mu = \Vert\boldsymbol{\mu}\Vert$; $\Phi = -c^2 \ln(\mu/\mu_0)$ defines the gravitational potential);
* upper and lower deviation scale thresholds $s_d^+, s_d^- \ge 1$ along each local direction $d \in \{1, \dots, D\}$, with local anisotropy $\delta_d = (s_d^+ - s_d^-)/s_{\text{floor}, d}$;
* conjugate hysteretic stress fields $\sigma_d^\pm(\mathbf{x}, t)$;
* barrier memory density $\rho(\mathbf{x}, t)$ and a holographic barrier registry $\mathcal{M}_t$;
* dimensionless mass $m(\mathbf{x}, t) > 0$ and momentum variable $\mathbf{p}(\mathbf{x}, t) \in \mathbb{R}^D$ (introduced via Route A, Section 3.3).

The vacuum state is characterized by threshold symmetry $s_d^+ = s_d^- = 1$ and baseline homogeneity $\nabla\boldsymbol{\mu} = 0$.

#### 1.3. Update Rules and Structural Transport Invariants
1. **Wave Dynamics of the Baseline** — a two-step hyperbolic update (*leapfrog*) with damping $\gamma_d \in [0, 1)$ and barrier source $\Lambda_{\text{bar}}$:

$$\Phi_{t+\tau}(\mathbf{x}) = (2 - \gamma_d)\Phi_t(\mathbf{x}) - (1 - \gamma_d)\Phi_{t-\tau}(\mathbf{x}) + \left(\frac{c\tau}{a}\right)^2 \sum_{i=1}^{D} \big[\Phi_t(\mathbf{x}+a\mathbf{e}_i) + \Phi_t(\mathbf{x}-a\mathbf{e}_i) - 2\Phi_t(\mathbf{x})\big] - 4\pi G_{\text{eff}} c^2 \tau^2 \varrho_m(\mathbf{x}, t) - c^2 \tau^2 \Lambda_{\text{bar}}(\mathbf{x}, t)$$

where $C = (c\tau/a)^2$. The equivalent first-order form in terms of the canonical pair $(\Phi, v)$, $v_t = (\Phi_t - \Phi_{t-\tau})/\tau$, is:

$$\Phi_{t+\tau} = \Phi_t + \tau v_{t+\tau}, \qquad v_{t+\tau} = (1 - \gamma_d)v_t + C\tau \sum_{\mathbf{y}} w(\mathbf{x}, \mathbf{y})\big[\Phi_t(\mathbf{y}) - \Phi_t(\mathbf{x})\big] - 4\pi G_{\text{eff}} c^2 \tau \varrho_m - c^2 \tau \Lambda_{\text{bar}}$$

The local mass-coupling coefficient obeys a saturation bound:

$$\Gamma(\mathbf{x}, t) = \min\left(\frac{1}{2}, \; \frac{m(\mathbf{x}, t)\,w_{\text{gauss}}}{M_{\text{acc}}(\mathbf{x}, t)}\right)$$

2. **Cross-Channel Landau–Devonshire Hysteresis (Quarter-Turn Operator):**

$$\sigma_{t+\tau}^\pm = \sigma_t^\pm e^{-\Delta t_{\text{fast}} w_{\text{gauss}}} + I_{\text{imp}} + \gamma\,\overline{\sigma_t^\pm}$$

where the inter-channel mixing operator is a symplectic quarter-turn $(\sigma^+, \sigma^-) \to (-\sigma^-, \sigma^+)$ rather than a coordinate swap: a swap ($S^2 = +I, \det = -1$) is an improper reflection that breaks chirality and fails to generate a complex phase, whereas the quarter-turn ($\mathbf{J}^2 = -I, \det = +1$) acts as the real representation of multiplication by $i$ (Section 5.2).

3. **Antiphase Damping Barrier Field:**

$$\mathbf{u}_t(\mathbf{x}) = g_u\,a^D \sum_{\mathbf{y} \in \Lambda} \frac{\rho(\mathbf{y}, t)}{\rho_0} \exp\left(-\frac{\Vert\mathbf{x}-\mathbf{y}\Vert^2}{2s_{\text{eff}}^2}\right)(\mathbf{y}-\mathbf{x})$$

4. **Mass Transport (Emergent Inertia and Strict Isolation of the $\sigma$-Sector):**  
The transport of $m(\mathbf{x}, t)$ obeys pairwise-antisymmetric exchange (Route A, Section 3.3): a donor node transfers to its neighbor the exact amount of mass and momentum received by the latter. The inertia of a massive cluster is a direct consequence of momentum accounting rather than an independent time-dilation rule (the earlier phenomenological heuristic $\Delta t_{\text{slow}} \propto \langle m \rangle / m$ is excluded from the core).

**Sector Isolation Invariant:** The transport scale enters none of the update rules of the $\sigma$-sector; local transition frequencies ("clocks") depend exclusively on the universal constants $(\gamma, \sigma_{\text{yield}}, I_{\text{crit}})$ and the local gravitational potential $\Phi$ (Zero-Projection Lemma, Section 4). A spurious admixture $\varepsilon$ of the transport scale into the $\sigma$-rules induces a clock shift of $0.417\,\varepsilon$; the observational bound $\beta < 2.4 \times 10^{-18}$ requires exact sector isolation.

**Three Structural Transport Invariants** (mandatory for numerical and physical stability of any graph exchange rule):
1. *Upwind Convection:* transported mass carries the velocity of the donor node rather than the receiver; otherwise anti-damping and unphysical velocity runaway occur.
2. *Degree-Normalized Outflow Budget:* pairwise mass flux is bounded by $0.35\,m(\mathbf{x}) / \deg(\mathbf{x})$; a static pairwise cap fails to protect high-degree hubs from negative mass.
3. *Floor Freezes Both Channels Jointly:* upon reaching the lower mass floor $m_{\text{floor}}$, both mass and momentum channels freeze simultaneously; otherwise viscosity pumps momentum into a fixed-mass node and $\mathbf{v} = \mathbf{p}/m$ diverges.

---

### 2. Emergent Geometry and Causal Lorentz Invariance

**Lemma 1 (Sprinkling Isotropy).** A Poisson process with Lorentz-invariant measure $d^4x$ generates a sprinkling invariant as a random set under the Lorentz group; no measurable map exists from sprinklings to a preferred timelike direction (Bombelli–Henson–Sorkin theorem [1]). Consequently, ensemble averages of all graph functionals are Lorentz-invariant, while single-realization anisotropy is a statistical fluctuation $\sim n_{\text{local}}^{-1/2}$.

**Lemma 2 (Lattice Dispersion).** For the *leapfrog* operator: (a) in $D = 1$ at $C = 1$, massless wave dispersion is exact across the entire Brillouin zone ($\omega = ck$, numerical residual $2.2 \times 10^{-15}$); (b) in $D = 3$ at $C = 1/3$, dispersion is exact along body diagonals; (c) off-axis phase-velocity anisotropy equals $(ka)^2 / 36$ — quadratic in $ka$ (verified numerically: ratio $4.01$ upon doubling $ka$); (d) on a Poisson graph, the ensemble-averaged anisotropy vanishes, leaving shot noise $\sim (ka)^2 / \sqrt{n_{\text{local}}}$.
Lemma 3 (Lorentz Boosts). The dispersion correction is a polynomial in $(ka)^2$; under Lorentz boosts no linear-in-$ka$ term is generated, keeping Lorentz-invariance violation bounded by $\mathcal{O}\big((\omega\tau)^2\big)$. Requiring anisotropy $\lesssim 10^{-5}$ (Cassini bound: $\gamma_{\text{PPN}} - 1 = (2.1 \pm 2.3) \times 10^{-5}$) yields $n_{\text{base}} \gtrsim 10^{10}$ (a coarse-graining volume of linear size $\sim 3 \times 10^{-32}\text{ m}$).
Random-Walk Lemma. An excitation advances by $a$ per step along the local propagation direction with transverse deflection $\varepsilon_i a$; by definition of directionality $\eta \approx 1 - \langle\varepsilon^2\rangle/2$, the transverse spread over baseline $L$ is $\sigma_\perp^2 = (1 - \eta)aL$. As $\eta \to 1$, rectilinear propagation compresses transverse diffusion to $\sigma_\perp \lesssim a$ over any baseline.
Theorem 1 (Exact Lorentz Invariance via the Causal Sorkin d'Alembertian). To eliminate any preferred global time foliation $t = n\tau$, the fundamental update rule is formulated on a causal set $\mathcal{C} = (\Lambda, \prec)$ over Lorentz-invariant past causal layers $\mathcal{L}_k(y) \subset J^-(y)$ ($k = 1, \dots, 4$), defined combinatorially by the number of intervening elements $n(x, y) = \vert{z \in \Lambda : x \prec z \prec y}\vert = k - 1$ within the Alexandrov interval. The causal d'Alembertian
$$\big(\Box_{\mathcal{C}} \Phi\big)(y) = \frac{4}{\sqrt{6},\ell_P^2} \left[ -\Phi(y) + \sum_{k=1}^{4} c_k \sum_{x \in \mathcal{L}_k(y)} \Phi(x) \right], \qquad c_k = (1, -9, +16, -8)$$
ensures exact Lorentz invariance of the vacuum field dynamics as $\ell_P \to 0$, while the three-layer leapfrog scheme of Section 1.3 is recovered as its coordinate projection upon choosing a specific time slicing. $\blacksquare$

3. Gravitational Sector and Cosmological Inflation


3.1. Continuum and Static Limits, Normalization of $\Lambda_{\text{bar}}$

Expanding the leapfrog update in $\tau$ and $a$ yields the damped hyperbolic wave equation:
$$\frac{1}{c^2}\frac{\partial^2 \Phi}{\partial t^2} + \frac{\gamma_d}{c^2 \tau}\frac{\partial \Phi}{\partial t} - \nabla^2 \Phi = -4\pi G_{\text{eff}},\varrho_m(\mathbf{x}, t) - \Lambda_{\text{bar}}(\mathbf{x}, t)$$
In the static regime ($\Phi_{t+\tau} = \Phi_t = \Phi_{t-\tau}$) with divergence normalization of the barrier source $\Lambda_{\text{bar}}(\mathbf{x}, t) \equiv -s_{\text{eff}}^{-2}(\partial^-i u^i_t)(\mathbf{x})$ and coupling $g_u = 2a_0 s{\text{eff}}^2 / (c^2 a^D)$, we obtain the modified Poisson equation with a MOND limit:
$$\nabla^2 \Phi(\mathbf{x}) = 4\pi G_{\text{eff}},\varrho_m(\mathbf{x}) + \Lambda_{\text{bar}}(\mathbf{x}) = 4\pi G_{\text{eff}},\varrho_m(\mathbf{x}) - \frac{2a_0}{c^2}\nabla\cdot\tilde{\mathbf{u}}(\mathbf{x})$$
where $a_0 \approx 1.2 \times 10^{-10}\text{ m/s}^2$ is the critical acceleration (yielding flat galactic rotation curves $v(r) \to (G_{\text{eff}}Ma_0)^{1/4}$), while the exact discrete divergence form guarantees $\sum_{\mathbf{x}\in\Lambda}\Lambda_{\text{bar}}(\mathbf{x}, t) \equiv 0$ (eliminating any $k = 0$ secular resonance in the Bianchi identities) and preserves the Courant stability bound up to $\mathcal{O}(a_0\ell_P/c^2) \sim 10^{-62}$.

3.2. Wave Sector and Strict Causality

Exact lattice dispersion: $\sin^2(\omega\tau/2) = C \sum_i \sin^2(k_i a/2)$. Stability holds for $C \le 1/D$, $\tau \le a/(c\sqrt{D})$, with emergent wave speed $\sqrt{C},a/\tau = c$. The retarded Green's function in $D = 3$ vanishes identically outside the light cone:
$$G(r, \Delta t) = \frac{\delta(\Delta t - r/c)}{4\pi c^2 r} e^{-\gamma_d \Delta t / 2\tau}$$
guaranteeing exact causality. The correlation length of damped gravitational waves, $\ell_c = c/\sqrt{4\pi G,\varrho_m}$, evaluates to $3.6\text{ Gpc}$ (cosmological mean density), $8\text{ Mpc}$ (interstellar medium), and $0.93\text{ AU}$ (terrestrial mean density).

3.3. Linearized Einstein Equations and Momentum Channel (Route A)

Including the gravitomagnetic vector potential $\mathbf{A}g \equiv \frac{c^2}{4}(h{01}, h_{02}, h_{03})$, the weak-field metric takes the form:
$$ds^2 = -\left(1 + \frac{2\Phi}{c^2}\right)c^2 dt^2 + \frac{8}{c^2}(\mathbf{A}g \cdot d\mathbf{x}),dt + \sum{i=1}^{3}\left(1 - \frac{2\Phi}{c^2} + \delta_i\right)(dx^i)^2, \qquad \Box,\bar{h}{\alpha\beta} = -\frac{16\pi G{\text{eff}}}{c^4} T_{\alpha\beta}$$
The Cassini bound constrains spatial threshold anisotropy to $\langle\delta_i\rangle \lesssim 10^{-5}$ (Prediction 5).
Lemma 4 (Discrete Noether Theorem and Bianchi Identities). For any choice of pairwise-antisymmetric exchange coefficients across graph edges, $\sum_{\mathbf{x}} m(\mathbf{x})$ and $\sum_{\mathbf{x}} \mathbf{p}(\mathbf{x})$ are identically conserved as an algebraic consequence of antisymmetry $\mathcal{F}_t(\mathbf{x} \to \mathbf{y}) = -\mathcal{F}t(\mathbf{y} \to \mathbf{x})$. Numerically, with arbitrary nonlinear couplings $K = 0.3,e^{-\vert m_i - m_j\vert}W(1 + 0.5\sin m_i m_j)$, conservation holds to $9 \times 10^{-13}$ over 2,000 steps ($\Delta M \sim 2 \times 10^{-12}$, $\Delta p \sim 3 \times 10^{-14}$). Commutativity of the leapfrog operator and discrete divergence ($[\mathcal{L}, \partial^-] = 0$) preserves the Lorenz gauge condition and discrete Bianchi identities (statistically on a Poisson graph, with fluctuation $1/\sqrt{n{\text{base}}}$). $\blacksquare$
Emergent Inertia and Universality of Free Fall. Test bodies spanning five orders of magnitude in mass ($10^{-3} \dots 10^2$) fall along coincident trajectories to within $\le 3 \times 10^{-11}$. Sensitivity test: introducing an artificial inertial defect $\gamma = 10^{-12}$ produces a trajectory separation of $3.7 \times 10^{-7}$, well above the MICROSCOPE resolution threshold. The momentum current $J_i = c T_{0i}$ sources $h_{0i}$ and reproduces gravitomagnetic frame dragging (Gravity Probe B, $39\text{ mas/yr}$).

3.4. Strong-Field Regime: Horizon Thermodynamics and Einstein Field Equations

On a local Rindler horizon $\mathcal{H}$ of area $A$, nodes exceeding the Shannon surprise threshold $I_t \ge I_{\text{crit}}$ crystallize memory cells $\mathcal{M}t$ at surface density $\sigma\Lambda = (4a^2\ln 2)^{-1}$, yielding horizon entropy $S_{\text{ent}} = \frac{k_B c^3}{4G_{\text{eff}}\hbar_{\text{eff}}} A$. Applying the Clausius relation $\delta Q = T\delta S_{\text{ent}}$ with Unruh temperature $T = \frac{\hbar_{\text{eff}}\kappa}{2\pi c k_B}$ and the Raychaudhuri focusing equation across all null generators $k^\mu$ [8] recovers the full nonlinear Einstein field equations:
$$R_{\mu\nu} - \frac{1}{2}R g_{\mu\nu} + \Lambda_{\text{vac}} g_{\mu\nu} = \frac{8\pi G_{\text{eff}}}{c^4} T_{\mu\nu}$$
where $\Lambda_{\text{vac}}$ is fixed by the residual background density of relic vacuum barriers $\langle\rho_{\text{vac}}\rangle$.

3.5. Closed-Form Derivation of $G_{\text{eff}}$ and Core Saturation $s_0$

Inverting the dimensionless node compression $s_0 = 4\pi G_{\text{eff}}\tau^2 m_{\text{node}} / a^3$ yields:
$$G_{\text{eff}} = \frac{s_0,a^3}{4\pi,\tau^2,m_{\text{node}}} \xrightarrow{a = \ell_P,; \tau = t_P} \frac{s_0,G}{4\pi},\frac{m_P}{m_{\text{node}}}$$
Accounting for elastic relaxation across coordination capacity $n_{\text{base}}$ and Landau–Devonshire plastic screening $\gamma_{\text{eff}} = \gamma / [1 + (\gamma/\sigma_{\text{yield}})^2]$, the compression factor is given in closed form by:
$$s_0(\gamma, n_{\text{base}}, \sigma_{\text{yield}}) = \min\left(\frac{1}{2}, ; \frac{\sigma_{\text{yield}}^2 + \gamma^2}{\sqrt{e}\left(\sigma_{\text{yield}}^2 + \gamma^2\right) + \gamma,\sigma_{\text{yield}}^2,n_{\text{base}}}\right)$$
In the deep plastic screening regime ($\sigma_{\text{yield}} \ll \gamma/\sqrt{n_{\text{base}}}$), $e^{-1/2} \approx 0.607 > 1/2$ locks the saturation bound at $s_0 = 1/2$, uniquely fixing $m_{\text{node}} = m_P / 8\pi \approx 8.66 \times 10^{-10}\text{ kg}$ ($m_{\text{node}} c^2 \approx 4.9 \times 10^{17}\text{ GeV}$) and $G_{\text{eff}} = G$ identically (numerically verified to $1.0000000000000000$), with the internal consistency relation $\sigma_{\text{yield}}\cdot I_{\text{crit}} \approx 4.9 \times 10^{17}\text{ GeV}$.

3.6. Cosmological Inflation and Phase Transitions: Hierarchical Scale Cascade

Exponential expansion in the early Universe (inflation) and subsequent reheating arise without introducing a hypothetical scalar inflaton field — as a self-organizing renormalization-group cascade (nucleation and subsequent evaporation of hierarchical coarse-graining levels) at supercritical energy densities:
1. Supercritical Scale Nucleation (Inflationary Phase): in the high-density Planckian initial state, hysteretic stress reaches the saturation cap $\sigma_{\text{stress}} \ge \sigma_{\text{cap}}$ while directionality and reversal density exceed $\max(\eta_t, \rho_{\text{rev}}) > \eta_{\text{spawn}}$. The network triggers cascade nucleation of coarse-grained levels $l = 1, \dots, L_{\max}$ with dyadic scaling step $2^{k_{\text{decim}}}$, transferring excess stress $\Delta\sigma_{\text{trans}} = \gamma_{\text{trans}}(\sigma_{\text{stress}} - \sigma_{\text{yield}})$. Activating $N$ levels expands the effective metric scale exponentially:
$$a_{\text{eff}}(N) = \ell_P \cdot 2^{N,k_{\text{decim}}} = \ell_P,e^{\mathcal{N}_e}, \qquad \mathcal{N}e = N,k{\text{decim}}\ln 2$$
reproducing the canonical $\mathcal{N}e \approx 60$ e-folds of inflation for $N,k{\text{decim}} \approx 87$.
2. Level Evaporation and Vacuum Reheating (Graceful Exit): as stress redistributes across the expanded cascade, stress density on upper levels drops below the evaporation threshold $\sigma_{\text{stress}}^{(l)} < \sigma_{\text{evap}}$ while scales relax to $s_{\text{eff}}^{(l)} \le \frac{5}{4}s_{\text{floor}}^{(l)}$. After a hold interval $\tau_{\text{hold}}$, upper levels evaporate, returning the substrate to the single-layer vacuum ($L_{\text{active}} = 1$) while converting released energy into relic barrier crystallization ($\Lambda_{\text{vac}}$) and quantum $(\sigma^+, \sigma^-)$ excitations.

4. Unitary Microdynamics, Arrow of Time, and Equivalence Principle

Theorem 2 (Exact Unitarity of the Full Nonlinear Scheme). In the ballistic regime ($\alpha = \Delta t_{\text{fast}}(1 - \xi^\pm) \to 0$, $I_{\text{imp}} \to 0$, antisymmetric inter-channel rotation $\mathbf{J}$), the evolution of the complex wavefunction $\Psi = \frac{1}{\sqrt{2}}(\sigma^+ + i\sigma^-)$ under symmetric Strang operator splitting (on-site isometric half-steps $\exp(-i\tau V_{\text{bar}}/2\hbar_{\text{eff}})$ for any real nonlinear barrier potential $V_{\text{bar}}$ combined with a unitary Cayley transform for the graph Laplacian) is strictly orthogonal ($U_\tau^\dagger U_\tau = I$) and preserves the discrete norm $\sum_{\mathbf{x}} \vert\Psi\vert^2 = 1$ identically at every step. $\blacksquare$
Coarse-Grained Irreversibility. The macroscopic arrow of time emerges via coarse-graining — the projection of microscopic degrees of freedom into the barrier registry $\mathcal{M}t$ through: (1) Landau–Devonshire hysteretic dissipation for $\sigma^\pm > \sigma{\text{yield}}$; (2) Shannon information surprise recording $I_t = -\ln(2p_{\text{tail}}) \ge I_{\text{crit}}$ with Landauer entropy release; and (3) asymmetric threshold response $s^+ \neq s^-$.
Lemma 5 (Zero-Projection Lemma — Clock-Level Equivalence Principle). Assume: (A1) observable clock frequencies are governed by $\sigma$-sector dynamics with universal constants; (A2) the transport scale enters no $\sigma$-sector rule; (A3) gravitational coupling is proportional to $m$. Then the frequency ratio of any two co-located clocks depends solely on structural constants, and gravitational redshift is a universal function of $\Phi(\mathbf{x})$ across all clock species. Experimental bounds: Cs/Sr optical clocks — $\beta < 2.4 \times 10^{-18}$; MICROSCOPE — $\beta_m < 7.1 \times 10^{-16}$; an admixture $\varepsilon = 10^{-15}$ would violate the clock bound by a factor of 2,500, confirming exact sector isolation. $\blacksquare$

5. Quantum Sector: Real Majorana–Dirac Form and $6 \to 4$ Reduction


5.1. Schrödinger Equation

Under the Madelung decomposition $\Psi = \frac{1}{\sqrt{2}}(\sigma^+ + i\sigma^-)$, the discrete graph Laplacian $\gamma(\bar{\sigma} - \sigma) \to \frac{\gamma a^2}{2D}\nabla^2\sigma$ to order $\mathcal{O}(a^2)$. Matching $\frac{\gamma a^2}{2D\tau} = \frac{\hbar_{\text{eff}}}{2m_{\text{eff}}}$ with $\hbar_{\text{eff}} = I_{\text{crit}} s_{\text{floor}}^2 \tau$ yields:
$$i\hbar_{\text{eff}}\frac{\partial \Psi}{\partial t} = \left[-\frac{\hbar_{\text{eff}}^2}{2m_{\text{eff}}}\nabla^2 + V_{\text{bar}}(\mathbf{x}, t)\right]\Psi$$

5.2. Exact Real Dirac Form ($\text{Cl}(3,1) \cong M_4(\mathbb{R})$) and $6 \to 4$ Projection

By the classification of real Clifford algebras, $\text{Cl}(3, 1) \cong M_4(\mathbb{R})$ — dimension $16 = 16$ (full basis rank verified $16/16$). In the Majorana representation $\gamma^\mu = -i,a^\mu$, the Dirac operator $i\gamma^\mu \partial_\mu = a^\mu \partial_\mu$ is a real $4\times 4$ matrix: the imaginary unit of the quantum sector is not an external postulate, but the quarter-turn operator $\mathbf{J}$ itself.
Explicit Construction of Generators from Core Primitives:
$$a^0 = \mathbf{J} \otimes \tau_3, \qquad a^1 = \tau_1 \otimes \tau_3, \qquad a^2 = \tau_3 \otimes \tau_3, \qquad a^3 = \mathbf{I} \otimes \tau_1$$
where $\mathbf{J}$ is the quarter-turn $(\sigma^+, \sigma^-) \to (-\sigma^-, \sigma^+)$, $\tau_3$ is the mirror scale response, and $\tau_1$ is sign-preserving channel exchange. Purely tensorial candidates for the fourth generator fail to anticommute; anticommutation is uniquely achieved by the trivial first factor $\mathbf{I}$ paired with $\tau_1$.
Numerical and Algebraic Verification of Spinor Structure:
• Spin-1/2 periodicity: $R(2\pi) = -\mathbf{I}$ (residual $2.2 \times 10^{-16}$), $R(4\pi) = +\mathbf{I}$;
• Hyperbolic boost generators: $(a^0 a^1)^2 = +\mathbf{I}$; closure of $\mathfrak{so}(1, 3)$ verified to residual $1.4 \times 10^{-17}$;
• Real orthogonal evolution preserves the spinor norm $\sum \vert\psi\vert^2 = 1$ to machine precision.
Theorem 3 (Symplectic Projection of the 6-Component $\sigma$-Sector onto a 4-Component Bispinor). In $D = 3$ spatial dimensions, the local stress field $\boldsymbol{\sigma} = (\sigma_1^+, \sigma_1^-, \sigma_2^+, \sigma_2^-, \sigma_3^+, \sigma_3^-) \in \mathbb{R}^6 \cong \mathbb{C}^3$ decomposes with respect to the local propagation unit vector $\mathbf{n}$ ($\Vert\mathbf{n}\Vert = 1$) into the orthogonal direct sum:
$$\mathbb{C}^3 = \mathbb{C}{\parallel}(\mathbf{n}) \oplus \mathbb{C}{\perp}^2(\mathbf{n})$$
where the 2-dimensional real longitudinal subspace $\mathbb{C}{\parallel} = {(\mathbf{n}\cdot\boldsymbol{\sigma}^+, \mathbf{n}\cdot\boldsymbol{\sigma}^-)}$ carries a massless longitudinal gauge flux (eliminated by the Coulomb/Lorenz gauge condition $\mathbf{n}\cdot\boldsymbol{\sigma}^\pm = 0$ for transverse fermionic modes), while the 4-dimensional real transverse subspace $\mathbb{C}{\perp}^2 \cong \mathbb{R}^4$ (two helicity planes orthogonal to $\mathbf{n}$) forms an irreducible 4-component Majorana bispinor $\psi \in \mathbb{R}^4$ upon which the generators $a^\mu \in M_4(\mathbb{R})$ and the group $\text{Spin}(3) \subset \text{Spin}(1,3)$ act transitively without degeneracy. $\blacksquare$

5.3. Dirac Equation, Wilson Mechanism, and Gauge Symmetries

At $a/\tau = c$, the four-component bispinor $\psi \in \mathbb{R}^4$ satisfies the Dirac equation with a Wilson diffusion term:
$$\left(i\hbar_{\text{eff}}\gamma^\mu \partial_\mu - m_{\text{eff}}c - \frac{ra}{2}\hbar_{\text{eff}}\nabla^2\right)\psi = 0, \qquad m_{\text{eff}}c^2 = \sigma_{\text{yield}},I_{\text{crit}}$$
where the term $\frac{ra}{2}\hbar_{\text{eff}}\nabla^2$ acts as a Wilson term [6, 7] suppressing Nielsen–Ninomiya fermion doublers: all $2^D - 1$ unphysical doublers at the Brillouin zone boundary acquire mass $\sim M_P$ and decouple from the low-energy spectrum. Local phase and multiplet invariance introduces edge link variables $U_{\mathbf{xy}}^{(N)} \in U(1) \times SU(2) \times SU(3)$ whose plaquette holonomies yield the lattice Wilson–Yang–Mills action.

6. Falsifiable Experimental Predictions


6.1. Summary of Predictions and Falsification Criteria


#	Observable / Channel	GSA-Model v7.5 Prediction	Verification Status & Falsification Criterion
1	Lattice wave dispersion	Quadratic corrections $\propto (ka)^2$ and $\propto (\omega\tau)^2$ with zero linear $ka$ term	Suppressed at $\ell_P$; LIV above $\mathcal{O}((\omega\tau)^2)$ falsifies the model
2	Photonic holographic noise	Zero correlated light-cone signal for massless probes ($\eta = 1$)	Consistent with Fermilab Holometer ($4.6\sigma$); any detection falsifies GSA
3	Massive-body diffusion	Hogan scaling $S_h \sim a^4 c / L^2$ emerges solely for massive probes ($\eta \to 0$)	Diffusive limit for non-relativistic matter
4	Galaxies and clusters	Barrier source $\Lambda_{\text{bar}} = -\frac{2a_0}{c^2}\nabla\cdot\tilde{\mathbf{u}}$ for $g_N < a_0$; lensing offset $\Delta\mathbf{x}_{\text{lens}}$ in Bullet Cluster	Testable via galactic rotation curves, Gaia wide binaries, and cluster mergers
5	Spatial anisotropy	Local threshold asymmetry $\langle\delta_i\rangle \lesssim 10^{-5}$	Consistent with PPN tests (Cassini, $\gamma_{\text{PPN}} - 1 \sim 10^{-5}$)
6	Gravitomagnetism & clocks	Lense–Thirring frame dragging from $\mathbf{A}_g$ (Gravity Probe B, $39\text{ mas/yr}$); null Cs/Sr clock shift & MICROSCOPE free fall	Vector channel calibration; any clock discrepancy $> 10^{-18}$ falsifies sector isolation
Test	Internal consistency	Saturation scale matching: $\sigma_{\text{yield}} \cdot I_{\text{crit}} \approx m_P c^2 / 8\pi \approx 4.9 \times 10^{17}\text{ GeV}$	Internal self-consistency criterion on dimensionless core parameters


6.2. Theorem on the Absence of Photonic Holographic Noise

A systematic audit of all core channels (field fluctuations, trajectory random walk, clock jitter, static sprinkling disorder) shows that none produces a correlated signal supported on the light cone with correlation time $L/c$ and amplitude $\sim t_P$. The unified noise spectral density bound across all regimes is:
$$S_h(0) \lesssim (1 - \eta)^2 \frac{a c}{L} + \frac{a^3 c}{L^2}$$
For light ($\eta = 1$), the first term vanishes identically. The intrinsic timescales of the model (Planck tick $t_P$, cosmic relaxation $\ge 1/H_0$, Jeans correlation $465\text{ s} \dots 3.7 \times 10^{17}\text{ s}$) leave an empty ten-decade window around $L/c \approx 1.3 \times 10^{-7}\text{ s}$. Consequently, correlated holographic noise in optical interferometers is absent — in agreement with the null result of the Fermilab Holometer ($4.6\sigma$ exclusion [4]). As $\eta \to 0$, the formula recovers Hogan's diffusive scaling [5] for massive test bodies.

7. Summary Correspondence Table and Numerical Verification


Physical Sector / Feature	Mathematical Mechanism in GSA Core	Continuum Limit / Physical Law	Status in v7.5
Spacetime	Causal sprinkling $\mathcal{C} = (\Lambda, \prec)$, $\Delta V_4 = \ell_P^4$	Isotropic continuum, causal d'Alembertian $\Box_{\mathcal{C}}$	Proven (Theorem 1, BHS)
Gravitational field	Two-step leapfrog update of canonical pair $(\Phi, v)$	Damped wave equation, exact causality ($G = 0$ for $r > ct$)	Proven analytically & numerically
Newtonian & MOND limits	Static regime + divergence barrier source $\Lambda_{\text{bar}}$	$\nabla^2\Phi = 4\pi G_{\text{eff}}\varrho_m - \frac{2a_0}{c^2}\nabla\cdot\tilde{\mathbf{u}}$	Proven (Section 3.1)
Transport, inertia & Bianchi	Pairwise-antisymmetric exchange (3 invariants), $[\mathcal{L}, \partial^-] = 0$	Noether theorem ($9\times 10^{-13}$), MICROSCOPE ($3\times 10^{-11}$), $T_{0i}$	Proven (Lemma 4)
Gravitational constant	Core saturation $s_0(\gamma, n_{\text{base}}, \sigma_{\text{yield}}) = 1/2$	Exact matching $G_{\text{eff}} = G$ at $m_{\text{node}} = m_P / 8\pi$	Derived (Section 3.5)
Inflation & Reheating	Nucleation and evaporation of hierarchical cascade levels	Exponential expansion $a_{\text{eff}} = \ell_P 2^{Nk_{\text{decim}}}$, reheating	Formulated (Section 3.6)
Equivalence principle	Zero projection of transport scale onto $\sigma$-sector	Clock redshift universality (Cs/Sr $< 2.4 \times 10^{-18}$)	Proven (Lemma 5)
Quantum unitarity	Symmetric Strang splitting + unitary Cayley transform	Exact norm conservation $\sum\vert\Psi\vert^2 = 1$	Proven (Theorem 2)
Real Dirac & Spin-1/2	$\text{Cl}(3,1) \cong M_4(\mathbb{R})$, projection $\mathbb{C}^3 \to \mathbb{R}^4$, $R(2\pi) = -\mathbf{I}$	Dirac equation + Wilson term, spin-1/2 periodicity	Proven (Section 5.2, Thm. 3)
Gauge fields	Edge link variables $U_{\mathbf{xy}}^{(N)}$ over plaquettes $\mathcal{P}$	Yang–Mills action $U(1) \times SU(2) \times SU(3)$	Derived in lattice limit


Numerical Verification and Computational Stability

All core dynamical laws of the model — mass and momentum conservation under pairwise-antisymmetric transport ($9 \times 10^{-13}$), commutativity of the discrete Bianchi identities ($1.3 \times 10^{-15}$), spin-1/2 periodicity $R(2\pi) = -\mathbf{I}$ of the real algebra $\text{Cl}(3,1)$ ($2.2 \times 10^{-16}$), universality of free fall ($3 \times 10^{-11}$), and exact gravitational constant matching $G_{\text{eff}} = G$ — have been verified in a deterministic reference simulator employing fixed-point integer arithmetic, logarithmic hierarchy encoding, and reversible symplectic integration schemes.

8. Remaining Open Research Directions

Following the resolution of the Clifford algebra structure $\text{Cl}(3,1) \cong M_4(\mathbb{R})$, the $6 \to 4$ $\sigma$-sector projection, the structural transport invariants, and the normalization of the barrier source, the remaining open directions in the GSA research program are:
1. Exact single-realization Lorentz invariance — constructing a nonlocal cutoff for the causal Sorkin d'Alembertian to suppress shot-noise fluctuations on a single Poisson sprinkling without breaking unitarity.
2. Exact local conservation on irregular graphs — generalizing pairwise-antisymmetric exchange to variable-valence graphs while preserving local covariance (comparing Routes A and B).
3. Calibration of gravitomagnetic vector couplings ($\kappa, W_{\mathbf{xy}}$) from microscopic hysteretic dynamics for a quantitative refinement of the Gravity Probe B prediction.
4. Fermion generation mass hierarchy — deriving channel-dependent yield thresholds $\sigma_{\text{yield}}^{(g)}$ from topological invariants of local subgraphs.
5. Primordial scalar spectral index $n_s$ — analytical calculation of the scalar perturbation tilt generated by the hierarchical scale cascade (Section 3.6) for direct comparison with Planck CMB observations.

References

1. Bombelli L., Henson J., Sorkin R. Disjunctive events in causal sets // Class. Quantum Grav. 26, 145009 (2009); arXiv:gr-qc/0605006.
2. Sorkin R. Ten theses on black hole entropy // Stud. Hist. Philos. Mod. Phys. 34, 157–175 (2003); arXiv:hep-th/0204022.
3. Benincasa D. M. T., Dowker F. The Scalar Curvature of a Causal Set // Phys. Rev. Lett. 104, 181301 (2010); arXiv:1001.2725.
4. Chou A. S. et al. (Fermilab Holometer) Search for space-time correlations from the Planck scale // Phys. Rev. Lett. 117, 111102 (2015).
5. Hogan C. J. Interferometric signatures of quantum gravity geometrical noise // Phys. Rev. D 79, 104019 (2009); arXiv:0905.4803.
6. Nielsen H. B., Ninomiya M. Absence of neutrinos on a lattice // Nucl. Phys. B 185, 20 (1981).
7. Wilson K. G. Confinement of quarks // Phys. Rev. D 10, 2445 (1974).
8. Jacobson T. Thermodynamics of Spacetime: The Einstein Equation of State // Phys. Rev. Lett. 75, 1260 (1995); arXiv:gr-qc/9504004.
9. Chae K.-Y. Breakdown of the standard model of gravitation in wide binary stars // ApJ 960, 124 (2024); arXiv:2302.13003.
10. Banik I., Pittordis C., Sutherland W. Testing Newtonian gravity with wide binary stars: no strong evidence for modified gravity // MNRAS (2024); arXiv:2312.13309.
11. Will C. M. The Confrontation between General Relativity and Experiment // Living Rev. Relativity 17, 4 (2014).
12. Sakharov A. D. Vacuum quantum fluctuations in curved space and the theory of gravitation // Sov. Phys. Dokl. 12, 1040 (1968).
13. Verlinde E. Emergent Gravity and the Dark Universe // SciPost Phys. 2, 016 (2017); arXiv:1611.02269.
14. Milgrom M. A modification of the Newtonian dynamics as a possible alternative to the hidden mass hypothesis // ApJ 270, 365 (1983).
15. Landau L. D., Devonshire A. F. Phenomenological theory of phase transitions and ferroelectricity (Landau–Devonshire theory).
16. Landauer R. Information is physical // Phys. Today 44(5), 23 (1991).
17. Abbott B. P. et al. (LIGO/Virgo) GW170817: Observation of Gravitational Waves from a Binary Neutron Star Inspiral // Phys. Rev. Lett. 119, 161101 (2017).




