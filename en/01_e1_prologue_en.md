# Act One · Prologue: The November Event — Mathematicians, Claude, and Lean's Multi-Kernel Verification (pending)

In November 2026, news landed in the mathematics and AI communities at once: there is a machine-checked Lean proof of the Riemann Hypothesis. More precisely, a formal proof of the Generalized Riemann Hypothesis (GRH, for all Dirichlet L-functions), carried out by the mathematician Levent Alpöge together with Claude (an AI) — the project's own opening line reads: "The proof is Levent Alpöge's, with Claude."

Why should it be taken seriously? Not because of a claim, but because of three layers of machine-checkable readings:

1. **Kernel replay**: every source file compiles under a pinned Lean v4.35.0 and a specified Mathlib revision, with no `sorry` placeholders, and was replayed file by file through Lean's own kernel;
2. **Axiom audit**: the five main theorems depend only on Lean's three standard axioms (propext, Classical.choice, Quot.sound), which can be listed on the spot with PrintAxioms;
3. **Independent re-check**: the project ships a Challenge.lean (the five theorems restated with `sorry` in place of proofs) and a Comparator configuration, so Lean's official Comparator checks the proofs against the main files once more — one more independent gate.

The interface with the existing mathematical library is explicit: Statements.lean states the theorems in Mathlib's language, and RiemannZetaZerosOnLine is a second named proposition sitting alongside Mathlib's RiemannHypothesis — definitionally equal to it. This is not a new conjecture off to the side; it is the existing conjecture put into a machine-checkable form. The paper preprint is arXiv:2612.13303.

For scale: the compact edition runs to about 76,000 lines of code, and there is a readable edition of about 300,000 lines.

**The boundary that must be stated**: all of the above is only the checking reading that "Lean's kernel accepted the proof" — it does not mean the mathematical community has accepted it. The README carries no record of peer review or Clay Institute review [not reviewed by the Clay Mathematics Institute]; every output in this series is at the checking / recomputation / restatement level (pending) and claims no original mathematics. The three-state separating clause (pending) — translation archived ≠ her acceptance review (pending) ≠ acceptance by the mathematical community — travels with every piece from here on.
