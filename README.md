# Company OS starter

Nine layers, nine files, one process. Companion to "Build Your Company OS in Two Weeks" (Ordinary AI, part 2).
Status: DRAFT template. Every file is pre-filled with one sample process, supplier invoice approval. Replace the sample with your own process.

## How to use

1. Copy this folder into a private repo. Keep it private. No secrets, passwords or API keys in any file.
2. Pick ONE process. The sample is invoice approval. Yours might be refunds, onboarding or reorders.
3. Overwrite the sample values. Keep the file names.
4. Run the test at the bottom of each file. Pass it before you start the next layer.
5. Give an agent a real task with this repo loaded. When it goes wrong, fix the file, not the prompt.

Check that every YAML file still parses:

    python3 -c "import glob,yaml; [yaml.safe_load(open(f)) for f in glob.glob('*.yaml')]; print('ok')"

## Build order

| Week | Layers | Files |
|------|--------|-------|
| 1 | 1 Objective, 2 Semantic, 3 Source of truth | objectives.md, glossary.yaml, metrics.yaml, systems.yaml |
| 2 | 4 Process, 5 Decision, 6 Authority | processes/, decision-rights.yaml, decisions/log.md, permissions.yaml |
| After | 7 Memory, 8 Role, 9 Feedback | state/ledger.md, roles.yaml, evals/checks.md |

Week 2 runs draft-only: the agent drafts, a human executes. Widen the leash only after a month of drafts goes out unedited.

## Layers and tests

| # | Layer | File | Pass/fail test |
|---|-------|------|----------------|
| 1 | Objective | objectives.md | An agent can tell whether an action helps or hurts. |
| 2 | Semantic | glossary.yaml, metrics.yaml | Two agents return the same number for the same metric. |
| 3 | Source of truth | systems.yaml | A conflict between two systems resolves without a human. |
| 4 | Process | processes/ | An agent runs the process from the file alone. |
| 5 | Decision | decision-rights.yaml, decisions/log.md | A lenient approver can't happen: the threshold says no. |
| 6 | Authority | permissions.yaml | The agent can't act beyond its scope. |
| 7 | Memory | state/ledger.md | A fresh agent resumes where the last one stopped. |
| 8 | Role | roles.yaml | Every task has exactly one owner. |
| 9 | Feedback | evals/checks.md | A changed definition gets flagged. |

## Rules

- Anything an agent can't undo needs a named human's sign-off.
- Enforce scope in tools and credentials, not in prompts.
- One process first. A 40-agent company OS that never ships helps no one.
