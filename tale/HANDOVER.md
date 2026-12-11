# Kite Tale: handover

For whoever picks this up next (person or model). Branch `feature/kite-tale`, PR egarim/kite-net#10.

## What exists

- `tale.py`: tale to Kite compiler. `python tale.py emit|frame|fly x.tale`.
- `narrate.py`: Kite to tale narrator. `python narrate.py story x.kite`, `roundtrip x.tale --show`,
  `corpus [--fly]` (writes `build/tale-pairs.jsonl`).
- `run_samples.py`: checks every sample, demo and mistake. Must print `all good`.
- `TALE.md` is the language; `README.md` has the corpus numbers.

## How to add a phrase

1. Run `python narrate.py corpus` and take the top line of "missing phrases".
2. Look at 2 or 3 real examples in `../sources/kite-tasks.jsonl`.
3. Add the reader in `narrate.py` (`read_kite` / `statement` / `KiteExpr`), the telling in `Teller`, and the
   phrase in `tale.py` (`read_step` for steps, `Expr.prim` / `post` / `fin` for expressions).
4. Write a small tale in `demo/` that uses it, then `python tale.py fly` it and `python narrate.py roundtrip` it.
5. `python run_samples.py` and `python narrate.py corpus --fly`: no "does not fly", "not the same" must not grow
   without a reason. Update the numbers in README.md.

## Last state (2026-12-11)

1,318 pairs ok, 10 caught as not the same, 699 without a phrase. Next gaps: `max_by`, indexing `xs[i]`,
`max`/`min` of two values, `str?`, `range`. Watch for phrases with an open end ("the first of X"): a text phrase
after them needs brackets, which is what the `OPEN` level in `narrate.py` is for.

## Rules

- No AI inside the compiler or the narrator: both are deterministic.
- A change to `compiler/Kite` needs `compiler/tests/run.sh` and all 2,027 tasks still clean.
