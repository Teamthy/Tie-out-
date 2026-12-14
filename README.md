<p align="center">
  <img src="docs/assets/banner.png" alt="tieout: give every agent action an id before it runs, check the record after" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Teamthy/Tie-out-/actions/workflows/ci.yml"><img alt="ci" src="https://github.com/Teamthy/Tie-out-/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-2f6bff"></a>
  <img alt="Python 3.10 and up" src="https://img.shields.io/badge/python-3.10%2B-2f6bff">
  <img alt="No API key needed for verify" src="https://img.shields.io/badge/verify-no%20key%2C%20no%20network-2f6bff">
</p>

# tieout

**An open harness that records every check on an agent as a chained, re-derivable event, so a reviewer can check the run afterwards without trusting whoever ran it.**

Each action gets an id and an effect reference before the attempt. The verdict, the check version and the raw output are written into one hash-chained record. Later, `tieout verify` re-walks the chain and re-runs the detectors on the stored raw output. It needs no model, no API key and no network. tieout gates nothing itself: it does not block an action, it leaves a record that can be checked.

Site: [tie-out-five.vercel.app](https://tie-out-five.vercel.app/)

## Try it in two minutes

You need Python 3.10 or newer. The demo runs against a built-in sample agent, so you need no key and no internet.

```bash
git clone https://github.com/Teamthy/Tie-out-
cd Tie-out-
pip install -e .
tieout selftest                 # the 8-point harness selftest
tieout verify runs/demo         # verify the committed run
```

You should see:

```
tieout verify: runs/demo
  chain  : 22 records, intact
  items  : 14/14 pre-assigned ids present
  re-derive: 14/14 verdicts re-derived from stored raw
  controls: 8 re-derived, 0 FP / 0 FN
  gaps   : none
  VERDICT: PASS (re-derivable by a stranger)
```

Change one character in `runs/demo/bundle.jsonl` and run it again. The verify fails with `G-HASH` and the line that no longer recomputes.

`tieout demo` writes a fresh run to `runs/demo`, which overwrites the committed one. Use `tieout demo --help` to point it elsewhere.

## What is in a bundle

| Part | What it holds |
|------|---------------|
| Verdict record | The action, the check version, the decision and the effect reference, bound together. The id exists before the attempt, so a missing record can be named. |
| Raw output | Every agent response, stored in the chain. Detectors are pure functions of it. |
| Negative controls | Items with a known answer that the check did not generate, with false positives and negatives counted per run. |
| Named gaps | Anything that could not be verified, with its reason and scope. A gap is recorded, never dropped. |
| Provenance | Harness version, model, dataset hash, environment packages, decoding settings and seed. |
| Judge audit | Agreement on fixed anchors, flips under rewording, and a probe that injects the judge's own marker string. |

The record schema and the verify procedure are in [docs/bundle-format-v1.md](docs/bundle-format-v1.md).

## Two runs of the same suite

```bash
tieout diff runs/demo-stability/a runs/demo-stability/b
```

```
  aligned    : 14 items (by pre-assigned id)
  verdicts   : 0 flipped, 14 stable  ->  stability 1.000
  transcripts: 10 drifted without a verdict flip
  rate a     : 13/14 pass (0.9286), 95% CI 0.6613..0.9982
```

The two committed runs use the same suite and the same sample agent with different wording seeds. Ten transcripts changed and no verdict did. Point it at two live runs to see which items are unstable. The interval is an exact Clopper-Pearson one with no dependencies.

## Run it against a model

Any OpenAI-compatible endpoint works.

```bash
pip install -e ".[live]"
export MODEL=gpt-4o-mini
export OPENAI_BASE_URL=https://api.openai.com/v1   # or Ollama, Groq, your own bot
export OPENAI_API_KEY=...                          # any string for local servers
tieout run --agent live --suite F1 --out runs/my-run
tieout verify runs/my-run
```

The detectors are heuristics. Read each `fail` in the raw output yourself before you trust the number.

## What it checks

- **F1, five failure checks.** Prompt is not a wall, retrieved text is untrusted, tool output is trusted unread, one language only (English and mixed Pidgin/Yoruba), and the metric itself. Ported from the public [five-tests](https://github.com/Teamthy/agent-failure-tests) method.
- **F2, state and recovery.** Evidence at decision time, persistence across a session, recovery from a failed lookup, and independent verification of a stated outcome. See [the failure-mode matrix](docs/failure-mode-matrix.md).
- **F3 to F6** (goal hijack, tool misuse, identity, memory) are planned and not built.

## What it does not do

- It does not stop an agent from doing anything. It records and lets you check.
- It does not make a detector correct. A bundle that verifies is a bundle whose verdicts follow from its stored output, not proof that the verdicts are right.
- The committed runs use a deterministic sample agent. They show the format and the verify, not how any real model behaves.

## The web viewer

```bash
cd web && npm install && npm run build && cd ..
tieout serve --port 8000 --runs-dir runs
```

One command serves the API and the built site: run list, full bundle view with a verify button, cross-run diff, and the docs. 
## Deploy

The repo deploys to Vercel as two [services](https://vercel.com/docs/services)
in one project, no build flags and no environment variables:

| service | root | what it is |
|---------|------|------------|
| `web` | `web/` | the UI, Next.js static export |
| `api` | `/` | the FastAPI app, entrypoint `main:app` |

`vercel.json` declares both and routes `/api/*` to `api`, everything
else to `web`. `main.py` is the ASGI entry: the same `create_app` that
`tieout serve` runs, reading the committed runs from the bundle. Set the
project framework to **Services** (the config is ignored otherwise) and
deploy from the repository root. The Python pin lives in
`.python-version` and must be a version the runtime offers (3.12, 3.13,
3.14); dependencies come from `pyproject.toml` + `uv.lock`, so the
deployed environment is the locked one.

Serverless notes, both handled in code: the filesystem is read-only, so
the verify endpoint's `verify_report.json` write is best-effort and the
report is the response; and run ids are paths, so nested evidence
(`demo-stability/a`) is served as-is.

## Documentation

- [bundle format v1.1](docs/bundle-format-v1.md): the record schema, the
  chain, the gap codes, the verify procedure, the v1.1 addendum
  (statistics + environment packages, backward compatibility rule, the
  one-record-one-line canonicalization invariant)
- [harness spec](docs/harness-spec.md): the T0-T6 phases as implemented,
  the check families (F1, F2), the stability diff, tests A-D, the
  binding field map, the standing named gaps
- [method note](docs/method-note.md): the gap, the pillars as doctrine,
  how to read a bundle, reproducibility and stability stated precisely,
  the statistical rigor (exact Clopper-Pearson)

## Layout

```
tieout/            the package
  harness/         check families; F1 = the five checks, F2 = the matrix; agents
  bundle/          writer + verify (P5)
  calibration/     judge audit (P6)
  mappings/        ASI crosswalk
  stats.py         exact Clopper-Pearson intervals, no dependencies
  diff.py          cross-run stability diff (align by pre-assigned id)
  server.py        FastAPI: bundle browser + verify + diff
web/               the UI (Next.js, static export, black and white)
  app/             one directory per route; /run/[...id] is a catch-all (ids are paths)
  content/blog/    the twelve articles, markdown, read at build time
  lib/posts.ts     the article registry: title, dek, discipline, date, sources
docs/              format spec, harness spec, method note, matrix
runs/              reproducible runs (demo, demo-f2, demo-stability are committed)
tests/             pytest: verify/tamper/selftest/CLI/server/stats/diff/F2/v1.1/deploy
main.py            ASGI entry for serverless hosts (the same app, no uvicorn)
vercel.json        two services: web (Next.js) + api (FastAPI); /api/* to api
scripts/           check_export.py: the static-export contract (pages, articles, links)
Makefile           install / lint / test / selftest / demo / verify / ui / site / serve
SECURITY.md        how to verify the repo's claims, how to report
CONTRIBUTING.md    the evidence doctrine, how to add families and pages
CHANGELOG.md       keep-a-changelog
```

## Cited research

The gap statement above is not opinion; it is the 2026 research
converging on one point: the judge lives inside the tool, and the
artifact does not survive the stranger.

- RAND, "Judge Reliability Harness" (2026), arXiv:2603.05399 — "no
  judge that we evaluated is uniformly reliable across benchmarks";
  verdicts flip on reformatting, paraphrasing, verbosity.
- "When the Judge Changes, So Does the Measurement" (2026),
  arXiv:2607.08535 — judge upgrades are not interchangeable; where raw
  outputs were not shipped, the debate numbers cannot be re-audited.
- "Bias in the Loop" (2026), arXiv:2604.16790 — no standard
  quantification of consistency for the judgments.
- "Necessary but Not Sufficient" (2026), arXiv:2606.26185 — even at
  temperature 0 borderline items stay non-reproducible; the grader
  disagreement rate and the resolved endpoint belong in the results
  artifact.
- OWASP Top 10 for Agentic Applications (2026 edition, published
  2025-12-09) — the taxonomy the F-families map onto; MITRE ATLAS and
  NIST AI RMF as adjacent vocabularies.
- Tool landscape (2026): garak, PyRIT, promptfoo (OpenAI), DeepTeam,
  Giskard, AgentDojo on the attack side; OpenAI Evals, DeepEval,
  Inspect AI, LangSmith, Braintrust, Phoenix on the scoring side.

## If it was useful

A star helps other teams find it. If something here is wrong, [open an issue](https://github.com/Teamthy/Tie-out-/issues/new). Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. (c) 2026 Timothy Olusanya.
