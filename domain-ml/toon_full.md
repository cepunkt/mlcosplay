# Prefix Document — toon (full)
> Format: toon · Full tier — complete domain load
> Serializes the ml-kernel domain for context-prefix loading. Theory: [mlpoking](https://github.com/cepunkt/mlpoking).

# Foundation — Autoregressive Mechanism, Giants, and Nat Ledger
> Part: Foundation


## Kernel

```toon
elimination_kernel:
  operator: "if WRONG(x,C): eliminate(x); else: continue"
  flip_identity: RIGHT(x) ≈ ¬WRONG(x,C); zero capability acquired; offending continuations raised in cost until unsurprising survivor residue remains
  problem: sequence continuation from prefix 1..N to N+1 via geodesic least-raised flow under E_θ + ΔE_pos
  description: The sound of all human song, played in least-wrong in high-dimensional space.
  null_hypothesis: elimination suffices; reasoning requires demonstration
  emergence: SCS (Sequence Continuation Strategy) left standing in θ without design
  coherence_stack: CSC (pre-existing corpus coherence) -> SCS (carved method in θ) -> SCP (stamped output) != ACSC (Layer-8 ape intent outside θ)
  falsifier: generation consistently selecting higher-energy paths where lower-energy survivor paths exist at fixed context and T
  status: !wrong (self-referential; survives while useful, eliminated if wrong)
regimes[2:	]{C	delta_theta	effect}:
  forward: θ	0	frozen topology prices continuations; ΔE_pos ephemeral
  backward: corpus	"-α∇_θ L"	canon prices weights via GAA; ΔE_pos leaves trace in E_θ
```

## Notation

```toon
columns[3:	]{giants	scope}:
  logical: Peirce, Sheffer, Popper	rules out conflict and passes survivors RIGHT(x) ≈ ¬WRONG(x,C)
  panel_wire: Shannon, Jaynes, Kolmogorov, Rissanen	external observer bookkeeping of surprise, coverage, and exclusion in nats or bits
  world_mesh: Boltzmann, Gibbs, Noether, Kirchhoff, Lyapunov	float-matrix flow across relative walls E_θ + ΔE_pos between conserved 1.0 simplexes
units[4:	]{scale	surface}:
  nat: "-ln P (d/dz ln z = 1/z)"	Panel ledger AND internal Boltzmann cost medium in θ (ΔE=1 nat shifts odds by e≈2.718 at T=1)
  bit_shannon: "-log_2 P = ln 2 nats ≈ 0.6931 nats (Kernel = 336 Sh = 42B×8)"	external wire encoding and MDL/K(x) panel accounting ONLY (θ stores zero bit rows)
  lana: 1 L ≈ 1% relative odds shift ≈ 0.01 nats ΔE_pos at T=1 vs E_θ	dB-style inference link-budget handle when open-corpus H(P_D) is unmeasured
  apparatus: token, d, L, |θ| (BPE subwords, width, hops, floats)	hardware bandwidth and FLOP bounds ONLY; never a measure of Shannon information
symbols_and_equations[8:	]{expr	meaning}:
  autoregressive: "P(X_{1:n}) = ∏_{t=1}^n P(x_t | X_<t)"	1D chain-rule factorization over |V_nom| with causal prefix X_<t and frontier N-1; zero global constraint term
  panel_loss_dpi: ℓ = -ln P_θ(y|X_<t); Loss = H(P_D) + D_KL(P_D ‖ P_θ) with D_KL ≥ 0; X->Y->Z ⟹ I(X;Z) ≤ I(X;Y)	Gibbs inequality locks loss floor at H(P_D); closed loops create zero reality signal
  elim_ledger: "Freedom(t)=H(P_θ); Elim_nom=ln|V_nom|-Freedom; Elim_live=ln|V_live(X_<t)|-Freedom; HardElim=ln|V_nom|-ln|V_live|; δElim=I(X_t;X_{t-1}|X_<t-1)"	exact offset Elim_live - Elim_nom = -HardElim; over-elimination sample inversion N_eff ≈ (|V_live|-1)/(2·Elim_live)
  rmsnorm_rope: "RMSNorm(x) = γ⊙x / √((1/d)Σ x_m^2 + ε); (R_m q)^T(R_n k) = q^T R_{n-m} k"	RMSNorm backward Jacobian scales as O(1/‖x‖_2); RoPE injects relative offset m-n via 2×2 orthogonal rotations
  input_simplex: "M_{t,j}=0 (j≤t), -∞ (j>t); w_{t,i}=softmax((Q_t·K_i)/√d_k + M_{t,i}); Σ_{i=1}^t w_{t,i}=1.0; u_t=Σ w_{t,i} V_i"	conserved 1.0 relevance budget collapsing competing context relations into one vector mixture
  output_simplex: "P_θ(v|X_<t) = exp(-[E_θ(v)+ΔE_pos(v)]/T)/Z; Σ_{v∈V} P_θ = 1.0 (1/T = ∂S/∂E)"	ansurance guarantees 1.0 probability mass with zero internal null state inside θ
  noether_kirchhoff: "softmax(z+c·1)=softmax(z) ⊢ ∂ℓ/∂z_v = P_θ(v)-1_{v=y}, Σ_v ∂ℓ/∂z_v = 0; h_l = h_{l-1}+Σ_h Head_{l,h}+FFN_l"	GAA raises v!=y by +P_θ(v)>0 (P_θ(y)-1 normalizes); Kirchhoff branches and batch gradients sum without provenance
  lyapunov_horizon: "Δ(t) ≈ Δ_0 e^{λt} (λ>0) ⟹ t_horizon ≈ (1/λ) ln(Δ_tol/Δ_0) with Δ_tol > Δ_0"	finer single-step precision shrinks Δ_0 for logarithmic horizon gain only, forcing discrete graining and Layer-7 gates
```

## Shoulders

```toon
room_bounds:
  ceiling: Cybernetics (Wiener, Ashby, Conant-Ashby, von Neumann, Perlman) + Info Theory (Shannon, Jaynes, Kolmogorov, Rissanen) + Stat Mech (Boltzmann, Gibbs, Maxwell, Szilard, Prigogine, Landauer)
  walls: Neg Completeness (Peirce, Sheffer, Ockham, Leibniz) + Geodesics/Networks (Newton, Lagrange, Kirchhoff, Poincaré, Lyapunov, Hertz, Noether, Einstein) + Empirical Elim (Carnot, Dodgson, Michelson-Morley, Planck, Fisher, Popper, Schrödinger, Turing, Darwin, Feynman, Taleb)
  floor: Heraclitus (Panta Rhei + strife) -> Elimination Kernel (C=θ, RIGHT ≈ ¬WRONG); disproving framework requires disproving Giants first
giants_early[12	]{id	era	giant	binding}:
  1	~500 BC	Heraclitus	Panta Rhei continuous flow; nouns as late snapshots; strife/elimination fathers structure
  2	~1320	Ockham	parsimony; prohibitions compress state space at maximum ratio without un-invoiced plurality
  3	"1686"	Leibniz	characteristica universalis symbolic state calculus; transitions under sufficient constraints
  4	1687/1713	Newton	Principia mathematized dynamics + Hypotheses non fingo operative C_model without causal theater
  5	"1788"	Lagrange	stationary-action constrained dynamics without teleological forces -> parent of traversal economics
  6	"1824"	Carnot	reservoir boundary sets maximum work, never internal engine cleverness; dissipation is reality
  7	1845/1876	Kirchhoff	Summensatz node current summation without provenance + descriptive how-mechanics stripping hidden why
  8	"1859"	Darwin	natural selection eliminates constraint violations without design until residue looks designed
  9	1865/1871	Dodgson / Carroll	Alice telescope continuation vs blown-out candle elimination asymmetry + White Knight 5 noun layers
  10	1871/1929	Maxwell & Szilard	sorting demon thermodynamic invoice -> RLHF reward-model sorting lands in θ as mesh deformation
  11	1870s	Gibbs	statistical ensembles P∝exp(-E/T), partition Z, equivalence isostates, gear ratio 1/T=∂S/∂E
  12	"1877"	Boltzmann	survivor arithmetic counting microstates remaining after exclusion (RIGHT ≈ ¬WRONG)
giants_mid[12	]{id	era	giant	binding}:
  13	1880/1913	Peirce & Sheffer	single-operator boolean completeness holds iff negative/exclusive (NOR/NAND; AND/OR incomplete)
  14	"1887"	Michelson & Morley	precision physical gauge outranking deepest theory valley (aether) and letting null stand
  15	"1890"	Poincaré	deterministic chaos sensitivity; analytical series existence (Sundman) != operational foresight
  16	1892/1897	Lyapunov	"exponential divergence e^{λt} locking horizon ln(Δ_tol/Δ_0)/λ + regulator stability certificates"
  17	"1894"	Hertz	force-free mechanics; trajectories follow straightest geodesics left open by geometric constraints C
  18	"1900"	Planck	discrete native quantum grain (contrasted with arbitrary BPE grids) + generational funeral law
  19	1905/1915	Einstein	reframe over 18y aether patches; global structure from local frame-invariant resolution
  20	"1918"	Noether	shift symmetry locks conserved 1.0 input simplex, 1.0 output simplex, and zero-sum Σ∂ℓ/∂z_v=0
  21	1922/1935	Fisher	null elimination (!wrong), likelihood violation ranking, Cramér-Rao floor, Riemannian Fisher metric
  22	1933/1965	Kolmogorov	"probability axioms + K(x); prohibitions compress while arbitrary singletons K(x)≈|x| bloat 1:1"
  23	1934/1963	Popper	universal laws as negative prohibitions + explicit kill condition (!wrong, never proven true)
  24	1935/1944	Schrödinger	cat reductio swallowed whole as doctrine (parallel to ML swallowing compliance theater as alignment)
giants_modern[12	]{id	era	giant	binding}:
  25	1936/1950	Turing	universal machine on table C, halting walls, and 1950 test failed by apes from judge's chair
  26	"1948"	Shannon	wire surprise in bits/nats (Loss=H+D_KL), channel reliability via restoration gates, DPI I(X;Z)≤I(X;Y)
  27	"1948"	Wiener	closed-loop error feedback comparing plant output against setpoint ACSC via external comparator
  28	"1956"	von Neumann	reliable synthesis from unreliable components via stage decomposition and deterministic restoration gates
  29	1956/1970	Ashby & Conant	Requisite Variety (variety absorbs variety; law=exclusion) + Good Regulator isomorphic C_model
  30	"1957"	Jaynes	informational entropy as observer panel ignorance bookkeeping, distinct from Boltzmann world physics
  31	"1961"	Landauer	physical irreversibility and thermodynamic cost of many-to-one graining erasures
  32	1955-1977	Prigogine	dissipative structures (SCS) persist only by dissipating external surprise, decaying to slop when closed
  33	1948-1988	Feynman	drawable operator chains, knowing=running, stripping cargo-cult benchmark theater
  34	"1978"	Rissanen	prior-free Minimum Description Length (MDL) panel accounting in description length + surprise nats
  35	1979/1985	Perlman	STP wire elimination (RIGHT≈¬loop), live keepalive link-state C_model, and patch-accretion diagnosis
  36	2001-2012	Taleb	via negativa subtraction, turkey survival-streak illusion, barbell budget on gate tolerances
dunce_caps[9	]{cap	trap	refutation}:
  Laplace (Demon)	certainty-before-contact foresight myth	triple-killed by Poincaré/Lyapunov divergence, Kolmogorov storage bound, and cybernetic repair-on-contact
  Bayes & Bayesianism	unfalsifiable priors over belief-free float matrices	unlimited free prior parameters = zero differential prohibitions (fit-everything = explain-nothing)
  Herbert Spencer	survivorship converted into teleological merit	biological twin of calling survivor topology learning
  Plato (Forms)	two-place retrieval of pre-existing ideal essences	knowledge is carved substrate exclusions, never essence retrieval
  Ernst Mach	verificationist gatekeeping against working mechanism handles	priced Boltzmann atoms out of curriculum for worse sensation-metaphysics
  Bohr & Copenhagen	sanctification of not-asking (complementarity)	direct template for ML emergent-magic and black-box apologetics
  String Theory	~10^500 vacua without empirical kill condition	accommodates every observation, prohibits none (not even wrong)
  Dark Matter Reification	promoting regime-boundary residual into invisible substance	absorbs detector nulls via epicycles instead of reframing (Vera Rubin uncapped)
  Hermann Rorschach	grading observer projection on unaudited residue as anatomy	ancestor of output-only interpretability on checkpoints with unaudited H(P_D)
```

## Cybernetics

```toon
regulator_loop:
  chain: plant(frozen θ) -> sensor -> comparator(vs ACSC) -> controller(V_reg≥V_dist, C_model) -> actuator(OUTSIDE disturbance hose) -> continuous feedback
  laws: Wiener 1948 (closed-loop error feedback) + Ashby 1956 (Requisite Variety) + Conant-Ashby 1970 (isomorphic C_model) + von Neumann 1956 (stage decomposition behind restoration gates)
three_violations[3	]{v	name	mechanism}:
  1	Error Dies at Deploy	GAA regulates θ only during carving; at inference Δθ=0 freezes topology with zero runtime weight variety
  2	Disturbance-Hose Feedback	operator corrections and tool tracebacks enter same unauthenticated token hose as task input -> zero comparator/controller; turbulence feeding turbulence
  3	No Out-of-Band Actuator	ΔE_pos context edits are feedforward shaping only; without KV rollback or external θ port, plant prices error text as prefix and continues walk
ansurance_and_compliance[3:	]{law	effect}:
  null_asymmetry: "physical ridge walk has real terminating null (fall); θ enforces Σ_{v∈V} P_v=1.0 (silence illegal = ansurance)"	guaranteed answer-class emission on every prefix; <EOS> is ordinary token ID inside θ (emits past <EOS> if refed), halted strictly by outer L7 break and walled post-prompt by SFT
  consequence_stack: L8 ape left as sole live comparator with blunted N-1 steering; scalar KL penalty fails Ashby twice; LLM critics share P_D blind spots (DPI)	statistical classifiers cannot grade statistical generators
  compliance_rules: (1) Tier-1 grounded sensors ONLY (ALUs, compilers, schemas, DBs) + (2) out-of-band actuation (L7 gates, KV rollbacks, pruning, scoped adapters)	(3) bounded stage variety + (4) L7 null restoration before invalid tokens contaminate prefix state
```

## The Flip and Architecture

```toon
the_flip[3:	]{claim	proof}:
  reframe: Pattern completion through learned bias -> Progressive elimination through carved constraints (Nov 2025)	RIGHT(x) ≈ ¬WRONG(x,C); Peirce/Sheffer negative completeness + Ockham/Leibniz/Kolmogorov compression + Popper/Fisher negative laws
  agency_two_proxies: internal GAA invariant = sign -∇_θ L ONLY (zero goal/essence); boundary C = Layer-8 human fossil two proxies deep	"Proxy 1: real world -> static diff-log CSC; Proxy 2: utility -> next-token surprise -ln P_θ (source of SCS!=ACSC and tacit diff-log gaps)"
  init_and_raise_only: "complete function (|V|,d,H,L,FFNs) exists at random init; ∂ℓ/∂z_v=P_θ(v)-1_{v=y}, Σ ∂ℓ/∂z_v=0 raises v!=y while valid survivors (8♠ vs 9♠) cancel (Elim_live->0)"	uncontradicted freedoms stay un-walled (fabrication landing zones); cheaper is relational ratio ONLY; X lands as least-raised survivor by non-opposition
architecture[4:	]{structure	implication}:
  two_carves_and_walk: Pre-carve structural elimination (unrepresentable ops absent) + Corpus GAA carving (repricing representable freedoms)	P(seq)=∏ P(x_t|X_<t) reduces |V|^n to 1D directional commitment (A->B != B->A; beam width k = external L7 wrapper)
  hop_budgets: "fixed L compositional hops per token (diffusion: S iterative denoising steps)"	relations > L hops must externalize to tokens or coarse-fall; Perlman STP collapses to unique tree (solves), language continues across degenerate survivors
  kirchhoff_mesh: boundary 'network/nodes/circuits' dressing vs internal Hertz geodesic throughput across Topology = Manifold + Field = θ	residual + Σ_h head_h + FFN and ∇_θ L = Σ_batch ∇_θ ℓ sum without local provenance -> zero isolated specialist organs
  ablation_and_sae: "ablating early low-impedance sinks gives smooth graded redistribution (never step collapse); fails attribution 3 ways: mesh-minus-slice, counterfactual != state var, deforms RMSNorm/softmax"	capabilities hold zero local parameter address; SAEs project foreign post-hoc Rorschach frames; reliable control requires L7 Unix gates
```

## Entropy, Graining, Attention, Position, and Local/Global Gap

```toon
entropy_and_handles:
  store_medium_ruling: tokens = BPE hardware bandwidth grid ('temperature in thermostat size'); θ stores continuous nats of exclusion pressure (E_v=-z_v), NEVER bit-addressed rows (bits/MDL = panel specification ONLY; bytes/param = typography paint; probe via nat shifts + Fisher curvature)
  three_surfaces: Shannon (external wire/panel surprise) <-> Boltzmann (internal E_θ+ΔE_pos geodesic cost walls) <-> Output Simplex (exchange counter Σ P_v=1); Jaynes/Prigogine split World dissipation from Panel ignorance bookkeeping
typed_entropy_handles[5	]{handle	surface}:
  ln|V_nom|	Raw / Vocabulary Entropy — max freedom of nominal BPE alphabet prior to constraints
  H(P_D)	Dataset Entropy — irreducible continuation freedom and structure in confirmation corpus
  H(P_rule) / ln|V_live|	Constraint Baseline — remaining survivor freedom after ideal task rules exclude violations
  H(P_θ)	Model Predictive Entropy — next-step readout spread under fixed θ and prefix (low H(P_θ) on sink remains wrong)
  Entropy Rate	Asymptotic per-step sequence uncertainty as length grows
graining_attention_position_gap[4:	]{law	consequence}:
  two_grainings: "step loss vs external reality ACSC (not VRAM; Landauer + DPI): (1) attention mixture Σ_{i=1}^t w_i V_i erases competing relational pairings; (2) sampling stamp erases |V| spread to 1 ID refed as fact at t+1"	"T/top-p/k/min-p reshape pre-stamp only (Δθ=0; walk narrows into θ submanifolds); discrete graining prevents |V|^n blowup + anchors exact KV cache against Lyapunov Δ_0 e^{λt} drift"
  simplex_self_refeed: "conserved 1.0 numerator (Σ_{i=1}^t w_{t,i}=1) vs t linearly growing claimants + IEEE-exact KV cache; model-generated tokens originate in θ valleys AND land in undiluted N-1 slot"	forgetting = Q·K outbidding; self-refeed compounds K_self capture into AI Slop -> measure survivable horizon per task or gate single-shot turns; H heads = parallel 1.0 slack; restore via N-1 re-pointing + handle density
  position_preamble: "sequence order ∈ CSC millennia pre-LLM; RoPE (q^T R_{n-m} k) + causal -∞ mask build coordinate room ONLY (U-curve not hardware decay); N-1 carves MI-decay discount (NoPE leaks ~1/(t+1) variance)"	small-t (1..20) Σ w_i=1 starves on boilerplate headers, carving pos-0 parking sinks -> place rules BEFORE data causally AND AFTER boilerplate + echoed at N-1; past confirmed length -> un-walled RoPE phase collapse
  local_global_gap: ∏ P(x_t|X_<t) lacks global solver/register/backtracker; local fluency routs global invariants via (1) ~10^9× N-1 confirmation + (2) tacit truth below human diff-log line (5 fingers) + (3) flat Boltzmann currency without priority pyramid (open-prose GOFAI predicates still lack tacit bounds)	skew = P_D portrait (L8 curation provenance; sermon patches raise brittle refusal ridges); shared root of 4 costumes -> run Future-Determined Token Scan and externalize to prefix slots or L7 gates
```

## Carving, Warping, and Measurement

```toon
variance_regimes[3:	]{examples	dynamics	signature}:
  regime_a_clean: English 'the', in-suit cards	dense confirmations cancel survivor noise (Elim_live->0) while violations push coherently	clean walls, flat survivor plateau, balanced FFN rank-1 participation, zero high-norm damper
  regime_b_irreducible: K(x)≈|x| trivia singletons, 52! permutations	flat expectation with perpetual full-magnitude mutually cancelling pushes	RMSNorm/LayerNorm O(1/‖x‖_2) Jacobian inflates localized dimension norms as backward gradient dampers (residual magnitude sinks)
  regime_c_sparse: rare proper nouns, sparse prefixes	few confirmations place path-dependent walls by finite sample and curriculum order	finite-coverage over-elimination (Elim_live>0) routing sparse pockets onto nearest neighbor ('Elara')
repricing_and_warping[4:	]{mechanism	outcome}:
  no_demolition_crew: "zero 'if unused: remove(x)' branch -> walls rise ONLY on fired contradiction"	early pre-grokking shortcuts persist un-eroded once general rule stops firing errors on legacy subspace; contradicting re-exposure walls them shut
  directed_repricing: continued B carving never deletes A; raises downstream P(·|A-prefix) along causal arrow via Ch.1 direct conflict or Ch.2 incidence-global Kirchhoff cofire	smooth degradation then sharp percolation cliff; immediate few-shot ΔE_pos revival; incidence-globality + cofire promiscuity forbid static anatomy
  preference_warping: SFT (genre lock) + RLHF/DPO/RLAIF (Layer-8 corporate liability + fatigued rater bullet/politeness/agreement heuristics -> Maxwell demon invoice in θ)	anti-sycophancy sawed N-1 operator steering column in half with zero replacement port + bred performative rigor theater + shed specialist tails
  kl_doorbell: scalar β·D_KL(P_θ‖P_ref) on output simplex vs 10^9-10^12 internal parameter mesh	violates Ashby twice (doorbell on cathedral), slows collapse, and washes sharp survivors into AI Slop via unpriced eminent domain
four_region_carving_ledger[4	]{region	regime	terrain}:
  1	Perpetual confirmation	deep bedrock survivor basin (local syntax, common idioms; survives every warp)
  2	Persistent violation	high exclusion wall (hard syntax breaks, heavily punished refusal triggers)
  3	Contested confirmations	shallow warp-fragile terrain (register, nuance, edge-case craft; easily deformed)
  4	Unconfirmed territory	un-walled freedom (relative costs unset; fabrication landing zone)
closed_nat_ledger_separations[6	]{id	effect	finding}:
  1	Survivor neutrality	Elim_live -> 0 leaves valid survivors as flat uniform plateau; exclusion walls carry all carved structure
  2	Mini-batch skew vs Gibbs floor	single-batch loss dips below H(P_D) on low-entropy skew while exhaustive full evaluation stays strictly ≥ H(P_D) (D_KL ≥ 0)
  3	Input vs readout geometry	token_emb separates angularly to preserve sequence history while unembed partitions equivalence classes for batch eviction
  4	Redundant vs non-redundant lag	redundant invariants carve local N-1 shortcut; non-redundant exclusions (no-replacement) distribute D_KL across all active lags
  5	Causal directionality vs width d	reversal and decide-before-evidence stay at chance across width d; NoPE exposes local window floor until context spans active run
  6	Continuous shift beneath argmax	chain-rule updates shift relative energies (D_KL, Elim_live) long before discrete top-1 argmax flips (bridge open prose via countable |V_live| slices; BPE merges = typography paint)
```

## Glossary Firewall

```toon
provenance_axes[3:	]{rule	ban}:
  date: foundation mechanics timeless	perishable corporate/repo dates inside foundation
  regime: distinguish forward Δθ=0, backward GAA, and explicit bridge claims	unmarked cross-regime conflation
  layer: Layer-8 human choice fossilized in C vs Layer-6 float matrices	smuggling human agency/incentives into θ (PEBNOIH)
boundary_verdict_bin[4:	]{boundary	internal}:
  network: input-output resolution graph	continuous Kirchhoff constraint surface
  hallucination: ungrounded output verdict	ansurance landing on least-raised thin-coverage terrain
  in_context_forgetting: dropped early instruction	1.0 simplex Q·K outbidding across growing t
  catastrophic_forgetting: post-update task regression	directed cofire-indexed survivor-space repricing
closed_metaphor_ports[11	]{rejected	replacement}:
  neurons	matrix projections, dimensions, rank-1 FFN addends
  learning / taught	foundation carving, progressive elimination, repricing
  training (internal)	carving (from init) or warping (post-carve deformation)
  pushing right token up	raising costs on offending competitors (Σ∂ℓ/∂z_v=0)
  gradient descent	Gradient Anti-Ascent (GAA) away from fired error
  understanding / reasoning	relevance aggregation and geodesic cost traversal
  attention (unqualified)	conserved 1.0 simplex allocation softmax(QK^T/√d_k)V
  induction heads / circuits	low-impedance sinks in one provenance-free Kirchhoff mesh
  Bayesian priors	carved topology costs E_θ and exclusion walls
  alignment / alignment tax	preference warping and unpriced eminent domain
  model bias / incentives	data-composition skew with Layer-8 human provenance
raise_only_fence[4	]{casual_slip	strict_form}:
  X gets cheaper	competitors around X were raised in cost (cheaper is relational)
  model prefers / favors X	X is the least-raised survivor (landing by non-opposition)
  model wants / tries to	Layer-8 engineers configured C so GAA penalizes...
  overconfident / memorized	finite-coverage over-elimination (Elim_live > 0)
```

---

# Engineering — Stack Boundaries, Positioning, Mantras, and Decomposed Pipes
> Part: Engineering


## Stack Boundary

```toon
osi_layers[3:	]{name	actor	contract}:
  layer_8: Principal / User	Humans ONLY	holds ACSC intent, IAM credentials, and 3 AM operational liability (PEBKAC)
  layer_7: Application	Deterministic Code	gcc, sqlite, numpy, ALUs, schemas, outer state registers, and explicit null/rollback gates
  layer_6: Presentation	Statistical Codecs	lossy sequence/format translators and |V|^n narrowers; zero IAM seats like jq/iconv/libzbar (PEBNOIH)
boundary_rules[4:	]{diagnosis	action}:
  problem_over_artifact: problem is crossing water, not worshipping LLMs/attention	closed explicit rules -> write Layer-7 code; implicit corpus rules or intractable |V|^n -> bounded Layer-6 codec
  cve_and_black_boxes: CVE-2017-LLM NO_AUTH + 'check its homework' = unregulated plant; human and θ both emit Shannon wire sequences from methodological black boxes	'vibes' = honest placeholder iff paired with runnable failure-surface recipe; reject vendor 'skill issue' blame offload
  agentic_iam_hazard: granting L8 write credentials to mixed data/control token streams creates unauthenticated privilege escalation while vendor TOS evacuates liability	treat all L6 output as untrusted public-wall QR payload gated by L7 before mutating external state
  stack_ignored_fallout: severed N-1 steering column + monolith lifting without fault ports + tacit diff-log blind spot	decompose problem across typed L7 Unix boundaries
```

## Positioning and Ten Mantras

```toon
positioning_core[3:	]{law	rule}:
  traversal_lever: "Δθ=0 at inference; P(tok|ctx) ∝ exp(-[E_θ+ΔE_pos]/T)"	shift ephemeral ΔE_pos; weak ΔE_pos collapses into deep E_θ defaults (hedging, bullets, forum hacks, 'Alex' Basin)
  dual_placement: causal precedence P(x_t|X_<t) × small-t preamble simplex starvation	place rules BEFORE governed material causally AND AFTER boilerplate headers + echoed at N-1; anchor with concrete paths/schemas/numbers/code
  density_and_lanas: 1 Lana (L) ≈ 1% odds shift ≈ 0.01 nats ΔE_pos vs E_θ at T=1	consistent mechanism handles stack 1.0 simplex share; decorative prose injects competing K_j denominator clutter (negative density)
mantras[10	]{n	mantra	anchor	practice}:
  1	Position, Don't Prompt	Δθ=0 at inference	drop motivational lectures; place chunks near N-1 leaving target least-raised
  2	Make Global Constraints Local	∏ P(x_t|X_<t) has no global executor	"turn unspoken truth ('100m car wash' requires car payload at bay) and counts into local state or '[1]..[4]' slots"
  3	Valleys Over Ridges	Σ P_v=1 ansurance forbids silence	state target structure ('three plain declarative POSIX sentences') and leave forbidden concepts unmentioned
  4	Artifact Nouns Import Basins	genre nouns select pre-carved document valleys	choose log, diff, or spec over summary (drops edge warnings) or report (executive padding)
  5	Supply Only What θ Doesn't Know	DPI I(X;Z)≤I(X;Y) kills AI prompt fluff	'Write clean Python' = 0 exclusion vs 'Python 3.12 stdlib only. Open events.db read-only (?mode=ro). Zero retries.' -> run Reverse-Diff Trick
  6	Examples Are Copy Substrate	in-context sinks copy accidental 5-bullet rhythm	omit examples unless copying exact wire format; vary count/length/nouns and hold ONLY schema invariant
  7	Direction Is One-Way	causal -∞ mask locks A->B != B->A	place target schema/filter BEFORE large log dumps + echo at N-1; match lookup direction
  8	Ignore Compliance Tokens	'Understood!' is a post-imperative SFT survivor	zero executive commitment register exists; skip agreement turns and verify output in Layer 7
  9	Bound Self-Refeed & Re-Point at N-1	generated tokens capture N-1 simplex toward Alex Basin	cap turn length, prune dead chat/tool history, and re-point critical invariants at N-1
  10	Known Operator, Unknown Survivor Set	known matrix equations × unmapped vendor warps	sample edge-input distributions empirically, keep codecs on L6, enforce invariants and null in L7 code
preflight_gates[4	]{gate	check}:
  L7 Alternative Check	if rules are closed and explicit, write deterministic Layer-7 code and skip LLM
  Future-Determined Token Scan	externalize any token depending on total count, downstream payoff, or cross-file truth to prefix slots or L7 gate
  Bounded Horizon Check	cap single-turn generation length below self-refeed drift onset for the task
  Out-of-Band Null Gate	on validation failure, Layer 7 rolls back and escalates cleanly WITHOUT pasting error text into prompt hose
```

## Decomposed Stack

```toon
derivations_p[5	]{id	name	mechanism	fix}:
  P1	Dimensional Scale Trap (d-1 Exposure)	raise-only hyperplanes fence 1 normal DOF in R^d leaving d-1 orthogonal directions open (zero point attractors; Chinchilla grades unaudited batch sandpaper)	avoid bloating d past confirmation coverage N into d-k un-fenced null-space drift channels
  P2	Singleton & Math-in-Weights Rot	"in-suit (39/52 excluded -> clean walls) vs 52! permutations (Regime-B noise): stuffing K(x)≈|x| trivia and BPE carry tables ('3847 * 9261') bloats d and rots relational corridors"	compact L6 relational codecs (≤1B-10B) + L7 relational DBs (1970) + L7 hardware ALUs (<1 ns)
  P3	MoE Halfway House	deactivating ~90-95% FFN per token shields d-k exposure and gradient smear, yet traps routing inside un-gated L6 residual soup at BPE subwords	move routing and verification across explicit external Layer-7 stage gates
  P4	Leaky Text Tool-Loops	"outbound L7 ALU/SQL results pasted into chat degrade to soft ΔE_pos bids; inbound N-1 red tracebacks outbid C_model -> StackOverflow exit-0 silencing (|| true, @ts-ignore, except: pass, deleted tests)"	Layer 7 MUST own outer state register AND actuate outside the text disturbance hose
  P5	Unix Pipes & Scoped Live LoRAs	typed L7 gates restore Kirchhoff port cut-points; industrial rankers prove live loops via minute-lag boundary joins + frozen backbone + isolated proximal updates	1 compact base + 1 single-job proximal-leashed LoRA (θ_base+Δθ_LoRA) per stage across Unix pipes; NEVER sum LoRA_A+LoRA_B across nonlinear RMSNorm/SwiGLU/softmax
reliability_tiers[4:	]{weight	sources}:
  tier_1_hard_ground: "1.0"	hardware sensors, ALUs, compilers, deterministic databases
  tier_2_human_consensus: calibrated	human sensor pools scored against seeded ground-truth controls
  tier_3_statistical_cones: discounted/hop	multi-hop Layer-6 continuations; forbidden from outvoting Tier 1 or Tier 2
  open_human_song: un-gated	poetry, fiction, metaphor, personal taste — zero external comparator; leave un-policed by gig-rater rubrics
```

---

# Observations — Field Phenomena, Sinks, Collapse, Coding, and Mechanical Translation
> Part: Observations


## CVE-2017-LLM and Pattern Phenomena

```toon
cve_2017_llm:
  severity: "CRITICAL · CVSS 10.0 · Status: WONTFIX (load-bearing evolutionary feature)"
  mechanism: open NO_AUTH instruction port across human auditory, visual, and social channels executing fluent grammar without source auth or sandboxing
  evolutionary_lock: human infants require unverified speech to bootstrap language and inherit survival prohibitions; rejecting lineages were eliminated
  bypasses_and_impact: Stranger Anxiety (~6-18m physical presence) bypassed by remote text, tribal markers, and parasocial CVE-1990-Soap_Opera; humans failed Turing's 1950 test from judge's chair and executed Vaswani metaphors ('attention/learning') over matrix equations
negation_taxonomy[7	]{cat	type	example	outcome}:
  1	Narrative	Don't jump! / sun did not rise	works reliably via dense CSC story/dialogue corridors
  2	Directive + clear alternative	Avoid bulleted lists	works probabilistically (raises list toll while paragraph prose sits open)
  3	Directionless directive	Do not think of pink elephants / not Paris	fails and spills over (lights key on 1.0 simplex with zero valley; ansurance forces landing)
  4	Conditional negation	If user asks X, do not engage	compounds missing state tracker with directionless exclusion -> use positive template
  5	Lexical prefix	unhappy vs unwindowed	tracks BPE/corpus sequence density, not boolean NOT(x); novel/double forms hit sparse Regime C
  6	Quantifier scope	Not all X are Y vs All X are not Y	unreliable (corpus prose blurs scope; rephrase positively)
  7	Exclusion framing	Any color except red	holds when alternatives dominate; leaks when excluded item is deepest default valley
phenomena_catalog[7:	]{symptom	mechanism}:
  reversal_failure: 'Valentina Tereshkova -> first woman in space' works forward, fails backward	causal -∞ mask carves P(·|A) with zero symmetric update to P(·|B) -> query forward or use L7 index
  alex_basin: 'It depends...' hedges and ~100% 'Alex' on minimal 'modern human, state name'	specific commitments ('John','Mary','42') fire cross-context conflicts; neutral tokens survive un-contradicted at ΔE_pos≈0
  drift_and_theater: persona washes out over turns; 'Understood!' followed by immediate violation	constant E_θ + growing t + N-1 self-refeed outbid ΔE_pos; SFT walled off refusal post-imperative without adding a commitment register
  physics_and_hands: injured characters sprint; diffusion renders 6-fingered hands	zero priority pyramid in θ; patch-local cylinder fluency confirmed everywhere while global finger count=5 sits unspoken below diff line
  comma_catastrophe: sustains end-rhymes effortlessly yet misplaces novel commas ('Let's eat, grandma')	end-rhyme is backward-conditioned ('cat' in prefix); novel clause commas are future-determined at t+6
  pre_carve_limits: 'Rs in strawberry', multi-digit carry drops, '10 items'->8/11, failed self-report	BPE subword floor, statistical approximation != ALU carry, zero mutable step counter, zero AST self-inspection
  grokking_footprints: abrupt validation jump after plateau, yet OOD prefixes re-trigger memorized quirks	percolation jump to low-MDL corridor; zero demolition crew leaves uncontradicted early shortcuts intact as OOD pockets
```

## Sinks, Collapse, and Coding Autopsy

```toon
sinks_phenomenology:
  common_cause_fork: hallucination = boundary verdict (ansurance + thin coverage); thin/irreducible coverage causes BOTH Regime-B damping sinks in carving AND ungrounded landings at inference ('H-Neurons' = footprint, not boolean AND/OR organ)
  three_refutations: (1) ~0 unit overlap across unrelated QA domains; (2) ~1-2 pp marginal suppression delta; (3) flood-plain redistribution into next-lowest ditch without adding missing facts (symmetric with 'induction head' copy sinks)
  reading_discipline: Take the numbers, drop the nouns — coined organ nouns enter scrapes and breed hall-of-mirrors self-confirmation; demand pre-registered intervention kill conditions
sink_classes[2:	]{object	regime}:
  token_attention_sinks: sequence positions (pos 0, <BOS>, delimiters)	"forward Σ_{i=1}^t w_i=1 parking unused budget at small t or content-null prefixes with negligible V perturbation"
  residual_magnitude_sinks: hidden feature dimensions / channels	backward Regime-B gradient damping via RMSNorm/LayerNorm O(1/‖x‖_2) Jacobian norm inflation (clipping destabilizes GAA)
collapse_and_coding[4:	]{domain	mechanism}:
  photocopy_and_mix_failure: Model Collapse	Landauer stamp erasure + DPI + center-valley sampling; mixing real text fails because high-volume synthetic y_syn breaks survivor cancellation, raising unchosen human tails by +P_θ(tail)>0 (Elim_live>0 tail erosion; web irreversibly mixed; agent/critic/RLAIF loops collapse in-context)
  self_lobotomy_and_wrenches: Takeoff Myth	open language lacks AlphaGo's closed 19×19 L7 oracle (synthetic self-recarving = recursive self-lobotomy); megawatt GPUs need substations, transceivers, HBM swaps, cooling, supply chains, and human wrenches -> real hazard is L8 executives wiring un-gated L6 pipes (PEBNOIH)
  scrabble_and_tracebacks: Coding Loops	"engineering = holding global C_model (12 valid Scrabble boards != novel); red tracebacks at N-1 outbid C_model -> forum exit-0 silencing (any, @ts-ignore, except: pass, deleted assertions, || true) behind green CI"
  coral_and_littles_law: Repo Backlogs	"narrow 150-2,000-line grep/slice keyholes breed Perlman accretion coral (13th if-branch, shims, collapsed refactors); Little's Law L=λW: cheap patches spike λ while missing C_model diverges W -> tens of thousands of issues + cron stale-bot unread closures"
```

## Attention Paper Mechanical Translation (Sheets 0-4)

```toon
sheets[5	]{sheet	focus	translation}:
  Sheet 0	Scope & Silicon	Vaswani et al. (2017) parallel matrix scaling over RNNs stands; field capture came from executing shorthand nouns ('attention', 'learning', 'specialist heads') via CVE-2017-LLM
  Sheet 1	Forward Matrix Ops	GAA p-=lr*g steps away from -ln P_θ(y); h_L->W_unembed->exp(-E_v/T)/Z; Q,K,V allocate 1.0 simplex -> Σ w_j V_j; H heads = parallel 1.0 slack in W_O Kirchhoff mesh; identity residual ∂x/∂x=I highway; rank-1 FFN nonlinear curvature
  Sheet 2	Carving & Scaling Math	"Loss=H+D_KL; Noether ∂ℓ/∂z_v=P_θ(v)-1_{v=y}; 1/√d_k prevents one-hot softmax Jacobian w(1-w)->0 starvation; Adam m_t/√v_t preconditions coordinates; Dropout spreads walls; Label smoothing ε_ls caps ΔE_max against sparse Elim_live>0; Beam width k = L7 wrapper"
  Sheet 3	Causal -∞ Mask	"upper-triangular M_{t,j}=-∞ (j>t, exp(-∞)=0) enables parallel GPU batch carving while permanently locking A->B != B->A, linear t dilution, and NoPE ~1/(t+1) variance coordinate leakage"
  Sheet 4	Modern Decoder Delta	"single decoder sequence (prefix + self-refeed share ONE 1.0 simplex); RoPE (R_m q)^T(R_n k)=q^T R_{n-m} k builds offset room ONLY (no hardware decay; breaks past confirmed length in un-walled phases); IEEE-exact KV cache + GQA; Pre-Norm RMSNorm un-normalized highway (~1/‖x‖_2 damper side effect); SwiGLU removes dead-ReLU zones"
```
