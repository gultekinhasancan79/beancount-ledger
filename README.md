# beancount-ledger

**Can an AI agent keep the books? One changed sentence can turn the right answer. Code scores what the agent does.**

<p>
<a href="https://gultekinhasancan79.github.io/beancount-ledger/">
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/assets/cafe-narrow-dark.svg">
<source media="(max-width: 600px)" srcset="docs/assets/cafe-narrow-light.svg">
<source media="(prefers-color-scheme: dark)" srcset="docs/assets/cafe-dark.svg">
<img src="docs/assets/cafe-light.svg" width="100%" alt="A bookkeeping test for AI agents. One sentence changes, and the right answer changes with it. How much does the café owe the baker? Two bills of €72.00 are on the desk and the kitchen book says what arrived. First it says: No bread came, we served rolls from the corner shop. The café owes €72. One sentence changes: His daughter brought all 24 loaves by car at nine. Now it owes €144.">
</picture>
</a>
</p>

**[▶ Play the case](https://gultekinhasancan79.github.io/beancount-ledger/)** in your browser. It is a small example. In this repository the agent gets a whole month of papers and a ledger with planted errors:

<p>
<a href="beancount_ledger/graph/worlds/pennywhistle_2026_06.py">
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/assets/task-narrow-dark.svg">
<source media="(max-width: 600px)" srcset="docs/assets/task-narrow-light.svg">
<source media="(prefers-color-scheme: dark)" srcset="docs/assets/task-dark.svg">
<img src="docs/assets/task-light.svg" width="100%" alt="The task cash_application_008. Files drawn by their length in lines: accounts.csv 12, archive_prior_period.csv 7, bank_statement.csv 8, credit_notes.csv 2, customers.csv 4, ledger.beancount 78, manifest.md 14, open_items.csv 7, policy.md 135, remittance_advice.csv 5, vendors.csv 3. The ledger says $5,400.00. The bank received $5,040.00. Check 6153 is in the ledger twice. The bank received it once.">
</picture>
</a>
</p>

<p>
<a href="reviews/arms_confirm1v4.md">
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/assets/runs-narrow-dark.svg">
<source media="(max-width: 600px)" srcset="docs/assets/runs-narrow-light.svg">
<source media="(prefers-color-scheme: dark)" srcset="docs/assets/runs-dark.svg">
<img src="docs/assets/runs-light.svg" width="100%" alt="Fully correct ledgers in the published study: devstral-2512 26 of 35, mistral-medium-2508 21 of 33, ministral-14b-2512 2 of 34, ministral-8b-2512 1 of 36. The first two names may have been one and the same model.">
</picture>
</a>
</p>

[![CI](https://github.com/gultekinhasancan79/beancount-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/gultekinhasancan79/beancount-ledger/actions/workflows/ci.yml) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE) [![Python 3.11–3.13](https://img.shields.io/badge/python-3.11%E2%80%933.13-blue.svg)](pyproject.toml)

An agent gets one month of a small made-up company's books: a ledger in [Beancount](https://github.com/beancount/beancount), a plain-text accounting format, with the bank statement and the bookkeeping policy. In most of the authored tasks two or three errors have been planted in the ledger. In cash-application tasks, like the one drawn above, the agent also writes a register that says which invoices each customer payment and credit note settled. Code compares the work with the task's accounting facts and reports the criteria behind the reward. No model judges the answer.

- **Try ten tasks:** the [sample pack](https://github.com/gultekinhasancan79/beancount-ledger/releases/tag/sample-pack-1), one zip with ten small tasks and their scorer.
- **Try this repository:** five commands, no API key and no model call. [Quickstart](#quickstart)
- **Scoring:** a ledger score from 0 to 1; in cash-application tasks it is multiplied by a register score from 0 to 1. [Details](#what-gets-checked)
- **What is not shown or does not work yet:** [Known limits](#known-limits)

[Evaluation evidence](#evaluation-evidence) · [Technical reference](docs/REFERENCE.md) · [Evaluation pack](docs/evaluation_pack/PACK.md) · [Environments Hub listing](https://app.primeintellect.ai/dashboard/environments/cangultekn/beancount-ledger)

## What the agent gets and delivers

| | Bookkeeping tasks | Cash-application tasks |
|---|---|---|
| Files | `ledger.beancount`, `bank_statement.csv`, `accounts.csv`, `customers.csv`, `vendors.csv`, `archive_prior_period.csv`, `policy.md`, `manifest.md` | The same eight, plus `open_items.csv`, `remittance_advice.csv` and `credit_notes.csv` |
| Tools | `list_files`, `read_file`, `grep`, `run_beancount`, `write_ledger`, `submit` | The same six, plus `write_cash_application` |
| Deliverable | The corrected ledger | The corrected ledger and `cash_application.json` |

An episode has 25 turns and a ceiling of 40,000 completion tokens, hidden reasoning included. Tool calls made on turn 25 are not executed. If the episode ends before the agent submits (turns or tokens used up, or three turns in a row without a tool call), the last stored ledger and register are scored. If the last stored ledger does not load, the score is 0, even if an earlier one was good.

## What gets checked

| Deliverable | Score | What lowers it |
|---|---|---|
| Beancount ledger | 0.70 × share of target balances reached + 0.30 × share of planted errors resolved | Wrong balances in other accounts; repairs with the wrong payee |
| Cash-application register | 0.50 × share of receipts recorded exactly + 0.30 × share of closing invoice rows recorded exactly + 0.20 × share of credit notes applied exactly | Invented documents; receipts, receivables or write-offs that do not add up |

The ledger score is 0 if the agent changes or removes a record it should have kept, adds an entry the task does not call for, merges two repairs into one entry, or uses an account outside the chart. A repair with the wrong amount, account or date counts as an entry the task does not call for, so it can cost more than leaving that error alone. A ledger that is missing, does not load or does not balance also scores 0, and so does a missing or invalid register.

In bookkeeping tasks the reward is the ledger score. In cash-application tasks it is **ledger score × register score**. A task counts as complete only when every deliverable is exactly right.

The formulas are in the code: [ledger](beancount_ledger/candidate/committed.py), [register](beancount_ledger/candidate/application.py), [combined reward](beancount_ledger/candidate/composite.py).

## Quickstart

### Run a local scoring walkthrough

Requirements: Git, [uv](https://docs.astral.sh/uv/getting-started/installation/), and Python 3.11–3.13. The commands below select Python 3.12 and install the pinned package dependencies.

```bash
git clone https://github.com/gultekinhasancan79/beancount-ledger.git
cd beancount-ledger
uv venv --python 3.12
uv pip install -e .
uv run --no-sync python examples/scoring_walkthrough.py
```

The walkthrough runs the real scorers on the reference ledger and on a register rebuilt from the task's public files. It prints the scoring components, findings, accounting ties and completion result. **No API key or model call is needed.** Installing dependencies requires network access.

This is a reference solution, not an agent run or a model result. [Example output and explanation](docs/DEMO.md).

To select another authored cash-application task or see structured output:

```bash
uv run --no-sync python examples/scoring_walkthrough.py --task cash_application_001 --json
```

### Evaluate your model

Put your provider's API key in an environment variable, then run one episode on the default task, `bank_recon_001`, with `vf-eval`, the command-line tool of the verifiers library:

```bash
uv run --no-sync vf-eval beancount-ledger -m <model> --api-base-url <url> --api-key-var <KEY_VAR> -n 1 -r 1 --max-tokens 8000 --save-results
```

Add `--env-args '{"task_id": "cash_application_001"}'` to choose another task. Model runs use your provider account. [Recorded examples](docs/REFERENCE.md#sample-vf-eval-runs-raw-transcripts-included).

The authored tasks need no secret. Generated tasks need a secret key of your own and a signed manifest, a list of the tasks that passed the checks; any other generated task is refused. The [evaluation pack](docs/evaluation_pack/PACK.md) has the steps for generated cash-application tasks. For generated bank reconciliation there is no step-by-step guide; the [technical reference](docs/REFERENCE.md#hand-authored-workflow-tasks) names the key and the script.

### Watch episodes in a window

The desktop app shows saved runs and runs new ones. With `--demo` it starts a scripted local agent, so no key is needed.

```bash
uv pip install -e ".[app]"
uv run --no-sync python tests/replay_webview.py --demo
```

### Version and compatibility

The source here is version **0.3.0.post1**, which has the same package code as 0.3.0. The same version is public on the Environments Hub as [`cangultekn/beancount-ledger`](https://app.primeintellect.ai/dashboard/environments/cangultekn/beancount-ledger); the Hub copy carries an earlier README. The package pins `verifiers==0.3.1` and uses its legacy **v0** workflow. It does not support v1. [Compatibility details](docs/REFERENCE.md#compatibility).

## Environment coverage

| Task set | What is in it |
|---|---|
| Bookkeeping workflows | 91 tasks across ten company-months |
| Clean-month checks | Four tasks on two of the same company-months: two with nothing to fix, two with a single error |
| Cash application, authored | Eleven variants across four other company-months |
| Cash application, generated | 96 groups of two variants each, released for development use |
| Bank reconciliation, generated | 1,400 tasks checked under the author's key: 1,000 train, 200 eval, 200 hard |

The first three rows are the **106 authored tasks**. They are public demonstrations and tests, not 106 independent held-out samples: tasks built on the same company share its facts. Split and average by company, never by task.

The workflows are bank reconciliation, accounts payable, receivables, bank-feed categorization, expenses, payroll, sales tax, fixed assets, intercompany transfers, and month-end close. [Full task matrix and split rules](docs/REFERENCE.md#hand-authored-workflow-tasks).

### The generated cash-application population

The package includes a generator for cash-application tasks and one released set of them, `cash-application-development-2`. It has 96 groups of two variants, 32 groups for each of three questions:

- Does a payment that came without a remittance advice exceed the invoices named in its bank reference?
- Is a credit note larger than the customer's open invoices can absorb?
- Does a remittance advice leave part of the payment unassigned?

The two variants in a group differ in exactly one authored fact: in one the answer is yes, in the other it is no.

*Released* means that an installed package can generate and serve these tasks under your own key. *Development* means that they are not a held-out test: **this generator's evaluation split has not been opened**.

Without calling a model, all 192 variants passed seven validation checks and were served through the real entry point. [Population record](reviews/cash_application_development_population_2026-09-13_replacement.md) · [installed-package check](reviews/installable_serving_check_2026-09-14/) · [technical details](docs/REFERENCE.md#the-generated-cash-application-population).

What this generator claims, stated exactly:

> A versioned, keyed cash-application generator with a frozen development population, deterministic accounting checks, golden-artifact validation and signed-manifest serving under the recorded repository runtime. No model performance, difficulty, training benefit or generalization beyond the development templates has been established.

The key protects how a task was generated. It does not hide the accounting: the package contains the code that rebuilds a task's register from its public files.

## Evaluation evidence

Each result belongs to the task and scorer version it was measured on. Model names are the names requested from the provider. Missing outcomes are left missing.

- **[Fixed-panel study](reviews/arms_confirm1v4.md):** four requested Mistral model names on six generated bank-reconciliation tasks, under three settings (tokens allowed per turn, and whether earlier reasoning is sent back to the model) and with two repeats. Of 144 planned episodes, 143 ran and 138 were valid. The [squares at the top](#beancount-ledger) show the fully correct ledgers over all settings. The first two names may be one served model; see [Known limits](#known-limits).
- **Bank-reconciliation screens:** on [paired variants of authored company-months](reviews/wa1b_screen_2026-09-08.md), four models scored 1.0 in all 16 episodes. On [ten authored tasks](reviews/qwen_authored_calibration_2026-09-08.md), `qwen3.5-27b` scored 1.0 in seven episodes and lost three to a quota; `qwen3-30b-a3b-instruct-2507` averaged 0.18 over ten, with no full success; `qwen3-8b` had one 1.0 and three zeros, and lost six episodes to provider or client errors.
- **Cash-application screens:** two on the authored variants ([three episodes](reviews/cash_application_screen_2026-09-10.md), [six episodes](reviews/cash_application_six_variant_screen_2026-09-11.md)) and [one on the generated population](reviews/cash_application_generated_screen_2026-09-13.md). Each used one model and one attempt per task. On the authored variants, eight of nine planned episodes were scored: six full successes and two partial scores. The generated screen is **incomplete**: of twelve planned episodes, nine were scored, one was lost to a provider quota and two were never started. Seven were full successes. The other two had a correct ledger but left invoices raised that month out of the register.
- **[Cold adjudication](reviews/cash_application_adjudication_2026-09-10.md):** two models answered five authored cases from the public files and an answer format. Neither had been used in the authored cash-application screens; a dated version of one of them was later the model in the generated screen. Seven of their ten answers matched the reference exactly. The other three only listed an extra zero-amount line, which the scorer ignores.
- **[Sample transcripts](outputs/evals/):** four `vf-eval` episodes of one model on `bank_recon_001`, all scored 1.0.
- **[Evidence index](reviews/README.md) and [release attestation](reviews/RELEASE_ATTESTATION.md):** dated records, scorer audits and release provenance.

## Known limits

- **No training result.** The published records contain no model trained on this environment. They do not show a training benefit, a failure rate or a difficulty level.
- **The authored tasks are public, and some models already solve them.** Use them to try the environment, not to rank strong models.
- **The generated cash-application tasks come from three templates.** The 96 groups are not 96 independent examples.
- **No practising accountant's sign-off is recorded for any task.** The three newest company-months had an AI plausibility review only, and that review is not published here. The register's scoring weights are engineering choices, not accountant-approved.
- **The fixed-panel study may cover three models, not four.** Almost every response to a `devstral-2512` request, and every response to a `mistral-medium-2508` request, came back under the name `mistral-medium-3-5`. Do not read those two rows as a comparison of two models.
- **The fixed-panel study used earlier versions:** bank generator 8 and episode contract 2 (the versioned rules of an episode). For bank tasks the current ones are 9 and 4, so the same task selectors now name different tasks. The commit it ran on is no longer in this repository, because the history was rewritten on 4 September 2026.
- **The evaluation pack's self-check passes only on Python 3.12, and only from a copy outside a checkout.** [Known issue](docs/evaluation_pack/PACK.md#setup).
- **No verifiers v1 support.**

## Engineering details

- **Reproducibility:** pinned dependencies, versioned episode contracts, and recorded result digests.
- **Adversarial checks:** hand-written attacks with fixed expected outcomes, and generated attacks checked against a separate reward calculation that shares only the parser and the payee rule with the scorer. CI runs a fast set. The larger sweeps over generated worlds are separate scripts that CI does not run.
- **Tests:** [39 suites](tests/run_all.py), run by CI on Linux (Python 3.11, 3.12 and 3.13) and Windows (3.12).
- **Package contents:** the wheel ships `beancount_ledger/` only. Tests, evidence records and the walkthrough stay in this repository.

## Try it and report what you find

If you evaluate accounting agents or build task graders, start with the local walkthrough. Useful feedback includes an unclear input, a scorer disagreement, or a reproducible model failure. [Open an issue](https://github.com/gultekinhasancan79/beancount-ledger/issues/new/choose) with the task ID, source commit, reproduction steps, and expected versus actual result. [Contribution guide](CONTRIBUTING.md).

Built by [Hasancan Gültekin](https://github.com/gultekinhasancan79) on [Prime Intellect's verifiers](https://github.com/PrimeIntellect-ai/verifiers). [Email](mailto:gultekinhasancan79@gmail.com) · [LinkedIn](https://linkedin.com/in/can79).
