# Smaller explicit constant for the Lean effective abc theorem

This is a patch to [openai/math](https://github.com/openai/math). It shrinks the explicit cutoff in the Lean effective abc theorem. Lean still accepts the patched proof, along with every development that depends on the changed files.

## Upstream

- Repository: https://github.com/openai/math, licensed under Apache 2.0 (see `LICENSE`)
- Commit: `0a7d702ba75db81ba09de7600adeefcd637588c1` ("Merge pull request #8 from openai/codex/update-12-12", 2026-12-12)
- Lean: `leanprover/lean4:v4.34.1`
- Mathlib: `d13f23b723b8a846827a245b89c10fc7d3f11612`
- Batteries: `f2effa3d803fda822b1f97b806c47cf2adfbcbc2`

The toolchain and `lake-manifest.json` are unchanged from upstream.

## Main result

The patch changes `OAI/NumberTheory/ABC/Effective/Statement.lean` as follows:

| | upstream | patched |
|---|---|---|
| `wittLength η` (W) | 2^⌈64000/η⌉ | 2^⌈5800/η⌉ |
| `digitCount η` (k) | 2^(W^50) | 2^(W^95) |
| `heightThreshold η` | 2^(k^3) | 2^k |
| `cutoff δ` | 3^heightThreshold(η(δ)) | same form |

This takes log₂ log₂ log₂ log₃ of the cutoff from about 50·64000/η ≈ 3.2·10⁶/η down to 95·⌈5800/η⌉ ≈ 5.5·10⁵/η.
The constant is still tower-sized: a tower of four exponentials.

## What changes

Only constants change, together with the short proofs that depend on them. The structure of the proof is untouched.

- **Effective parameters** (`Effective/Params.lean`):
  - `k_lo` goes from exp(s^300) to exp(s^93).
  - `X_lo` goes from exp(k^10000) to exp(k^7).
  - The chosen k goes from 2^(s^301) to 2^(s^94).
- **Shared scale** (`ABC/Scale.lean`): B goes from S^200 to S^81, β from S^-10 to S^-9, κ from S^11 to S^10, and `cmask` from S^20 to S^15.
- **Cost scene** (`ABC/Cost/Scene.lean`): the gap g goes from S^20 to S^15 and the offset t from S^-40 to S^-30. The reference level becomes n·S^21 (was n·S^120). The saving becomes n·S^66 (was n·S^180).
- **Transport scales.** Upstream, start is about S^196 and the hub lies in [S^214, about 2·S^214]. Patched:
  - ABC rational route: start 100·S^77, hub in [128·S^92, 256·S^92]
  - ABC effective route: start 512·s^77, hub in [128·s^92, 256·s^92]
  - EffectiveVojta: start 1000·S^77, hub in [128·S^92, 256·S^92]
  - Vojta: start S^77, hub in [8·S^92, 9·S^92]
- **The β ≥ 0 proofs.** β = S^-9 is an odd power, so `positivity` can no longer prove β ≥ 0. Three proofs now use `one_div_nonneg.mpr (pow_nonneg (le_trans (by norm_num) σ.hS) _)` instead.
- **The algorithm.** `threshold p q`, `primrec_threshold`, `threshold_eq` and `OptimalMultiplier` are updated to use 5800 and 95.

## Applying the patch

    git clone https://github.com/openai/math.git && cd math
    git checkout 0a7d702ba75db81ba09de7600adeefcd637588c1
    git apply /path/to/abc-constant.patch

## Builds run

All builds were run from `lean/` after applying the patch:

    for d in ABC EffectiveVojta Vojta; do
      (cd OAI/NumberTheory/$d && find . -name "*.lean" | sed "s|^\./||; s|\.lean$||; s|/|.|g; s|^|OAI.NumberTheory.$d.|") | xargs lake build
    done

| target | modules | jobs | result |
|---|---|---|---|
| all `OAI.NumberTheory.ABC.*` | 332 | 9570 | success |
| all `OAI.NumberTheory.EffectiveVojta.*` | 234 | 10251 | success |
| all `OAI.NumberTheory.Vojta.*` | 569 | 6630 | success |

No `sorry` appears in any build log. `#print axioms` gives only `[propext, Classical.choice, Quot.sound]` for each of these:

- `OAI.NumberTheory.ABC.abc`
- `OAI.NumberTheory.ABC.Effective.effective_abc`
- `OAI.NumberTheory.ABC.Effective.explicit_abc_bound`
- `OAI.NumberTheory.Vojta.truncated_height_inequality`
- `OAI.NumberTheory.Vojta.strong_bombieri_lang`
- `OAI.NumberTheory.Vojta.height_bound_on_open`
- `OAI.NumberTheory.EffectiveVojta.algorithms_correct`
- `OAI.NumberTheory.EffectiveVojta.effective_truncated_height_inequality`

A grep of `import` lines shows that no other module in the repository imports `ABC`, `Vojta` or `EffectiveVojta`.

**This record does not include a completed run of the full default target** (`lake build`, library `OAI`). The command for it, from `lean/`:

    lake build

## Modified files (Apache 2.0, section 4(b))

The patch modifies the 34 files listed below. They were changed by QuantQJ on 2026-12-14. Every other file is unchanged upstream code.

- `lean/OAI/NumberTheory/ABC/Assembly/Estimates.lean`
- `lean/OAI/NumberTheory/ABC/Assembly/Plan.lean`
- `lean/OAI/NumberTheory/ABC/Assembly/Setup.lean`
- `lean/OAI/NumberTheory/ABC/Cost/FinalNumbers.lean`
- `lean/OAI/NumberTheory/ABC/Cost/RestoreResult.lean`
- `lean/OAI/NumberTheory/ABC/Cost/RestoreSpec.lean`
- `lean/OAI/NumberTheory/ABC/Cost/Scene.lean`
- `lean/OAI/NumberTheory/ABC/Cost/StackBoundApply.lean`
- `lean/OAI/NumberTheory/ABC/Cost/StackBoundInterface.lean`
- `lean/OAI/NumberTheory/ABC/Cost/TailResult.lean`
- `lean/OAI/NumberTheory/ABC/Cost/TailSpec.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Bounds.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Fold/BoxExpansion.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Fold/BoxScales.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Fold/SmallMasks.lean`
- `lean/OAI/NumberTheory/ABC/Effective/OptimalMultiplier.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Params.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Price/RepeatedTarget.lean`
- `lean/OAI/NumberTheory/ABC/Effective/PrimitiveRecursion.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Rational/Case.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Rational/Estimates.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Rational/ParameterChoice.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Search.lean`
- `lean/OAI/NumberTheory/ABC/Effective/Statement.lean`
- `lean/OAI/NumberTheory/ABC/Scale.lean`
- `lean/OAI/NumberTheory/EffectiveVojta/Obstruction/DecoderTest.lean`
- `lean/OAI/NumberTheory/EffectiveVojta/Obstruction/NetworkExistence.lean`
- `lean/OAI/NumberTheory/EffectiveVojta/Obstruction/StackBounds.lean`
- `lean/OAI/NumberTheory/EffectiveVojta/Obstruction/StackRemainderBound.lean`
- `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/FiniteObstruction/Scales.lean`
- `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/TransportPrice/Obstruction.lean`
- `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/TransportPrice/SingleTest.lean`
- `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/TransportPrice/Tail.lean`
- `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/TransportPrice/UniformBounds.lean`
