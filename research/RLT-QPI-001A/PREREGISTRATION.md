# RLT-QPI-001A — Phase-calibrated quantum state projection

Registered: 2026-12-29 (America/Denver). Status: REGISTERED / NOT_RUN. Scope approved by Dan Hawkley in conversation; this is the versioned protocol, not acceptance of results. No experiments, builds, proof runs, or author contacts performed.

## Source and question
Sachin Vaidya, Lakshya Priyadarshi, Aswanth Krishnan, Nagendra Nagaraja, *Phase-Calibrated Ancilla Interference for Quantum State Projection*, [arXiv:2612.40595v2](https://arxiv.org/abs/2612.40595v2), revised 2026-12-27. Primary PDF inspected in source intake. Related SDK baseline: qpiai/quantum-sdk (RLT fork thinkthoughts/quantum-sdk), commit `366788bb0c632aa85b0d943ada64fc403b55a759` (0.9.0). No paper-specific SDK implementation confirmed. Pin the PDF SHA-256 and exact theorem/equation citations at S0 before any build or experiment.

Question: do the stated ideal-model projection and postselection relationships follow from the specified circuits, with exact assumptions visible? Distinguish symbolic identity, proof-checker replay, implementation correspondence, and physical evidence. No hardware, clinical, or speedup claim.

## Frozen initial obligations
P1. With normalized reference phi and input psi, alpha = <phi,psi>, the complement psi - alpha phi is orthogonal to phi; its squared norm is 1-|alpha|^2.
P2. Complementary projective filter realizes the unnormalized complement and has ideal success probability 1-|alpha|^2. Normalized output requires strictly positive success probability.
P3. Under the paper's correctly calibrated branch weights and phase, the interference circuit's successful branch is proportional to the same complement; derive and check its distinct success factor rather than assuming equality with P2.
P4. Both calibration observables must be derived from their circuit measurement law; phase ambiguity and zero-overlap boundary must be explicit. No inference of exact calibration from finite samples.
P5. Comparison of protocol resources is source- and model-specific; do not claim universal superiority. Ideal identities do not establish noisy/hardware behavior.

## Stages and gates
- S0 source lock: exact v2 PDF bytes/hash; extract source equations and assumptions, register correspondence table before experiment/proof. Resolve any ambiguity by amendment (prior to dependent runs). Record source SDK pin, license, dependencies, environment. Identify paper-specific code if any; absence is not failure.
- S1 independent exact reference and bounded controls: use complex rational arithmetic (or exact symbolic algebra), dimensions 2 and 4; reference basis vectors and normalized superpositions built from 3/5,4/5 coefficients with phases 1,-1,i,-i, and all placements in those dimensions. Test overlap zero, unit overlap, non-real overlap, and nonzero projection. Compare unnormalized vectors and squared norms; no dividing by zero, no ignoring global phase except normalized ray equivalence. Fixed near-degenerate rational cases use coefficients 20/101,99/101 in both orders. For general complex reference states apply exact unitary changes of basis (signed permutations and two-coordinate rotations with coefficients 3/5 and 4/5). Enumerate and seal complete case manifest before running.
- S2 mechanize P1–P4 in Lean 4, with finite-dimensional complex inner product and explicit preparation/branch assumptions; P5 documentary only. Proof obligations for nonzero denominators and zero probability are mandatory. Source correspondence reviewed separately; a theorem with a convenient surrogate premise is not a circuit proof.
- S3 independent replay using native Lean and genuine pinned OxiLean and Nanoda through RLT-RV where supported. Record backend versions, dependencies, theorem-level axioms, exact statements and discrepancies. Refuse sorry, new unapproved axioms, or counterfeit checker verdicts. Unavailable backend is BLOCKED, not PASS.
- S4 optional SDK replay: independent reference against local statevector/density-matrix semantics at the frozen SDK pin; no credentials, cloud submissions, or authentication bypass. README says local execution requires authentication; if unavailable record BLOCKED. Floating checks only here, absolute tolerance 1e-10 for norm/probability and phase-insensitive normalized ray comparison; source-to-implementation correspondence mandatory. No claim this SDK implements the paper unless verified.
- S5 independent acceptance: developer evidence sealed; clean VPS replay by a separate operator against sealed artifacts. No author endorsement implied. All commands, hashes, logs, case outcomes and deviations retained.

## Negative controls registered before execution
Conjugate alpha incorrectly; flip cancellation sign; perturb calibrated phase by pi/2; exchange branch weights; drop normalization; attempt normalization at |alpha|=1; change reference to a distinct vector; falsify a success probability; alter a theorem statement; inject an unapproved axiom; replace checker with unconditional success. Expected: relevant analytical, case, correspondence, or checker-integrity gate refuses each. Use witness with nonzero overlap and residual when needed. Record individual controls and witnesses; an insensitive test is FAIL, not dropped.

## Verdict and limits
PASS only for a named obligation whose required controls, source correspondence, and evidence replay pass; otherwise FAIL/BLOCKED/NOT_RUN as appropriate. Report proof, bounded model, SDK and independent acceptance separately. Any protocol changes require dated amendments before relevant stages. AI-assisted protocol authoring disclosed; independent operator and backend independence must be documented. No execution authorized by this registration alone; stop for review.
