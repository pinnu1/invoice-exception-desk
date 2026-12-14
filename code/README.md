# UC1 · Invoice Exception Desk (Associate, Part A)

Given an invoice, an orchestrator routes it through specialist agents, verifies the findings against AP policy and writes an auditable mock decision. It cannot pay an invoice or contact a vendor. Part B approval is not implemented; the result marks when the AP manager would be needed.

## Setup and commands

Use Python 3.12 and the original UC1 data pack. Run the supplied setup checker and follow AZ4C's editor instructions. From `code/`, copy `.env.example` to `.env` and set the Groq or Gemini API key and base URL. Never commit secrets. No third-party Python packages are required.

```sh
DATA_DIR=.. python -m app run --case ../samples/UC1-S01.json --out out/decision.json
DATA_DIR=.. python -m app eval --cases ../samples
DATA_DIR=.. python -m app eval --cases tests/cases
```

The default execution uses Groq GPT-OSS 120B for orchestration and 20B for specialists if Groq is configured, otherwise Gemini 2.5 Flash-Lite. Provider access, limits and model availability depend on your free-tier account. A failed validation gets at most two retries. Failing them ends the run without a mock write. Each model attempt logs provider, model, elapsed time, accepted or rejected status, and usage when available, not raw prompts or credentials.

`--fixture-model` tests data lookups, deterministic rules, schema checks, scoring and file outputs without network calls. This mode is **not** an AI evaluation. The score report is `tests/fixture-score.json`; live evaluation writes a separate `tests/score.json`. Fixture output stays under `code/out/`; live mock writes go to the project-root `mock_system/`. Use a fresh output directory for a clean demo trail.

## Design

* Risk, Delivery and Tax are baseline specialists. The orchestrator plans and orders its calls; missing PO omits Price, and a relevant signed agreement adds a specialist. The plan is validated against the available records.
* Each specialist receives evidence through narrow read-only SQLite/document tools. SQL lookup uses bound parameters. The model proposes reason codes, checked against deterministic rules; evidence and amounts come from tools, not the LLM. Unsigned vendor assertions do not override the policy.
* The reducer applies the policy's priority order. The trace records the plan, model attempts and specialist findings. The mock ERP receives the result only after all planned work validates. Held invoices also create a mock outbox draft.
* Example alternate routes: `UC1-T09` has an unknown PO, so no Price agent. `UC1-S04` invokes the Agreement specialist and applies signed revised pricing. See the trace for the plan and citations.

See [architecture](docs/architecture.md), [test notes](tests/CASES.md) and [AI use](AI_USAGE.md).
