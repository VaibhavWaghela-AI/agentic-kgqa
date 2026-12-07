# Retry behaviour in Agentic KGQA: measurements and three experimental fixes

Experiments on top of the GSoC 2026 Agentic QA pipeline (`dbpedia/agentic-kgqa`, commit `d44957a`).
Goal: understand why questions end in `give_up` after the Validator's retries, and test fixes.

> **Status:** pre-GSoC exploration. Small samples and mostly single runs. See *Limitations* before reading the numbers as general claims.

---

## Setup

| Item | Value |
|---|---|
| LLM | `nvidia/nemotron-3-ultra-550b-a55b` via the NVIDIA API (free tier), reasoning **off** (`LLM_DISABLE_THINKING=1`) |
| Judge (only affects `sparql_match`, not F1) | same Nemotron model |
| Entity linking | **No Redis.** Heuristic URI construction fallback, so linking is weaker than the mentors' setup |
| Endpoint | `http://research.liberai.org:7878/sparql` |
| Benchmarks | **DB26-16**: the 16 DB26 questions that hit retry exhaustion in the 2026 runs (9 for both Claude and Qwen, 7 for Qwen only): `1,11,12,17,18,19,20,25,28,31,33,37,39,40,43,48`. **DB25-30 (hold-out)**: the first 30 DB25 questions with a valid, non-empty gold answer: `2–10,12–22,24,26,27,29,31,32,34–37` |

Each change is behind an environment flag that is **off by default**, so the original behaviour is unchanged unless enabled.

| Branch | Commit | Change | Flag |
|---|---|---|---|
| `exp1-attempt-logging` | `d521c78` | Log every executed attempt (properties, rows, validator verdict); count repeats in eval | — (logging only) |
| `fix1-attempt-history` | `a22c4bd` | Show earlier failed attempts to the Query Builder | `ENABLE_ATTEMPT_HISTORY=1` |
| `fix2-loop-guard` | `15c4222` | Block a query whose property set already failed; ask the LLM again (max 2) | `ENABLE_LOOP_GUARD=1` |
| `fix3-class-fallback` | `4b8e104` | Before `give_up`, try `?uri a <Class> . ?uri ?p <Entity>` (incl. "X of the Y" role entities found by label) | `ENABLE_CLASS_FALLBACK=1` |

Also: `LLM_BASE_URL` / `LLM_API_KEY` / `JUDGE_MODEL` (provider config) and `LLM_DISABLE_THINKING` (reasoning off on NIM/vLLM models).

---

## Finding 1: retries repeat failed queries

The system prompt tells the Query Builder not to repeat properties that already returned zero rows, but **earlier attempts are never passed to it** (`KGQAState` keeps only the latest `sparql`).
With attempt logging (Experiment 1) on DB26-16:

- **11 of 16** questions re-ran a property set that had already failed, and **all 11 failed**.
- Most were byte-identical: e.g. Q11 *"Who are the prime ministers of the United Kingdom?"* ran `?uri dbp:primeMinister dbr:United_Kingdom` three times.
- The same pattern appeared with reasoning on and off.

## Finding 2: telling isn't enough, enforcing works, but F1 doesn't move

| DB26-16 | Baseline | + Fix 1 (history) | + Fix 2 (guard) |
|---|---|---|---|
| Avg F1 | 0.1875 | 0.1875 | 0.1875 |
| Exact result-set match | 3/16 | 3/16 | 3/16 |
| Questions repeating a failed attempt | 11/16 | 10/16 | **2/16** |
| Extra LLM calls (guard regenerations) | 0 | 0 | 27 |

- Fix 1: the history **was** present in the prompt (verified), and the model still repeated in 9 of the 11 questions.
- Fix 2: repeats almost disappear, but every new attempt still returned 0 rows.

## Finding 3: the real causes are query shape and entities

Comparing the agent's last attempt with the gold query:

| Q | Gold query | Agent | Cause |
|---|---|---|---|
| 1, 11 | `?uri a dbo:PrimeMinister ; prop:title res:Prime_Minister_of_the_United_Kingdom` | `?uri dbp:primeMinister dbr:United_Kingdom` | Class-based answer needed |
| 19 | `Pep managerClub ?club . ?uri team ?club` | `?uri dbp:teamCoached Pep` | Direction + missing hop |
| 12 | no type filter | keeps `a dbo:WrittenWork` on every attempt | Over-strict type filter |
| 39 | `dbo:operatingSystem dbr:Mac_OS` | right property, `dbr:MacOS` | Entity: `MacOS` has 0 incoming links, `Mac_OS` 1,254 |

In Q39 the guard then **blocked the correct property**, because only properties were fingerprinted.

## Finding 4: a class-based fallback recovers some of these (Fix 3)

| DB26-16 | Baseline | Fix 3, run 1 | Fix 3, run 2 |
|---|---|---|---|
| Avg F1 | 0.1875 | 0.3334 | **0.2709** |
| Q11 (fallback) | 0 | 0.9714 | 0.9714 |
| Q25 (fallback) | 0 | 0.3636 | 0.3636 |
| Q18 (no fallback) | 0 | 1.0 | 0 |

- The fallback's contribution is **identical across runs** (it uses SPARQL only, no LLM), worth **+0.083 avg F1** (0.19 → ~0.27).
- Q18's 1.0 in run 1 was run-to-run variance, not the fallback.
- It adds **no LLM calls** (76 extra SPARQL queries over 16 questions, about 7 s per failing question).
- ⚠️ It returned **wrong-type answers** on Q1, Q20, Q28, Q40 (e.g. rivers when the question asks for cities). F1 did not drop (they were 0), but a give-up became a confident wrong answer.

## Finding 5: hold-out (DB25-30)

| DB25-30 | Baseline | All fixes on |
|---|---|---|
| Avg F1 | 0.5942 | **0.6164** |
| Exact result-set match | 16/30 | 16/30 |
| Answered (pass) | 22/30 | 24/30 |
| Questions repeating a failed attempt | 5/30 | **0/30** |
| Regressions | — | **0** |

- Q21 *"In which country is the Eiffel Tower located?"*: 0 → 0.667 (a repeat question in baseline, answered with the guard; one run, so variance can't be ruled out).
- The class fallback fired once (Q10) and was wrong.
- **Conclusion:** repeat elimination generalises and is safe; the class fallback is useful for a specific question type ("who are the X of Y") and does **not** generalise broadly.

---

## Other findings

- **Windows:** `open()` is called without `encoding=` in 9 places (e.g. `load_benchmark`), so a `UnicodeDecodeError` occurs under cp1252. Workaround: `PYTHONUTF8=1`.
- **Reasoning models:** with Nemotron reasoning on, the Query Builder sometimes spent all `max_tokens=2048` on reasoning (`finish_reason=length`, `content=None`), and `_chat` retried the identical request 3 times. Not seen in the 2026 Claude/Qwen/DeepSeek runs.
- **Gold timeouts:** DB26 Q1, Q5 and 13 DB25 gold queries fail or time out on this endpoint.

## Limitations

- Small samples (16 + 30 questions); DB26-16 is selected **because** those questions fail.
- Mostly single runs; LLM output varies between runs (see Q18).
- One model (Nemotron); the 2026 results used Claude and Qwen, which I could not run (no budget). The attempt log lets anyone check the repeat pattern on those models.
- No Redis entity linking, so entity errors are likely more frequent than in the mentors' setup.
- The Fix 3 design was informed by DB26 failures; DB25 is the hold-out check.

## Next steps (what I'd like to work on)

1. **Structure-aware recovery:** on failure, vary the query shape (class pattern, reverse direction, +1 hop, relax type filter), not only the property.
2. **Entity resolution** when a linked entity has no links (e.g. `MacOS` → `Mac_OS`).
3. **Richer loop-guard fingerprint** (properties + entities + shape), so a correct property isn't blocked when the entity was wrong.
4. **Answer-type validation:** reject fallback/pass answers whose type doesn't match the planner's expected answer.
5. Evaluate on all of DB26 + DB25 with ablations per component.

## Reproduce

```
# .env
LLM_BASE_URL=https://integrate.api.nvidia.com/v1
LLM_API_KEY=<your key>
JUDGE_MODEL=nvidia/nemotron-3-ultra-550b-a55b
LLM_DISABLE_THINKING=1
ENABLE_ATTEMPT_HISTORY=1     # Fix 1
ENABLE_LOOP_GUARD=1          # Fix 2
ENABLE_CLASS_FALLBACK=1      # Fix 3
```

```
python scripts/build_ontology_index.py
python scripts/build_db26_gold.py
python -m src.evaluate 16 nvidia/nemotron-3-ultra-550b-a55b 0 db26 1,11,12,17,18,19,20,25,28,31,33,37,39,40,43,48
```

The 5th argument (comma-separated question IDs) and the `attempt_log` / `repeated_attempts` fields in the eval JSON were added in Experiment 1.
