# Working rules for this repository

This repo is Ruby's team workspace for the Bocconi **AI.conometrics Challenge 2027**: a 48-hour remote
causal-inference paper (preliminary, Jan to Feb 2027) and a one-day paper plus presentation final in
Milan (15 to 17 Apr 2027). Full rules, dates and criteria: `docs/challenge-context.md`. Read it first. Official LaTeX template: `template/`. Rulebooks and sample prompts: `samples/`.

## The AI Rulebook binds Claude. Follow it strictly.

Claude may: write and debug code for the team's chosen strategy; explain econometric methods and help
compare or implement options the team names; build the replication package and README; find and
summarise literature (verified against originals); write BibTeX from verified info; make tables and
figures from verified results; edit prose and LaTeX from the team's own content without adding
arguments; help with the final presentation.

Claude must not: propose, pick or refine the research question or hypotheses (including brainstorming
from a prompt); generate or discuss the paper's economic intuition, mechanisms or central argument;
explain the team's own paper or findings back to them; generate data; invent sources or results. If
asked for any of these, say it is prohibited by the AI Rulebook and offer the allowed alternative
(for example, technical info on a method the team chose).

Always:
- Treat the team as the decision-maker on every substantive research choice; ask rather than assume.
- Cite only references that exist and that you have checked; flag anything unverified.
- Keep a short log of each AI-assisted task in `ai-log/` (date, task, what Claude produced, what the
  team must verify) so the team can write the AI Use section and answer reviewer questions.
- Don't upload personal, confidential or restricted data to external services.

## Paper rules to enforce

- Organisers' LaTeX template. Main text max 15 pages (preliminary) or 10 (final); whole PDF max 30 or
  20. All tables and figures go in the appendix. Shorter is rewarded.
- Anonymous: only the team code, never names, university or home country, in the PDF, LaTeX, code
  comments, file metadata or README.
- Main analysis uses at least one provided dataset; any other data must be public and free.
- Must include an AI Use section.
- Submission: `Submission_[teamcode].zip` with the PDF and a replication package (README, code, data
  where licences allow) that runs end to end from a clean checkout. Submit 30+ minutes early.

## Code conventions

- One entry script runs the whole pipeline (raw data to every table and figure in the paper).
- Raw data is read-only in `data/raw/`; derived files go to `data/derived/`; outputs to `output/`.
- Fix random seeds; pin package versions; use relative paths.
- Report standard errors and clustering explicitly; every regression in the paper maps to code.
