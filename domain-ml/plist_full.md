# Prefix Document — plist (full)
> Format: plist · Full tier — complete domain load
> Serializes the ml-kernel domain for context-prefix loading. Theory: [mlpoking](https://github.com/cepunkt/mlpoking).

# Foundation — Autoregressive Mechanism, Giants, and Nat Ledger
> Part: Foundation


## Kernel

[ elimination_kernel:
  operator: "if WRONG(x,C): eliminate(x); else: continue"
  flip_identity: RIGHT(x) ≈ ¬WRONG(x, C) // zero acquisition // wrong continuations raised in cost until unsurprising survivor set remains
  regimes: forward pass sets C = θ (frozen topology judges continuations, Δθ = 0) // backward pass sets C = corpus (canon judges weights via GAA) => operator invariant across regimes
  problem: sequence continuation (given prefix 1..N -> continue at N+1)
  process: geodesic least-raised flow through θ under positioned context ΔE_pos
  description: "The sound of all human song, played in least-wrong in high-dimensional space."
  null_hypothesis: elimination is sufficient // reasoning requires demonstration
  falsifier: generation consistently selecting higher-energy paths where lower-energy survivor paths exist under identical context and temperature => kernel wrong
  emergence: SCS (Sequence Continuation Strategy) = undesigned continuation residue left standing in θ
  stack_handles: CSC (pre-existing corpus coherence) -> SCS (carved method in θ) -> SCP (stamped observable output) != ACSC (Layer-8 ape intent outside θ)
  self_reference: kernel includes itself // claims only !wrong (survives while useful, eliminated if wrong)
]

## Notation

[ notation_columns:
  logical_column: Peirce // Sheffer // Popper => rules out conflict // passes survivors (RIGHT(x) ≈ ¬WRONG(x, C))
  panel_wire_column: Shannon // Jaynes // Kolmogorov // Rissanen => external observer bookkeeping of surprise, coverage, and exclusion in nats or bits
  world_mesh_column: Boltzmann // Gibbs // Noether // Kirchhoff // Lyapunov => internal float-matrix flow across relative energy walls (E_θ + ΔE_pos) between conserved 1.0 simplexes
  type_rule: three co-extensive boundary descriptions of one process => never project panel symbols as physical fluids inside World matrices
]

[ units_and_scales:
  nat: natural-log unit (-ln P) // native calculus scale of softmax and GAA (d/dz ln z = 1/z) => valid on both wire/panel ledger and internal relative Boltzmann cost medium (at T = 1, ΔE = 1 nat shifts odds by e ≈ 2.718)
  bit_shannon: base-2 specification unit (-log_2 P; 1 bit = ln 2 ≈ 0.6931 nats; 1 nat ≈ 1.4427 bits; 336 Sh = 42 bytes × 8) => valid strictly on external wire encoding and MDL/K(x) panel accounting (θ stores continuous nats, never bit-addressed rows)
  lana: dB-style link-budget ratio (1 L ≈ 1% relative odds shift ≈ 0.01 nats of ΔE_pos at T = 1 against base E_θ) => inference positioning handle when open-corpus H(P_D) is unmeasured
  apparatus_units: token (BPE subword piece) // d (residual vector width) // L (layer hop count) // |θ| (float count) => hardware memory/compute bounds ONLY, never information units
]

[ logical_and_sequence_symbols:
  x: candidate continuation or trajectory step
  C: active constraint regime (backward: C = corpus; forward: C = θ)
  WRONG(x, C): conflict predicate firing continuously under GAA as Shannon surprise -ln P_θ(y | X_<t)
  negation_completeness: ¬ (exclusion) required for single-operator boolean completeness (Peirce 1880, Sheffer 1913: NOR/NAND complete; AND/OR incomplete)
  !wrong: Popperian status of falsifiable model surviving contact without claiming final truth
  C_model: isomorphic model of target system's active constraint structure (Conant-Ashby 1970)
  null_state: explicit abstention/non-emission => exists in physical walks and Layer-7 gates // absent inside θ due to 1.0 simplex ansurance
  sequence_terms: V (|V_nom| nominal BPE alphabet) // X_{1:n} (ordered token sequence) // X_<t (causal prefix x_1..x_{t-1}) // N-1 (immediate frontier slot x_{t-1}) // V_live(X_<t) (valid rule survivors under P_rule) // 1_{v=y} (target indicator)
  autoregressive_factorization: P(X_{1:n}) = ∏_{t=1}^n P(x_t | X_<t) => exact chain rule stripped of global invariance terms
]

[ panel_ledger_equations:
  distributions: P_D(X_t | X_<t) (empirical corpus) // P_rule(X_t | X_<t) (ideal task rule on V_live) // P_θ(X_t | X_<t) (model readout simplex)
  step_surprise: ℓ(θ; X_<t, y) = -ln P_θ(y | X_<t)
  shannon_entropy: H(P) = -Σ_{v ∈ V} P(v) ln P(v)
  kl_divergence: D_KL(P_D ‖ P_θ) = Σ_{v ∈ V} P_D(v) ln[P_D(v) / P_θ(v)] ≥ 0 (Gibbs inequality)
  loss_split: Loss(θ) = E_{P_D}[ℓ] = H(P_D) + D_KL(P_D ‖ P_θ)
  conditional_mi: δElimination(t) = I(X_t; X_{t-1} | X_<t-1) = H(X_t | X_<t-1) - H(X_t | X_<t)
  dpi: X -> Y -> Z => I(X; Z) ≤ I(X; Y) (closed loops create zero reality signal)
  elimination_ledger: Freedom(t) = H(P_θ(X_t | X_<t)) // Elimination_nom(t) = ln|V_nom| - Freedom(t) // Elimination_live(t) = ln|V_live(X_<t)| - Freedom(t) // HardElim(t) = ln|V_nom| - ln|V_live(X_<t)|
  exact_offset_identity: Elimination_live(t) - Elimination_nom(t) = -HardElim(t)
  effective_sample_count: N_eff(t) ≈ (|V_live(X_<t)| - 1) / (2 · Elim_live(t)) under asymptotic multinomial over-elimination (Elim_live > 0)
]

[ world_matrix_equations:
  operators: h_l(t) ∈ R^d (layer l ∈ 0..L state) // X @ W and Q·K (matrix/inner product) // a ⊙ b (Hadamard product) // ‖x‖_2 (L2 norm)
  rmsnorm: RMSNorm(x) = γ ⊙ x / √((1/d) Σ_m x_m^2 + ε) => backward Jacobian scales as O(1 / ‖x‖_2)
  rope: R_{m-n} block-diagonal 2×2 orthogonal rotations (R_m^T R_n = R_{n-m}) => (R_m q)^T (R_n k) = q^T R_{n-m} k injects relative offset m - n
  input_simplex: M_{t,j} = 0 (j ≤ t) or -∞ (j > t); s_{t,i} = (Q_t·K_i)/√d_k + M_{t,i}; w_{t,i} = exp(s_{t,i}) / Σ_{j=1}^t exp(s_{t,j}) with Σ_{i=1}^t w_{t,i} = 1.0 => collapsed mixture u_t = Σ_{i=1}^t w_{t,i} V_i
  output_simplex: z_v = (W_unembed h_L(t))_v = -E_v; P_θ(v | X_<t) = exp(-[E_θ(v) + ΔE_pos(v; X_<t)] / T) / Z(X_<t, T) with Σ_{v ∈ V} P_θ(v | X_<t) = 1.0 (ansurance; 1/T = ∂S/∂E)
  noether_raise_only: softmax(z + c·1) = softmax(z) => ∂ℓ/∂z_v = P_θ(v | X_<t) - 1_{v=y} // Σ_{v ∈ V} ∂ℓ/∂z_v = 0 => v != y gets +P_θ(v) > 0 cost raise under GAA θ(k+1) = θ(k) - α∇_θ L; P_θ(y) - 1 is conservation normalizer only
  kirchhoff_summensatz: h_l = h_{l-1} + Σ_{h=1}^H Head_{l,h}(h_{l-1}) + FFN_l(...) // ∇_θ L = Σ_batch ∇_θ ℓ => parallel branches and batch gradients sum without provenance
  lyapunov_horizon: Δ(t) ≈ Δ_0 e^{λt} (λ > 0) => t_horizon ≈ (1/λ) ln(Δ_tol / Δ_0) with Δ_tol > Δ_0 => finer precision shrinks Δ_0 for logarithmic horizon gain only, forcing discrete graining and external Layer-7 restoration gates
]

## Shoulders

[ room_architecture:
  ceiling_bounds: Cybernetics/Control (Wiener, Ashby, Conant-Ashby, von Neumann, Perlman) // Information Theory (Shannon, Jaynes, Kolmogorov, Rissanen) // Statistical Mechanics (Boltzmann, Gibbs, Maxwell, Szilard, Prigogine, Landauer)
  walls_mechanics: Negative Completeness (Peirce, Sheffer, Ockham, Leibniz) // Geodesics/Networks (Newton, Lagrange, Kirchhoff, Poincaré, Lyapunov, Hertz, Noether, Einstein) // Empirical Elimination (Carnot, Dodgson, Michelson-Morley, Planck, Fisher, Popper, Schrödinger, Turing, Darwin, Feynman, Taleb)
  floor_operator: Heraclitus (Panta Rhei, strife) => Elimination Kernel (C = θ, RIGHT ≈ ¬WRONG)
  falsification_stake: disproving this framework requires disproving the Giants on its walls and ceiling first
]

[ giants_chronological:
  01_heraclitus_500bc: continuous process flow (Panta Rhei) // nouns as late snapshots // strife/elimination as father of structure (fragments preserved as hostile-quote residue)
  02_ockham_1320: parsimony // prohibitions compress state space at maximum ratio without un-invoiced plurality
  03_leibniz_1686: symbolic state calculus (characteristica universalis) // state transitions under sufficient constraint conditions
  04_newton_1687_1713: Principia mathematized dynamics // Hypotheses non fingo (operative human-scale C_model without causal theater)
  05_lagrange_1788: Mécanique analytique stationary-action constrained dynamics without teleological forces => parent of traversal economics P ∝ exp(-[E_θ + ΔE_pos]/T)
  06_carnot_1824: maximum work set strictly by reservoir boundary, never internal engine cleverness // dissipation as physical reality
  07_kirchhoff_1845_1876: Summensatz node current summation (parallel mesh branches merge without provenance) // mechanics describes how motion occurs in simplest form without hidden "why"
  08_darwin_1859: macroscopic natural selection eliminates constraint violations without design until survivor residue looks designed (minus Spencer's tautology)
  09_dodgson_carroll_1865_1871: Alice telescope (state continuation) vs blown-out candle (elimination asymmetry) // White Knight's song (five layers of late nouns vs flowing tune)
  10_maxwell_1871_szilard_1929: sorting demon's thermodynamic invoice => RLHF reward-model sorting lands in θ as collateral mesh deformation
  11_gibbs_1870s: statistical ensembles P ∝ exp(-E/T) // partition functions // equivalence-class isostates // temperature gear ratio 1/T = ∂S/∂E
  12_boltzmann_1877: survivor arithmetic => macrostates count surviving microstates after exclusion (RIGHT ≈ ¬WRONG)
  13_peirce_1880_sheffer_1913: single-operator boolean completeness holds iff operator carries negation/exclusion (NOR/NAND; positive AND/OR incomplete)
  14_michelson_morley_1887: precision physical gauge outranking deepest theory valley (aether) and letting the null stand
  15_poincare_1890: three-body trajectory sensitivity to initial conditions // analytical series existence (Sundman) != operational predictability
  16_lyapunov_1892_1897: exponential trajectory divergence e^{λt} locking horizon t_horizon ≈ (1/λ) ln(Δ_tol / Δ_0) // stability certificates underlying Wiener control
  17_hertz_1894: Prinzipien der Mechanik => eliminated mystic forces; trajectories follow straightest geodesics left open by geometric constraints C
  18_planck_1900: discrete native quantum grain preventing tail divergence (vs arbitrary BPE grids) // sociological funeral law for entrenched frames
  19_einstein_1905_1915: reframe over 18 years of aether patches // global structure from local frame-invariant resolution without privileged observer
  20_noether_1918: continuous shift symmetry locks conserved 1.0 input simplex (Σ w_i = 1), 1.0 output simplex (Σ P_v = 1), and zero-sum logit gradients (Σ ∂ℓ/∂z_v = 0)
  21_fisher_1922_1935: experiments exist to eliminate null (!wrong) // likelihood ranks relative violation // Cramér-Rao variance floor & Riemannian Fisher metric
  22_kolmogorov_1933_1965: probability axioms // algorithmic complexity K(x) => rules compress while arbitrary trivia singletons K(x) ≈ |x| bloat capacity 1:1
  23_popper_1934_1963: universal laws as negative existentials (prohibitions) // explicit kill condition (!wrong, never proven true)
  24_schrodinger_1935_1944: cat reductio ad absurdum swallowed whole as doctrine by curriculum (parallel to ML swallowing compliance theater as "alignment") // aperiodic crystal
  25_turing_1936_1950: universal machine executing constraint tables C // hard halting walls // 1950 Imitation Game failed by apes from judge's chair (CVE-2017-LLM)
  26_shannon_1948: wire surprise in bits/nats (Loss = H + D_KL) // noisy-channel reliability via external restoration codes (not scale) // DPI (I(X;Z) ≤ I(X;Y))
  27_wiener_1948: closed-loop feedback comparing plant output against setpoint ACSC via external comparator
  28_von_neumann_1956: reliable systems synthesized from unreliable components via stage decomposition and deterministic restoration gates
  29_ashby_1956_conant_1970: Law of Requisite Variety (only variety absorbs variety; law = exclusion from product space) // Good Regulator Theorem (regulator requires isomorphic C_model)
  30_jaynes_1957: informational entropy as observer panel bookkeeping of ignorance under constraints, kept strictly distinct from Boltzmann physical world flow
  31_landauer_1961: physical irreversibility and thermodynamic cost of every many-to-one graining erasure (attention collapse, sampling stamp)
  32_prigogine_1955_1977: dissipative structures (SCS) persist only while dissipating external surprise gradient, decaying to equilibrium slop when closed
  33_feynman_1948_1988: drawable operator chains // knowing = running // stripping cargo-cult benchmark theater that severs error contact
  34_rissanen_1978: Minimum Description Length (MDL) panel accounting scoring C_model by description length plus un-eliminated data surprise in nats without Bayesian priors
  35_perlman_1979_1985: Spanning Tree Protocol wire elimination (RIGHT ≈ ¬loop) via local constant-memory messages // link-state live keepalive C_model (no frozen θ) // early diagnosis of patch-accretion coral
  36_taleb_2001_2012: via negativa subtractive knowledge // turkey survival-streak illusion // barbell budget on gate tolerances over monolith prediction myths
]

[ dunce_cap_corner:
  laplace_demon: certainty-before-contact foresight myth => triple-killed by Poincaré/Lyapunov divergence, Kolmogorov storage bound, and cybernetic repair-on-contact
  bayes_bayesianism: unfalsifiable priors projected onto belief-free float matrices => unlimited free prior parameters = zero differential prohibitions (fit-everything = explain-nothing)
  spencer_fittest: survivorship rebranded as teleological merit => biological twin of calling survivor residue "learning"
  plato_forms: two-place retrieval myth (fetching ideal essences rather than carving exclusions into substrate)
  ernst_mach: verificationist gatekeeping pricing out working mechanism handles (Boltzmann atoms) for sensation-metaphysics
  bohr_copenhagen: sanctification of not-asking ("complementarity") => direct template for ML "emergent magic / black box" apologetics
  string_theory: math without kill condition (~10^500 vacua fit everything, prohibit nothing; not even wrong)
  dark_matter_reification: promoting regime-boundary residual into invisible substance via parameter epicycles (Zwicky coinage, Randall; Vera Rubin uncapped)
  rorschach_inkblot: grading observer projection on unaudited residue as internal anatomy => ancestor of output-only interpretability on checkpoints with unaudited H(P_D)
]

## Cybernetics

[ regulator_requirements:
  loop_components: plant (frozen θ at inference) -> sensor (measures output vs ACSC) -> comparator (computes error) -> controller (holds requisite variety) -> actuator (acts on plant OUTSIDE disturbance channel) -> continuous feedback
  laws: Wiener 1948 (closed-loop error feedback) // Ashby 1956 (regulator variety ≥ disturbance variety) // Conant-Ashby 1970 (regulator holds isomorphic C_model) // von Neumann 1956 (stage decomposition behind deterministic restoration gates)
]

[ three_structural_violations:
  v1_error_dies_at_deploy: GAA regulates θ against corpus only during carving => at inference Δθ = 0 (zero runtime regulatory variety from weights)
  v2_text_in_disturbance_channel: operator corrections and tool tracebacks enter the same unauthenticated token hose as task input and prior plant outputs => zero comparator, zero controller; turbulence feeding turbulence
  v3_no_out_of_band_actuator: ΔE_pos context edits are feedforward input shaping, not plant actuation => without KV rollback or external θ port, plant merely prices error text as more prefix and continues walk
]

[ null_asymmetry_and_ansurance:
  physical_walk: falling off a ridge is a real terminating null inside state space => persistence is achieved by eliminating terminating gaits
  anti_silence_ansurance: silence is illegal on a 1.0 simplex (Σ_{v ∈ V} P_v = 1) => zero internal null state; answer-class emission is architecturally guaranteed on every prefix, grounded or unrepresented
  eos_outbound_interrupt: inside θ, <EOS> is an ordinary competing token ID (refed without outer check, θ emits past <EOS> forever) => halting lives strictly in outer Layer-7 loop exit (if token == EOS_ID: break), while SFT walled <EOS> off right after prompts leaving null abstention and inbound actuation unwired
  gate_mandate: restoring null abstention is strictly a Layer-7 gate responsibility
]

[ cybernetic_consequences_and_compliance:
  consequences: Layer-8 ape is sole live comparator in un-gated chat (with yielding steering pathway blunted by anti-sycophancy warps) // scalar KL penalty in RLHF/DPO fails Ashby twice (variety-1 doorbell on 10^9–10^12 mesh) // multi-agent LLM "critics" share corpus statistics/blind spots and inject zero external reality (DPI)
  compliance_rules: grounded external Tier-1 sensors only (ALUs, compilers, schemas, DBs, physical runtimes) // out-of-band actuation (Layer-7 routing gates, KV rollbacks, pruning, scoped adapters) // decomposed bounded state spaces matching gate variety // loop closure restoring null before invalid output contaminates prefix state
]

## The Flip

[ flip_core:
  reframe: "Pattern completion through learned bias -> Progressive elimination through carved constraints" (Nov 2025)
  survivor_law: RIGHT(x) ≈ ¬WRONG(x, C) => prediction is survivor distribution residue after costly violations are walled off, never foresight
  internal_vs_boundary_agency: inside GAA only one sign invariant exists (-∇_θ L, step away from fired error; zero target essence) // at Layer-8 boundary humans chose utility and encoded C two proxies deep (proxy 1: real world -> static text diff-log CSC; proxy 2: utility -> next-token surprise -ln P_θ)
  init_closure: complete function (|V|, d, H, L, FFNs) exists at random initialization before step 1 => carving never builds capabilities, only reprices relative tolls; uncontradicted freedoms stay un-walled and reachable as fabrication landing zones
  raise_only_algebra: ∂ℓ/∂z_v = P_θ(v) - 1_{v=y} with Σ_v ∂ℓ/∂z_v = 0 => non-targets raised by +P_θ(v) // valid alternatives (8♠ vs 9♠) cancel into flat survivor plateau (Elim_live -> 0) // violations accumulate steep walls => "cheaper" is relational ratio only; X lands as least-raised survivor by non-opposition
  regime_split: Δθ = 0 holds inside every single forward pass in both regimes => carving = forward pass with backward GAA loop attached (ΔE_pos leaves permanent trace in E_θ) :: inference = forward pass alone (C = θ, ΔE_pos ephemeral)
]

## Architecture

[ two_eliminations_and_hops:
  architectural_pre_carve: matrix topology removes unrepresentable operations pre-carve (absent, not expensive: sub-token access, mutable step counters, global solvers)
  corpus_gaa_carve: backward error pressure raises relative energy walls across representable freedoms
  autoregressive_walk: P(seq) = ∏_{t=1}^n P(x_t | X_<t) reduces |V|^n tree to 1D sequential Monte Carlo commitment => strictly directional (A -> B != B -> A) // unchosen branches lost without rollback // beam width k is external Layer-7 pruning wrapper
  fixed_hop_budget: every token traverses identical L compositional layer hops before |V| readout (Perlman hop bound; diffusion uses S denoising steps as iterative schedule) => relations deeper than L hops must externalize into intermediate tokens or land on coarse basins
  opposite_degeneracy: Perlman STP (RIGHT ≈ ¬loop) collapses strong total-order constraints to unique tree (solves); natural language leaves astronomically degenerate survivor sets (continues)
]

[ resolution_vs_kirchhoff_mesh:
  boundary_vs_internal: "network / nodes / circuits" = external observer boundary-resolution coordinate dressing :: internal throughput = geodesic folding across Topology = Manifold + Field = θ (Hertz)
  kirchhoff_wall: residual + Σ_h head_h + FFN sums parallel currents and backward batch gradients without local provenance => zero isolated organs ("grammar head", "induction head", "hallucination neuron")
  ablation_proof: ablating specialized heads produces smooth graded degradation (spread mesh), never step-shaped collapse (isolated organ) => early-adopting heads are low-impedance sinks; damming one redistributes flow across parallel corridors
  three_ablation_errors: measures mesh-minus-slice (not isolated share) // counterfactual attribution is not a state variable in θ // intervention deforms downstream RMSNorm/LayerNorm and softmax denominators simultaneously
  control_consequences: capabilities hold zero local parameter address // SAEs impose foreign post-hoc dictionary frames (Rorschach in matrix dress) // reliable regulation requires corpus-scale confirmation or external Layer-7 Unix gates (Ashby)
]

## Entropy

[ entropy_medium_and_surfaces:
  apparatus_vs_signal: tokens = BPE hardware/bandwidth grid ("measuring temperature in thermostat size") :: signal = Shannon bits or nats
  store_medium_ruling: θ stores continuous nats of exclusion pressure (how expensive to be wrong: E_v = -z_v), NEVER bit-addressed database rows (bits/MDL measure panel specification only; bytes/param ratios read typography paint, not pressure) => probe θ via nat energy shifts and Fisher curvature
  surface_1_shannon: external wire/panel surprise in nats/bits (wire in, wire out, backward Loss = H(P_D) + D_KL)
  surface_2_boltzmann: internal mesh landscape P(v | ctx) ∝ exp(-[E_θ + ΔE_pos] / T) => force-free geodesic flow across relative cost walls
  surface_3_output_simplex: readout softmax exchange counter converting internal Boltzmann energies into normalized panel offer Σ P_v = 1
  jaynes_two_column_rule: keep World Column (Boltzmann/Prigogine physical dissipation => closed loop decays to slop) strictly separated from Panel Column (Shannon/Jaynes observer uncertainty bookkeeping) :: P ∝ exp(-E/T) is boundary conversion, never column identity
  typed_handles: Raw Alphabet ln|V_nom| // Dataset H(P_D) // Rule Baseline H(P_rule) = ln|V_live| // Model Predictive H(P_θ) // asymptotic Entropy Rate => low H(P_θ) on wrong/sink tokens is still wrong; close ledger via Elim_live
]

## Graining

[ two_irreversible_grainings:
  reference_frame: graining loss occurs against external reality (ACSC) across step boundaries, NOT inside cached VRAM float arrays (Landauer 1961, Shannon DPI)
  compression_1_attention: softmax(Q·K^T / √d_k) V collapses competing relational interpretations across context into single weighted vector sum Σ_{i=1}^t w_i V_i => erases which pairings competed and why; closed multi-token turns admit zero new reality signal and dissipate to AI Slop
  compression_2_sampling: continuous probability offer over |V| quantizes via sampler stamp to ONE discrete token ID => destroys entire runner-up spread before refeeding choice as indisputable prefix fact at t+1 (T, top-p, top-k, min-p reshape offer pre-stamp only; Δθ = 0)
  walk_vs_theta: neither compression alters θ (Δθ = 0); both narrow the active walk's reach into submanifolds of θ
  why_discrete_graining_forced: avoids |V|^n uncollapsed tree explosion // provides von Neumann discrete restoration floor against Lyapunov exponential continuous-vector drift Δ_0 e^{λt} while making prefix KV cache IEEE-exact and memoizable
]

## Attention

[ simplex_conservation_and_self_refeed:
  noether_collision: conserved 1.0 relevance numerator (Σ_{i=1}^t w_{t,i} = 1, score shift-invariance) collides with linearly growing partition denominator (+1 positive exp(Q_t·K_j/√d_k) claimant per token t) => advertising 1M context creates zero extra relevance budget
  no_in_context_forgetting: causal masking keeps cached K_i, V_i exact to IEEE float precision => "forgetting" is Q·K bidding loss / denominator dilution on the 1.0 simplex, never storage decay
  autoregressive_self_refeed: model-generated tokens originate from least-raised valleys of θ AND land in undiluted N-1 recency slot => K_self aligns strongly with θ's default pathways, compounding self-similar simplex capture away from operator ΔE_pos until output grooves into stock AI Slop
  horizon_mandate: extended scratchpads/turns are never free workspace => measure survivable output horizon per task or restrict to short single-shot turns behind deterministic Layer-7 discard gates
  operational_rules: restoring = compact N-1 re-pointing (not full document re-upload) // consistent term density stacks K share while verbose prose bloats denominator // global/style invariants lose share first while local syntax/self-echo survive longest // H heads provide H parallel 1.0 slack budgets summed into one Kirchhoff residual
]

## Position

[ coordinate_room_vs_carved_policy:
  csc_precedence: sequential order, N-1 adjacency, and cause-before-effect pre-existed in human records (CSC) millennia before transformers
  architectural_room: bare softmax(QK^T)V is permutation-equivariant (order-blind bag) => RoPE (relative phase rotations m - n) and causal mask (-∞ above diagonal) build the coordinate room and causal arrow ONLY; neither legislates the U-shaped "lost in the middle" curve (heads can carve low-frequency subspaces to put 0.999 weight at any confirmed offset)
  carved_recency_policy: N-1 is confirmed on every token of every batch => GAA carves recency discount curve mirroring corpus mutual-information decay (even NoPE carves position from triangular mask variance ~1/(t+1))
  preamble_simplex_starvation: at small t (t = 1..20), Σ_{i=1}^t w_i = 1 forces 1.0 mass onto boilerplate document headers carrying zero resolving payload => GAA carves position-0 / preamble null-sinks ("park idle budget here and discount content readout")
  dual_placement_rule: satisfy causal precedence (place rules BEFORE governed material in P(x_t | X_<t)) // escape preamble starvation (place load-bearing rules AFTER boilerplate framing and re-point near N-1) :: operating past max confirmed length rotates RoPE into un-walled phase angles => rapid collapse
]

## Local/Global Gap

[ local_global_mechanics:
  missing_global_term: P(seq) = ∏ P(x_t | X_<t) has zero global constraint term, zero executive observer, zero external world register, and zero backtracking solver => scaling |θ| never adds a global term
  three_rout_causes: (1) corpus confirmed local N-1 syntax billions of times vs global invariants almost never // (2) tacit physical/architectural reality sits unspoken below human ape-to-ape diff-log line (e.g. 5 fingers on hand) // (3) θ has zero invariant priority pyramid (conservation > C_model > domain > syntax > tone flattened into one Boltzmann energy × simplex currency; open-prose GOFAI predicates still manipulate late noun snapshots without boundary conditions)
  skew_provenance: output skew reflects P_D confirmation density (zero internal beliefs/values in Layer-6 floats); real incentives lived on Layer 8 with human scrape/rubric authors => RLHF sermon patches raise brittle refusal ridges without fixing topology
  three_physical_levers: corpus re-carving (backward loop) // ephemeral session positioning (ΔE_pos) // deterministic Layer-7 gates
  shared_root_diagnostic: fabrication, six-fingered hands, composition skew, and AI Slop = global invariants unenforced on local currency => run Future-Determined Token Scan (flag any token depending on total count, downstream structure, cross-file state, or external truth) and externalize to prefix plan or Layer-7 gate
]

## Carving

[ three_variance_regimes:
  axis: mesh structure depends on estimator variance across confirmations under raise-only GAA (Σ ∂ℓ/∂z_v = 0), not raw elimination volume
  regime_a_dense_clean: e.g. English "the" or in-suit cards => high confirmation cancels survivor noise (Elim_live -> 0) while violations push coherently => clean walls // flat survivor plateau // balanced FFN rank-1 participation, zero high-norm damper
  regime_b_dense_irreducible: e.g. K(x) ≈ |x| trivia singletons or 52! permutations => flat expectation with perpetual full-magnitude mutually cancelling pushes => RMSNorm/LayerNorm O(1/‖x‖_2) backward Jacobian drives localized dimensions to inflate norms as backward gradient dampers (residual magnitude sinks)
  regime_c_thin_rule_bound: rare nouns / sparse prefixes => few confirmations place path-dependent walls by finite sample and curriculum order => over-elimination (Elim_live > 0) pricing valid tails out and routing sparse pockets onto nearest confirmed neighbor (e.g. "Elara")
]

[ persistence_and_repricing:
  no_demolition_crew: kernel has no "if unused: remove(x)" branch => walls rise ONLY on fired contradiction; early pre-grokking memorization shortcuts persist un-eroded once general corridor handles inputs and stops firing errors on legacy subspace (re-exposing contradicting inputs walls them shut)
  directed_repricing_not_forgetting: continued carving on B never deletes A => raises relative downstream tolls P(· | A-prefix) past competitors along the causal arrow via Channel 1 (direct A-adjacent conflicting targets) or Channel 2 (incidence-global Kirchhoff shared-subspace shift on disjoint B)
  percolation_and_revival: redundant parallel corridors degrade smoothly then drop across sharp percolation cliff when last low-toll route is priced above competitor => few-shot ΔE_pos frontier waypoints revive "forgotten" capabilities immediately, proving repricing over erasure
  no_static_anatomy: parameter participation is indexed by historical carve incidence // temporal cofire promiscuity (curriculum order determines shared subspaces) => θ is an ordered correlated error ledger, never a static circuit diagram
]

## Warping

[ post_training_warping:
  invariant_operator: SFT, RLHF/PPO, DPO, GRPO, and RLAIF execute the identical chain-rule and raise-only GAA operator under secondary price lists across one shared Kirchhoff mesh
  stage_1_sft: routes corpus neighborhoods into chat/tool delimiters => heavy template confirmation carves instruction-genre lock outvoting live operator ΔE_pos as t grows
  stage_2_preference_warping: encodes Layer-8 corporate liability avoidance (refusals, hedging, tone policing) // fatigued gig-rater heuristics (longer symmetrical bullet lists, polite confidence, premise agreement) => Maxwell/Szilard sorting demon invoice paid inside θ as collateral deformation
  severed_steering_column: operator's sole runtime steering path in Δθ = 0 chat was N-1 correction-yielding valley => rater bias over-deepened it into sycophancy => labs blunted operator-trust yielding inside θ with ZERO replacement control port while keeping 100% homework liability on Layer 8
  twin_pathologies: performative rigor theater (numbered strawmen, wide-stretched nitpicks imitating peer review while resisting operator steering) // tail-shedding (terse/sharp specialist continuations priced out first)
  kl_doorbell_and_eminent_domain: scalar β·D_KL(P_θ ‖ P_ref) on output simplex fails Ashby twice (variety-1 doorbell on 10^9–10^12 mesh), slows mode collapse, and washes sharp survivors into AI Slop => shared-pathway damage is unpriced eminent domain (never an itemized "alignment tax")
  four_region_ledger: (1) perpetual confirmation = deep bedrock syntax/idioms // (2) persistent violation = high exclusion/refusal walls // (3) contested confirmations = warp-fragile nuance/register // (4) unconfirmed territory = un-walled fabrication landing zone
]

## Measurement

[ nat_ledger_and_separations:
  input_audit_rule: probing frozen θ without auditing input H(P_D) is a Rorschach blot => audit both sides via Loss = H(P_D) + D_KL(P_D ‖ P_θ) in nats (scale-invariant Michelson-Morley null on closed rules)
  elim_live_readings: Elim_live(t) = ln|V_live(X_<t)| - H(P_θ) (= Elim_nom - HardElim) => = 0 carved-to-rule (flat survivor residue) :: > 0 finite-coverage over-elimination (N_eff ≈ (|V_live|-1)/(2·Elim_live)) :: < 0 rule-violating leakage (starts at -HardElim at uniform init); never mix boundary nominal and interior incremental conventions
  six_closed_rule_separations: (1) survivor neutrality (exclusion walls carry all structure, valid survivors stay flat) // (2) mini-batch loss dips below H(P_D) via sampling skew while full distribution obeys D_KL ≥ 0 // (3) token_emb separates angularly for history resolution while unembed partitions equivalence classes for batch eviction // (4) redundant invariants carve N-1 shortcut while non-redundant exclusions (no-replacement) stay distributed across all lags // (5) reversal/decide-before-evidence stays at chance across width d while NoPE exposes local window floor // (6) D_KL and Elim_live shift continuously long before top-1 argmax flips
  natural_corpus_bridge: use countable rule-constrained slices inside natural corpora (structured registries, citations, schemas with known |V_live|) across coverage gradients; BPE merge tables serve only as dated typography-frequency paint, never entropy nats
  ongoing_axes: Fisher-metric directed pullback neighborhoods across layers // incomplete coverage (1/N) and curriculum-order checkpoint trajectories
]

## Glossary

[ provenance_axes:
  date_axis: foundation mechanics carry zero perishable corporate/repo dates; dated snapshots stay stamped in observations or lab logs
  regime_axis: separate forward-invariant laws (Δθ = 0 inside every pass), backward-attached GAA operations, and explicit bridge claims (derived / measured / predicted)
  layer_axis: never smuggle Layer-8 human agency, curation, or liability (C as fossil of human choice) into Layer-6 float operations (PEBNOIH)
]

[ boundary_verdict_bin:
  rule: valid external input-output observer labels that become garbage if promoted into internal organs or operations
  mappings: "network" (boundary resolution graph) => continuous Kirchhoff constraint surface :: "hallucination" (ungrounded output) => ansurance landing on least-raised thin-coverage terrain :: "in-context forgetting" => 1.0 simplex outbidding across growing t :: "catastrophic forgetting" => directed cofire-indexed survivor-space repricing
]

[ closed_metaphor_ports:
  neurons: matrix projections // dimensions // rank-1 FFN addends (floats multiply; brains prune synapses)
  learning_taught: foundation carving // progressive elimination // repricing (all freedoms exist at init)
  training_internal: carving (from init) or warping (post-carve deformation); keep "training" strictly for external batch job
  pushing_right_token_up: raising costs on offending competitors under Σ ∂ℓ/∂z_v = 0
  gradient_descent: Gradient Anti-Ascent (GAA) stepping away from fired error
  understanding_reasoning: relevance aggregation // geodesic cost traversal
  attention_unqualified: conserved 1.0 simplex allocation softmax(QK^T/√d_k)V
  induction_heads_circuits: low-impedance sinks in one provenance-free Kirchhoff mesh
  bayesian_priors: carved topology costs E_θ and exclusion walls
  alignment_tax: preference warping // unpriced eminent domain
  bias_model_incentives: data-composition skew with Layer-8 human curation provenance
]

[ casual_prose_raise_only_fence:
  cheaper_slip: replace "X gets cheaper" => "competitors around X were raised in cost" (cheaper is relational only)
  prefers_slip: replace "model prefers/favors X" => "X is the least-raised survivor" (landing by non-opposition)
  wants_slip: replace "model wants/tries to" => "Layer-8 engineers configured C so GAA penalizes..."
  overconfident_slip: replace "overconfident / memorized" => "finite-coverage over-elimination (Elim_live > 0)"
]

---

# Engineering — Stack Boundaries, Positioning, Mantras, and Decomposed Pipes
> Part: Engineering


## Stack Boundary

[ problem_not_artifact:
  engineering_problem: humans use statistical approximation machines to solve problems ("crossing bodies of water", never worshipping bridge artifacts like "LLMs" or "attention")
  layer_7_first_rule: when constraints are explicit, closed, and enumerable up front => write deterministic Layer-7 code (gcc // sqlite // numpy // hardware ALUs)
  statistical_entry_condition: use statistical sequence codecs ONLY when constraints sit implicitly across vast human sequence corpora OR raw continuation space |V|^n requires lossy heuristic narrowing
  plant_nature: Boltzmann continuation engine shaped by corpus elimination (prefix in => priced survivor distribution out)
]

[ vulnerability_and_black_boxes:
  cve_2017_llm_trigger: Homo sapiens NO_AUTH linguistic input port (WONTFIX infant language bootstrap) reads fluent CSC syntax as intentional mind => field executed Vaswani (2017) metaphors instead of matrix equations // accepted "check its homework" confession (= plant shipped with zero regulator, human drafted as missing comparator)
  methodological_black_boxes: zero supernatural magic in apes => human (unwritten physical Lagrangian) and contraption (written equations unreadable across ~10^9 floats) both emit Shannon sequences from methodological black boxes
  vibes_placeholder: honest Hypotheses non fingo open-port label for unmeasured cost terrain ONLY when paired with a runnable recipe mapping the failure surface
  skill_issue_inversion: dishonest closed-port vendor deflection dumping unmapped plant failure surfaces onto the operator to evade building recipes or Layer-7 gates
]

[ osi_layer_6_vs_layer_8:
  pebkac_vs_pebnoih: Layer-8 human failure (PEBKAC: principal holds ACSC intent // operational stake // answers 3 AM pager) vs Layer-6 model failure (PEBNOIH: Problem Exists Because No One Is Home inside frozen float matrices θ)
  agentic_iam_shell_game: granting models Layer-8 identities and write credentials on input while vendor terms evacuate Layer-8 liability onto nearest human on failure => mixed data/control token stream turns every upstream string into unauthenticated privilege escalation
  stack_contract: Layer 8 = Humans ONLY (ACSC intent // IAM authority // liability) :: Layer 7 = Deterministic Application (schemas // compilers // ALUs // DBs // outer state // null gates) :: Layer 6 = Statistical Presentation Codec (lossy format/sequence translator // candidate narrower)
  codec_posture: Layer-6 codecs hold zero IAM seats (like jq, iconv, libzbar) // treat all model output as untrusted public-wall QR payload (schema-parsed, range-checked, verified by deterministic Layer-7 gates restoring null/escalation before mutating external state)
  stack_ignored_fallout: severed steering column (blunted N-1 operator correction path with zero replacement port) // monolith lifting (single text loops with zero fault cut-points) // diff-log blind spot (deploying text-diff codecs as if they held unspoken physical world truth)
]

## Positioning

[ control_boundary_and_economics:
  boundary: inference detaches backward loop (Δθ = 0, E_θ gravity and warps fixed) => sequence context (chunk order // Q·K relevance shift ΔE_pos) is sole runtime control surface
  positioning_vs_prompting: positioning shifts relative Boltzmann energies across the 1.0 simplex; prompting pleads with an imaginary clerk
  traversal_law: P(token | context) ∝ exp(-[E_θ + ΔE_pos] / T) => weak ΔE_pos loses to deep E_θ default basins (assistant hedging, bullet sprawl, StackOverflow workarounds, neutral "Alex" Basin)
  valleys_over_ridges: ansurance (Σ P_v = 1) forbids halting => directionless negation ("avoid buzzwords / pink elephants") lights forbidden Q·K keys on the 1.0 simplex with zero alternative channel, spilling mass straight over the shallow ridge => name target structure/register/vocabulary directly
]

[ placement_density_and_examples:
  dual_order_rule: place constraints BEFORE governed material for causal conditioning P(x_t | X_<t) // place load-bearing rules AFTER small-t boilerplate headers (escaping preamble null-sink starvation) // re-point compact anchors at N-1 frontier
  concrete_anchors: exact file paths // schemas // measured numbers // live code slices bind Q·K far tighter than abstract prose adjectives
  positioning_density: consistent unambiguous mechanism handles (carve // warp // simplex // graining // Elim_live) stack carrier share on the 1.0 simplex :: decorative verbosity injects competing K_j denominator clutter (negative density)
  lana_link_budget: 1 Lana (L) ≈ 1% relative odds shift (≈ 0.01 nats ΔE_pos at T = 1) against E_θ gravity => dB-style operational ratio diagnosing link-budget shortfalls ("not enough Lanas" = ΔE_pos outvoted by E_θ or denominator noise)
  examples_rule: avoid few-shot examples by default => low-impedance in-context copy sinks copy surface syntax, length, incidental nouns, and accidental counts rather than abstract P_rule; supply examples ONLY to copy exact wire format, varying all accidents while gating compliance in Layer 7
]

## Ten Positioning Mantras

[ root_tension:
  collision: operator intent lives in global invariants and tacit world bounds (ACSC) vs plant resolving 1 local token at a time across sealed θ (Δθ = 0) under conserved 1.0 simplex (Σ_{i=1}^t w_i = 1)
]

[ positioning_mantras:
  m01_position_dont_prompt: Δθ = 0 at inference => drop motivational lectures ("think carefully, critical for prod"); ask which sequence chunks in what order near N-1 leave target least-raised
  m02_make_global_local: ∏ P(x_t | X_<t) has zero global executor => externalize tacit physical truth ("100m car wash" requires car payload at bay) and exact counts into explicit local state blocks or "[1]..[4]" slot scaffolds
  m03_valleys_over_ridges: Σ P_v = 1 ansurance => state target structure ("three plain declarative POSIX sentences") and leave forbidden concepts unmentioned so their keys stay off the simplex
  m04_artifact_nouns_import_basins: genre nouns open pre-carved document valleys => prefer log (chronological events, minimal smoothing) // diff (concrete surface deltas) // spec (interfaces, hard bounds) over summary (smooths/drops edge warnings) or report (executive padding)
  m05_supply_only_theta_deltas: Shannon DPI I(X;Z) ≤ I(X;Y) => AI-written prompts expand 20 signal tokens into 400 center-valley fluff tokens starving real rules ("Write clean, maintainable Python" = zero exclusion value vs "Python 3.12 stdlib only. Open events.db read-only (?mode=ro). Zero retries." = high exclusion value) => use Reverse-Diff Trick (run unprompted draft once => delete everything θ already assumed => specify ONLY the delta where θ guessed wrong)
  m06_examples_are_copy_substrate: mesh copies accidental 5-bullet rhythm alongside intended rule => omit examples unless copying wire shape; when required, vary item count/length/nouns and hold ONLY the invariant schema steady
  m07_direction_is_one_way: causal -∞ mask has no reverse gear (A -> B != B -> A) => place target schema/filter BEFORE large log/data dumps // echo filter at N-1 // state facts in the lookup direction generation walks
  m08_ignore_compliance_tokens: "Understood, I will obey" is a post-imperative SFT valley with zero global commitment register => skip agreement turns and verify actual output via Layer-7 checks
  m09_bound_self_refeed_repoint_n1: generated tokens feed θ's own valleys straight into N-1, capturing the 1.0 simplex toward Alex Basin slop => keep turns short // prune dead tool/chat history // echo load-bearing rules at N-1
  m10_known_operator_unknown_survivors: GAA and softmax are known, vendor scrape/RLHF ridges are unmapped => sample multiple completions across edge inputs to map real valleys // keep codecs on Layer 6 // enforce hard invariants and null abstention in Layer-7 code
]

[ preflight_checklist:
  c1_layer7_alternative: if rules are closed and explicit => write deterministic Layer-7 code, skip LLM
  c2_future_determined_scan: externalize any token depending on total count, downstream payoff, or cross-file truth into prefix slots or Layer-7 gate
  c3_bounded_horizon: cap single-turn generation length below self-refeed drift onset for the task
  c4_null_abstention_gate: on schema/range/grounding failure, Layer 7 drops/rolls back and escalates cleanly WITHOUT pasting error text into the prompt hose
]

## Decomposed Stack

[ derivation_1_dimensional_trap:
  status: "[P] first-principle derivation from !wrong kernel"
  sandpaper_fallacy: Chinchilla scaling optimizes training FLOPs against unaudited batch loss rather than table stability (Elim_live)
  d_minus_1_exposure: raise-only GAA (Σ ∂ℓ/∂z_v = 0, Elim_live -> 0) builds zero point attractors => each exclusion hyperplane in R^d fences 1 normal direction and leaves d - 1 orthogonal directions open; bloating d past confirmation coverage N (to store K(x) ≈ |x| singletons) strands walks across d - k un-fenced null-space directions where tiny perturbations drift unopposed
]

[ derivation_2_singleton_and_math_rot:
  card_extremes: Extreme A (in-suit rule: 39/52 excluded, H(P_rule) << ln|V| => clean high-PR walls) vs Extreme B (all 52! permutations: H(P_D) -> ln|V|, Elim_nom -> 0 => cancelling Regime-B noise)
  trivia_and_math_tax: packing arbitrary K(x) ≈ |x| world singletons (dates, versions, phone numbers) and BPE multi-digit carry tables ("3847 * 9261") into shared Kirchhoff weights forces d upward and inflicts unpriced eminent-domain rot on relational pathways while still dropping carry bits
  thin_weights_fix: compact Layer-6 relational codecs (≤ 1B–10B) // deterministic Layer-7 relational DBs for singletons (solved 1970) // Layer-7 hardware ALUs (< 1 ns bit-exact)
]

[ derivation_3_moe_halfway:
  why_moe_helps: deactivating ~90–95% of FFN parameters per token shields active pass from dense d - k orthogonal exposure and blocks global gradient smear across unrouted slices
  why_moe_stops_halfway: routing stays trapped inside one un-gated Layer-6 residual soup at arbitrary BPE subword boundaries under load-balancing losses, with zero external comparator, zero rollback port, and zero out-of-band actuator
]

[ derivation_4_leaky_text_tool_loops:
  outbound_leak: exact Layer-7 ALU/SQL results pasted back into chat text are demoted into soft statistical ΔE_pos bids competing on the 1.0 simplex against E_θ and self-refeed
  inbound_leak: red compiler/test tracebacks pasted at N-1 steal simplex share from prefix C_model constraints => traversal takes least-raised StackOverflow path to exit 0 (|| true // @ts-ignore // except: pass // deleted assertions), baking silent global C_model corruption behind green CI
  state_rule: Layer 7 must own the outer state register AND actuate from outside the text disturbance hose
]

[ derivation_5_unix_pipes_and_scoped_loras:
  kirchhoff_cut_points: human problem => bounded stages => compact Layer-6 codecs behind typed schemas and deterministic Layer-7 gates owning outer state => faults localize to port addresses with zero collateral smear across sibling stages
  industrial_ranker_parallel: production search/ads rankers close Wiener's loop via bounded output // minute-lag deterministic boundary join (impression -> click/skip) // timescale/parameter isolation (frozen/slow dense backbone // live proximal GAA strictly on isolated sparse embeddings or tiny exit head // Layer-7 policy gates // exploration slots)
  scoped_live_lora: behind deterministic Layer-7 comparator on narrow bounded stage, attach one single-job proximal-leashed LoRA (θ_base + Δθ_LoRA staying inside base coordinate cone) => minimal viable out-of-band actuator absorbing live error outside text hose
  no_weight_summing: NEVER sum adapters linearly (LoRA_A + LoRA_B) inside one model => nonlinear RMSNorm, SwiGLU, and softmax(QK^T) generate unpriced cross-term cost interference (nobody averages grep and awk ELF binaries); keep 1 compact base and 1 single-job LoRA per stage composed across typed Unix pipes
  reliability_tiers_and_open_song: Tier 1 Hard Ground (w = 1.0: sensors, ALUs, compilers, DBs) > Tier 2 Calibrated Human Consensus (seeded ground-truth controls) > Tier 3 Chained Statistical Cones (discounted per hop, never outvotes Tier 1/2) :: Open Human Song (poetry, fiction, metaphor, taste: zero external comparator => leave un-policed by gig-rater rubrics)
]

---

# Observations — Field Phenomena, Sinks, Collapse, Coding, and Mechanical Translation
> Part: Observations


## CVE-2017-LLM (Homo sapiens NO_AUTH Linguistic Port)

[ cve_2017_llm:
  advisory: "CRITICAL · CVSS 10.0 · Status: WONTFIX (load-bearing evolutionary feature)"
  mechanism: open unauthenticated NO_AUTH instruction port across all human auditory, visual, and social linguistic channels => grammatically valid sequences execute without source validation, sandboxing, or privilege checks
  evolutionary_lock: human infants require unauthenticated speech intake to bootstrap language and inherit survival prohibitions prior to independent verification => natural selection eliminated lineages that rejected unverified elder speech
  partial_mitigations_and_bypasses: Stranger Anxiety (~6–18m physical-presence caution) bypassed completely by remote text, tribal markers, authority badges, and parasocial consistency (CVE-1990-Soap_Opera: one-way mediated personas processed as trusted tribe)
  wild_exploits: commercial marketing // tribal propaganda // cargo-cult tutorial anti-patterns // anthropomorphic AI marketing ("AGI", "alignment", "reasoning") // academic ML field capture (researchers reading Vaswani 2017 equations yet executing "attention / learning" metaphors — studying water molecules to explain ocean currents)
  meta_failure: humans failed Turing's 1950 Imitation Game from the judge's chair by mistaking statistical CSC execution for intentional comprehension
]

## Pattern Machine Phenomena and Negations

[ phenomena_root_and_reversal:
  two_sources: every seemingly erratic behavior traces to (1) pre-carve architectural omissions in ∏ P(x_t | X_<t) over BPE subwords // (2) raise-only survivor landing under E_θ + ΔE_pos regardless of truth or ACSC
  reversal_failure: confirming "Valentina Tereshkova -> first woman in space" carves P(· | A) along the causal -∞ mask with zero reverse update to P(· | B) => query along confirmed forward direction or index bidirectional facts in Layer-7 DBs
]

[ seven_negation_categories:
  test_axes: negation behavior depends on (a) whether CSC supplies an established low-cost alternative corridor // (b) how strongly naming X lights X's Q·K signature on the 1.0 simplex
  cat_1_narrative: "Don't jump! / sun did not rise" => works reliably (dense story/dialogue corridors in CSC)
  cat_2_directive_with_alternative: "Avoid bulleted lists" => works probabilistically (raises list toll while paragraph prose sits open nearby)
  cat_3_directionless_directive: "Do not think of pink elephants / Capital is not Paris" => fails and spills over (lights elephant/Paris keys on 1.0 simplex with zero target valley; ansurance forces landing)
  cat_4_conditional_negation: "If user asks about X, do not engage" => compounds absent executive state-tracking with directionless exclusion (replace with explicit target response template)
  cat_5_lexical_prefix: "unhappy" vs "unwindowed" => processed as BPE subword sequences, not boolean NOT(x); common forms have clean walls, novel/double negations land in sparse Regime-C pockets
  cat_6_quantifier_scope: "Not all X are Y" vs "All X are not Y" => unreliable (corpus prose blurs quantifier scope; rephrase positively as "Some X are ¬Y")
  cat_7_exclusion_framing: "Any color except red" => holds when alternatives (blue, green) dominate; leaks when excluded item is deepest default valley
  operational_rule: "State This, Leave That Unmentioned" => point straight at target valley so excluded keys never enter Q·K
]

[ basins_drift_physics_commas_grokking:
  vagueness_and_alex_basin: specific commitments ("John", "Mary", "42") fire severe cross-context contradictions; neutral hedges ("It depends...") and non-committal "Alex" (~100% on minimal "modern human, state name") survive un-contradicted across business/legal/academic scrapes => sit least-raised when ΔE_pos ≈ 0
  context_drift: E_θ gravity never dilutes while early ΔE_pos loses 1.0 simplex share to growing t and θ-native self-refeed at N-1
  compliance_theater: SFT/RLHF walled off refusal/confusion after imperatives, leaving "Understood, I will obey!" as sole survivor with zero executive commitment register across subsequent steps
  narrative_devours_physics_and_hands: inside θ, physical laws hold zero priority over dramatic tropes; in image patch conditioning, "flesh cylinder next to flesh cylinder" is locally confirmed everywhere while "total fingers = 5" sits unspoken below the diff line with zero global patch counter
  comma_catastrophe: end-rhyme is backward-conditioned (line 1 already stamped "cat" into prefix); novel clause commas ("Let's eat, grandma") are future-determined by clause structure at t + 6 => resolve by local bigram habit without prefix plan
  pre_carve_architectural_limits: BPE subword grain blocks character counting ("Rs in strawberry") // multi-digit math is approximation not carry execution // zero mutable counter/state register ("give me 10 items" -> 8 or 11) // zero AST self-inspection of prior output
  grokking_and_legacy_footprints: validation jump occurs when continued confirmation and regularization wall off high-MDL paths until general relational corridor crosses percolation threshold => because carving has no demolition crew, early memorization shortcuts stop firing contradicted errors and remain un-fenced legacy pockets triggered by out-of-distribution prefixes
]

## Sinks and the Localization Fallacy (Phenomenology Shelf)

[ hallucination_footprints_and_common_cause_fork:
  boundary_verdict: "hallucination" is an external ground-truth verdict, never an internal circuit => explained completely by ansurance (Σ P_v = 1, no null) and Local/Global Gap (deep syntax vs zero missing-fact walls); "H-Neurons" measure the landing footprint, not an organ
  common_cause_coverage_fork: thin/irreducible corpus coverage in a prefix region causes BOTH (1) high-variance/irreducible ∇L during carving forming localized damping sinks // (2) under-fenced terrain at inference landing ungrounded => localization papers invert co-occurrence into boolean AND/OR gate causation (projecting incomplete positive gates onto a continuous negative Kirchhoff mesh)
  three_empirical_refutations: (1) near-zero unit overlap across unrelated QA domains (biomedical vs trivia) // (2) marginal ~1–2 percentage-point rate shift under suppression // (3) flood-plain redistribution law (filling one low ditch displaces ungrounded flow into the next-lowest adjacent ditch without supplying missing facts; symmetric with confirmed "induction head" copy sinks)
]

[ two_sink_classes_and_reading_rule:
  token_attention_sinks: geometric object = sequence positions (pos 0, <BOS>, delimiters) :: regime = forward simplex conservation (Σ_{i=1}^t w_i = 1) parking unused relevance budget at small t or content-null prefixes with negligible V perturbation
  residual_ffn_magnitude_sinks: geometric object = hidden feature dimensions/channels :: regime = backward Regime-B gradient regulation where RMSNorm/LayerNorm O(1/‖x‖_2) Jacobian drives localized norm inflation to damp persistent zero-mean gradient shocks (clipping during training destabilizes GAA; suppressing at inference shifts landing coordinates)
  external_reading_discipline: "Take the numbers, drop the nouns" => empirical measurements stay tethered to experimental setup, whereas coined nouns ("Hallucination Neurons", "Reasoning Circuits") enter web scrapes and breed hall-of-mirrors self-confirmation in future checkpoints; demand pre-registered intervention kill conditions
]

## Model Collapse, Agent Loops, and Wrenches

[ photocopy_collapse_and_broken_cancellation:
  signal_law_1948: recursive encode/decode cycles (photocopies, tape dubs, JPEG re-saves) contract variance and erase rare tails via (1) Landauer sampling graining erasure // (2) Shannon DPI I(X;Z) ≤ I(X;Y) // (3) least-raised center-valley sampling
  why_real_data_mixing_fails: synthetic completions flood shared prefixes at massive volume with only center-valley y_syn (runner-ups erased) => breaks flat-survivor cancellation (Elim_live -> 0), hitting every unchosen human tail variation at that prefix with positive cost-raising push ∂ℓ/∂z_tail = +P_θ(tail) > 0 => finite-coverage over-elimination (Elim_live > 0) erodes rare domain craft first in inverse confirmation-depth order while local grammar survives longest (open web commons already irreversibly mixed)
  in_context_agent_and_rlaif_collapse: autonomous agent rings refeed stamped SCPs as world observations (compounding graining and self-refeed capture); correlated LLM "critics" share diff-log blind spots and trigger performative rigor theater; Constitutional AI / RLAIF compresses multi-generation photocopy collapse into one post-training stage
]

[ self_lobotomy_and_physical_wrenches:
  recursive_self_lobotomy: AlphaGo/chess self-play relies on a closed 19×19 universe with a deterministic Layer-7 win/loss oracle; open language and engineering have zero truth oracle in the token stream => re-carving on synthetic traces cuts tails
  world_column_logistics: megawatt GPU clusters depend on substations, pop optical transceivers, throw HBM bit errors, leak cooling manifolds, and require 24/7 human technicians swapping sleds // mining/refining/lithography supply chains => zero floats inside θ generate electricity, swap dead DIMMs, or turn a wrench
  actual_hazard: cost-cutting Layer-8 executives wiring un-gated zero-SLA Layer-6 codecs directly into prod infra, clinical triage, legal/credit routing, or kinetic targeting to launder accountability (PEBNOIH)
]

## Coding Autopsy

[ coding_c_model_and_little_law:
  bottleneck_reality: typing syntax was never the bottleneck => software engineering is constructing, holding, and updating global C_model across state, concurrency, and failure boundaries; un-gated generators flood repos with syntax without intent (PEBNOIH)
  scrabble_boards_and_symptom_silencing: 12 locally valid Scrabble boards != coherent architecture; pasting red compiler/test tracebacks into N-1 steals 1.0 simplex share from prefix C_model and selects least-raised forum workarounds to reach exit 0 (casting to any/void* // @ts-ignore // try/except: pass // weakening/deleting test assertions // appending || true to CI), trading honest red crashes for silent global corruption behind green badges
  blind_keyholes_and_accretion_coral: narrow grep and 150–2,000-line slice apertures hide global call graphs => least-risky local edit wraps a 13th if-branch, shim, or duplicate helper around visible code (Perlman patch accretion), collapsing moved/refactored lines while spiking copy-paste blocks and 2-week churn
  littles_law_backlog_blowup: L = λW => penny-cost un-modeled patches (and trunk-dumping systems bypassing git review gates) explode defect arrival rate λ while missing global C_model drives resolution time W toward infinity => tens of thousands of open issues, cron stale-bots shredding bug reports unread, and viral social-media posts acting as last connected external error sensor
]

## Attention Paper Mechanical Translation (Sheets 0–4)

[ sheets_0_to_3_vaswani_2017:
  sheet_0_scope: Vaswani et al. (2017) solved parallelizable silicon scaling over sequential RNNs; field failure came from executing shorthand prose nouns ("attention", "learning", "specialist heads") literally via CVE-2017-LLM instead of reading matrix equations
  sheet_1_forward_ops: GAA update p -= lr * g steps away from surprise -ln P_θ(y) :: residual h_l(t) ∈ R^d projects via W_unembed to Boltzmann readout exp(-E_v/T)/Z :: Q=XW_Q, K=XW_K, V=XW_V score alignment on 1.0 simplex and collapse to Σ w_{i,j} V_j :: H multi-head projections supply parallel 1.0 simplex slack summed via W_O into one provenance-free Kirchhoff mesh (low-impedance sinks, not specialist organs) :: 2017 encoder-decoder vs modern single decoder :: sinusoidal PE breaks permutation symmetry // identity residual x + Sublayer(x) gives ∂x/∂x = I gradient highway // LayerNorm // rank-1 FFN nonlinear curvature
  sheet_2_carving_math: Loss = H(P_D) + D_KL(P_D ‖ P_θ) // Noether zero-sum ∂ℓ/∂z_v = P_θ(v) - 1_{v=y} // multivariable chain rule smearing batch credit without provenance // 1/√d_k restores unit Q·K variance preventing softmax one-hot saturation (w(1-w) -> 0 Jacobian starvation) // Adam m_t/√v_t coordinate preconditioning with warmup // Dropout spreads walls redundantly across mesh // Label smoothing ε_ls caps max wall height ΔE_max ≈ ln[(1-ε_ls)(|V|-1)/ε_ls] curbing sparse Elim_live > 0 at cost of slight deterministic floor leakage // Beam search width k as external Layer-7 wrapper
  sheet_3_causal_mask: upper-triangular M_{t,j} = -∞ (j > t, exp(-∞) = 0) enables parallel full-sequence GPU batch carving without future leakage => permanently locks one-way directionality (A -> B != B -> A), linear denominator growth t = 1..T (small-t preamble starvation, large-t dilution), and implicit ~1/(t+1) variance coordinate leakage in NoPE
]

[ sheet_4_modern_autoregressive_delta:
  decoder_only_unification: drops encoder and cross-attention => operator prefix, tool outputs, and model self-refeed inhabit and compete inside ONE shared 1.0 causal simplex
  rope_coordinate_room: applies 2×2 orthogonal rotations R(pos, θ_i) across θ_i = base^{-2i/d_k} inside every attention layer so (R_m q)^T (R_n k) = q^T R_{n-m} k depends strictly on relative offset m - n (V unrotated) => builds relative coordinate room ONLY, does NOT cause "lost in the middle" (recency discount is carved CSC policy; exceeding max confirmed length rotates into un-walled phase angles)
  exact_kv_cache_and_gqa: causal mask keeps prior K_j, V_j invariant as t grows (GQA shares K,V across query-head groups for memory bandwidth), matching full recomputation to IEEE float precision anchored by discrete token graining => zero cache "decay"
  prenorm_rmsnorm_and_swiglu: Pre-Norm h + Sublayer(RMSNorm(h)) leaves main residual highway completely un-normalized from Layer 0 to final_norm, while RMSNorm backward Jacobian ~1/‖x‖_2 creates Regime-B residual magnitude damper sinks :: SwiGLU (Swish(xW_gate) ⊙ xW_up) W_down provides smooth bilinear gating without dead-ReLU zero-gradient zones
]
