# AI.conometrics Challenge 2027: project context

Sources: the challenge site (economicsocietybocconi.org/aiconometricschallenge and its subpages),
the Preliminary Round Rulebook, the Final Round Rulebook and the AI Rulebook, read on 18 Dec 2026.
Where this file and an official rulebook disagree, the rulebook wins. Re-check the rulebooks before
each round, since they may be updated.

## What it is

An econometrics research competition run by Bocconi's AI for Social Sciences (AISS) Lab and
Undergraduate School with the Economic Society for Bocconi Students (ESBS). It is billed as the first
econometrics competition built around the *responsible* use of AI. Each round gives a broad applied
economics prompt; the team picks an original question, builds an identification strategy, works with
data, runs robustness checks and writes a short causal-inference paper. A well-motivated null result
is a valid result.

Contacts: ai.conometrics@unibocconi.it (competition, submissions, irregularities),
as.economicsociety@unibocconi.it (ESBS).

## Eligibility

- Teams of exactly 3, all from the same university (no exchange students), at an institution in a
  Council of Europe member state.
- 3rd/4th-year BSc or MSc students only. No PhD students. One team per student.
- No limit on teams per university, but at most 3 teams per university advance to the final.
- No participation fee.

## Key dates

| When | What |
|---|---|
| 15 Jan 2027, 23:59 CET | Registration closes (pick the preliminary slot at registration) |
| 16 Jan to 17 Feb 2027 | Remote preliminary: one of five 48-hour slots |
| Early March 2027 | Preliminary results; up to 10 teams advance |
| Thu 15 Apr 2027 | Milan: check-in, opening event, keynote, aperitivo |
| Fri 16 Apr 2027 | Final research round, own room at Bocconi, early morning to late night |
| Sat 17 Apr 2027 | Paper judging; all teams prep slides; top 5 present in Aula Franceschi; awards |

Bocconi covers 2 hotel nights (15 to 17 Apr), the welcome cocktail and Friday meals. Travel, visas and
other meals are on the team.

Prizes so far: a dedicated call for submission to the Bocconi Economic Journal and a Refine.ink
premium subscription.

## Preliminary round (remote, 48 hours)

- The 48 hours start when the prompt email arrives. Different slots get different prompts.
- Submit by replying to the prompt email (to ai.conometrics@unibocconi.it) with
  `Submission_[teamcode].zip`. Aim to submit at least 30 minutes early. Late papers are not judged.
- ZIP contents: the paper as PDF, plus a replication package (README, all code, all datasets
  allowed by their licences). The package must run; replication failures can be penalised.
- Use the organisers' LaTeX template (copy in `template/`: 12pt article, natbib + apalike,
  booktabs/threeparttable, title page with logo and `Team #`, double-spaced body, references, then a
  "Figures and Tables" section holding every float).
- **Length:** main text (introduction to conclusions) max 15 pages; whole document max 30 pages.
  Shorter is rewarded. Front page, table of contents, AI use section, appendix and references don't
  count toward the 15. **All tables and figures go in the appendix.**
- Suggested sections: Introduction, Data, Theoretical framework (if any), Empirical methods,
  Results, Robustness and limitations, Conclusions, AI use, Appendix.
- Judging: anonymous reviewers (BEJ reviewers, ESBS alumni, Bocconi PhDs, pre-docs) score 1 to 10;
  ranked by average. Ties: highest single grade, then higher lowest grade.

## Final round (Milan)

- Prompt arrives by email on Friday 16 April at a fixed start time; submit `Submission_[teamcode].zip`
  (PDF + replication package) by replying to that email before the fixed end time.
- **Length:** main text max 10 pages; whole document max 20 pages. Tables and figures in the appendix.
- No communication between teams and no external help during the research round.
- Bocconi faculty score each paper 1 to 10; top 5 by total present on Saturday afternoon.
- Every team prepares slides Saturday morning before knowing if it advanced. Selected teams must send
  the deck within 1 hour of the selection email.
- Presentation: max 15 minutes talk, max 25 minutes on stage including Q&A, judges may interrupt.
  No slide template or count, but **the talk must not add anything that isn't in the paper.**
  Scored on clarity, handling questions, and covering the main results in time.

## Evaluation criteria (both rounds, most important first)

1. **Economic question:** relevant, original, clearly motivated, positioned in the literature.
2. **Econometric technique:** a written formal model, clearly identified coefficients of interest,
   explicit identification assumptions, clear tables with alternative specifications.
3. **Intuition:** quality of explanation, honest limitations, alternative explanations consistent
   with the same evidence.
4. **Robustness and heterogeneity.**
5. **Graphs and tables:** correct, suited to the method, informative, readable.
6. **Replication package:** quality and completeness.
7. **Writing:** clear, concise, direct about the central message.

Non-significant results are not penalised. Significant results from indefensible methods are.

## Data rules

- The main analysis must use **at least one provided dataset**.
- Other data is fine if it is public and free to access, within its terms.
- No data that needs a university subscription or licence, unless the organisers supplied it.
- The Data section must say how each dataset was used.
- Respect redistribution limits in the replication package; ask the organisers about restricted data.

## Anonymity and integrity

- The paper and all files (LaTeX included) carry only the team's numeric code: no names, university
  or country of origin. A country as a research subject is fine.
- Cite every borrowed idea, method, dataset and text. No reuse of any member's previous written work
  or results. General-purpose code and libraries are fine.

## AI Rulebook (this governs how Claude may help)

**Only AI tools, plans and features that the organisers expressly authorise before registration
opens may be used.** Check that Claude is on that list before relying on it in a round.

Allowed (with human review):
- Writing, debugging and improving code that implements the team's chosen strategy and data work.
- Technical information on econometric methods, and comparing or implementing options *the team*
  has identified. The team formulates and justifies identification assumptions itself.
- Building the replication package, README and run instructions, and checking it runs.
- Finding literature and helping summarise or organise it, verified against the originals.
- BibTeX entries from verified information.
- Producing and formatting tables and graphs from verified results, following the team's decisions.
- Editorial help: drafting or rewriting prose from the team's content, structure, LaTeX, layout,
  without adding new arguments.
- Help building the final-round presentation.

Prohibited:
- Generating, selecting or developing the research question or central hypotheses, including asking
  for ideas from the competition prompt.
- Generating or discussing the paper's economic intuition, central argument or mechanisms.
- Fully AI-generated data (multiple imputation and similar are fine).
- Asking AI to explain the team's own paper, choices or findings.
- Invented sources, observations or results; hiding AI use or borrowed work; rewording to disguise a
  prohibited contribution.
- Anything in the paper the team can't understand, justify and explain on its own.

Obligations:
- Review every AI output; every substantive research decision stays with the team.
- Verify facts against sources, numbers against data and code, and that every reference exists and
  says what it is cited for.
- Check data provenance, definitions, units, merges, missing values and sample restrictions; check
  tables and figures match the output and that the replication package reproduces them.
- Don't upload personal, confidential or restricted data unless rights and tool terms allow it.
- The paper's **AI Use section** names each tool, what it was used for and how the team checked it
  (or states that no AI was used). It isn't graded.
- Keep records of relevant prompts, outputs and the checks done, enough to explain AI use if a human
  reviewer asks.
- Report AI-related security incidents or anomalies to the organisers immediately and pause.

Enforcement: organisers build a benchmark of AI-suggested research questions and reviewers may
compare papers against it. Prose is not screened for AI authorship. AI does not grade. The amount of
permitted AI use does not change the score.

## What the sample prompts look like

Two sample preliminary prompts are in `samples/prompts/` (Tourism, Labour). Each one:
- asks for **one clearly defined causal question** in a broad area, explicit about the identifying
  variation, with defended identifying assumptions;
- opens with 3 to 4 literature strands as examples (you don't have to follow them);
- lists data: sometimes a dataset distributed to teams (the Labour prompt ships an INPS 7.5% worker
  sample, Italy 2005 to 2017, worker-contract spells), replication packages of cited papers, and public
  sources (the Tourism prompt lists Inside Airbnb, MappaRoma, Rome's SUAP business register);
- requires at least one dataset from its Data section to be integral to the analysis.

So the 48 hours reward a pipeline that can quickly load, clean and merge unfamiliar admin or scraped
data, and run standard designs (DiD and event studies, IV, RD, panel fixed effects) with clean tables.

Note: the site's "Sample Papers" link currently serves an older draft of the preliminary rulebook,
not papers. That draft was stricter in places (disqualification for broken replication or reused prior
work; dropping highest and lowest reviewer scores) and looser on university-licensed data. Go by the
current rulebook in `samples/rulebooks/`.

## Still to collect

- The list of authorised AI tools, once the organisers publish or send it.
- The General Regulations (Articles 4, 5, 7, 8, 9 are referenced for accessibility, data/technical
  incidents, late submission, complaints and plagiarism); not linked on the site yet.
- The team's preliminary slot and team code once registered.
