# Benefit Navigator

Benefits screening assistant that splits model language handling from deterministic eligibility rules with evals.

![CI](https://github.com/stack-overflow-survivor/benefit-navigator/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/license-MIT-blue) ![Python](https://img.shields.io/badge/python-3.11-blue)

**Status:** Working prototype | **Stack:** Python, Streamlit, Anthropic SDK | **Run:** `make app`

[Architecture](#system-architecture) · [Capabilities](#core-capabilities) · [Quickstart](#quickstart) · [Benchmarks](#benchmarks-and-evaluation)

## System Architecture

Claude gathers household facts in conversation and calls a screening tool. The tool builds a typed household record and passes it to a deterministic rules engine driven by one YAML file.

The engine checks required conditions first, then categorical shortcuts, then income against a Federal Poverty Level threshold. Claude explains the returned statuses and next steps, and the prompt bars it from stating eligibility without the tool.

```text
[Household conversation]
      |
      v
[Claude agent loop] => [screen_benefits tool]
      |                       |
      |                       v
      |                [Deterministic rules engine]
      |                       |
      |                       v
      |                [programs.yaml thresholds]
      |                       |
      v                       v
[Plain language reply] <= [Per program statuses]
```

## Core Capabilities

* **Split Decision Path**: The model handles language and fact gathering, while pure Python rules decide every program status
* **Five Program Screen**: SNAP, Medicaid, WIC, LIHEAP, and Lifeline each return one of four statuses with a reason and next steps
* **Guarded Rule Order**: Required conditions gate first, categorical enrollment waives only the income test, and unknown income returns a request for more information
* **Borderline Band**: Income within 10 percent above a limit returns a possible status instead of a hard refusal
* **Two Front Ends**: A Streamlit chat with result cards and a terminal chat share the same agent and screening tool

## Tech Stack

| Component | Technology | Purpose |
| --- | --- | --- |
| Agent layer | Anthropic Python SDK | Claude tool use loop with a six iteration cap |
| Rules layer | Python and PyYAML | Deterministic screening from editable thresholds |
| Interface layer | Streamlit and terminal CLI | Staff chat, result cards, and local terminal use |
| Evaluation layer | Pytest and a YAML case file | Rules tests, tool tests, and scenario checks |
| Automation | GitHub Actions | Tests and rules evals on push and pull request |

## Quickstart

### Prerequisites

* **Python**: Version 3.11, matching the version pinned in the CI workflow
* **Anthropic key**: Required for the chat interfaces and live evals, not for tests or rules evals
* **Make**: Optional, since every Makefile target wraps a plain Python command

### Local setup

1. Clone the repository and enter the project directory:

```bash
git clone https://github.com/stack-overflow-survivor/benefit-navigator.git
cd benefit-navigator
```

2. Create an environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Run the deterministic checks, which need no API key:

```bash
make test
make evals
```

4. Export a key and start the Streamlit interface:

```bash
export ANTHROPIC_API_KEY=your_key_here
make app
```

Open `http://localhost:8501` in a browser. Run `make cli` instead for the terminal chat.

The app reads exported shell variables and Streamlit secrets. It does not load a `.env` file on its own, so copying `.env.example` alone will not configure a local run.

Optional variables in `.env.example` set the model, effort, token cap, and tool iteration cap. Defaults in code use `claude-opus-4-8`, medium effort, 4096 tokens, and six tool iterations.

The install, test, rules eval, and Streamlit start steps were run locally on Dec 18, 2026, and the Streamlit server answered with HTTP 200 in headless mode. The chat itself was not exercised in that run because it needs a paid Anthropic API key.

## Benchmarks And Evaluation

Counts below come from the checked in source, test, and eval files. Pass results come from a fresh local run on Dec 18, 2026 with Python 3.12.3 in a clean virtual environment installed from `requirements.txt`. The CI workflow pins Python 3.11, so the local run used a newer interpreter than CI.

| Metric | Baseline | Current System | Notes |
| --- | --- | --- | --- |
| Programs screened per household | Not measured | 5 | Rows in the YAML knowledge base |
| Tools exposed to the model | Not measured | 2 | Screening and program detail lookup |
| Unit test functions | Not measured | 16 | Ten rules tests and six tool tests |
| Rules eval cases | Not measured | 4 | Four household scenarios in YAML |
| Program status assertions | Not measured | 20 | Five expected statuses per case |
| Unit tests passed | Not measured | 16 of 16 | `python -m pytest -q` finished in 0.14 seconds |
| Rules eval cases passed | Not measured | 4 of 4 | `python evals/run_evals.py` in rules mode |

Reproduce the deterministic checks with:

```bash
python -m pytest -q
python evals/run_evals.py
```

A live layer also exists behind `python evals/run_evals.py --live`. It runs the real agent, checks tool use, and grades replies with a model judge. That layer was skipped in the Dec 18, 2026 verification because it needs a paid Anthropic API key, and the repo holds no recorded result for it.

These counts describe coverage of a small fixture set. They say nothing about screening accuracy against agency decisions or reply quality on real intake conversations.

## Project Structure

```text
src/benefit_navigator/   Agent loop, rules engine, tools, models, prompt, config
knowledge_base/          Editable program thresholds in programs.yaml
app/                     Streamlit chat interface with result cards
cli.py                   Terminal chat entry point
evals/                   Scenario cases and the two layer eval harness
tests/                   Pytest suite for rules and tool dispatch
data/                    Four sample intake records in JSON
.github/workflows/       CI running tests and rules evals
ARCHITECTURE.md          Design decisions and component map
RUNBOOK.md               Operations and handoff guide
```

## Limits And Next Steps

* **Illustrative thresholds**: Program limits are simplified examples, and the poverty figures come from the 2024 guidelines named in the YAML file
* **Screening only**: Output is a starting point for applying, and the agency running each program makes the final decision
* **No state rules**: A state value is collected in the household record, but the rules engine does not use it
* **Small coverage**: Five programs, four eval cases, and no recorded live agent results limit what the evidence supports
* **Next step one**: Run the live eval layer with a paid key and publish its result with the model named
* **Next step two**: Add state rule overlays and grow the eval set from caseworker flagged screens before any real deployment

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
