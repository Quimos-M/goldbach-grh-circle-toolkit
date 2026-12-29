# ModularHyperbolaBoxKit

Original pure-Mathlib formalization contributed by `Quimos-M` under Apache-2.0.
Initial formalization assisted by OpenAI Codex (GPT); audited, consolidated into a standalone kit, cleaned for static guards, and verified with Antigravity (Gemini).

This module consolidates an elementary modular hyperbola counting pipeline over squarefree moduli `q`:

- Full additive characters on finite commutative rings (`FullChar`, `sum_shift`, `character_unit`).
- Elementary fourth-moment bound for Kloosterman sums over finite fields (`fourth_moment`, `kloosterman_four_le`).
- Chinese-remainder factorization and squarefree modular Kloosterman bound (`modular_product`, `squarefree_modular`).
- L1 and divisor-weighted discrete Fourier bounds for interval indicator waves (`prefix_nonzero`, `weighted_modes`).
- Unscaled and divisibility-scaled modular hyperbola box counts (`rectangle_count`, `scaled_box_estimate`, `sieve_box`).

All declarations depend solely on standard axioms (`propext`, `Classical.choice`, `Quot.sound`) with zero `sorry` or external hypotheses.
See the worked examples in [ModularHyperbolaBoxKitDemo.lean](../../lean/Examples/ModularHyperbolaBoxKitDemo.lean).
