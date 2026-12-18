# Agent instructions for Name That LLM

Start with [state.json](state.json). Resolve its paths from `docs/`. The user's latest instructions determine the task. If the phase is paused, keep training and submissions paused until the user resumes them. For an unrelated question, open only the relevant entry in the [task index](README.md#find-the-right-document).

## Current scope

- **Private local and zero-cost Kaggle work are authorized.** The scope covers private notebooks, necessary private uploads, free GPU runs and up to five scoring attempts per team per day. Verify actual team quota and previous attempts before submitting. A prior day's allowance or an editor's version count cannot establish remaining quota. Default spending is zero. The [private API pilot](plan.md#api-keys-and-compute) had a separate budget. Preserve privacy, attribution and [competition compliance](reference/competition.md).
- **Aim for 0.950 final private balanced accuracy.** The inclusive minimum is **0.752**. Matching it leaves the objective open. Use the [score rules](evaluation.md#score-decisions) before claiming progress.
- Use the ChatGPT extension in Vivaldi for webpage checks. The user also allowed direct download confirmations for project files. Save downloads to `$HOME/Downloads/` on this workstation. Verified project downloads may move to ignored `docs/inputs/`. Check there first. Keep private runs under ignored `docs/outputs/`. Check available archives, accelerator quota and private local resources before assuming they exist in a fresh clone.
- Keep tracked work inside `docs/`. Keep competition records, reconstructed prompts, row predictions, credentials, weights and private scripts out of Git. For local work use ignored `docs/local/` and verify ignore coverage before writing. Do not send competition text to external services.

## How to resume

1. Read `phase`, `verified_team_results`, `last_check` and `next_task`. Null means unknown. Follow `next_task.instructions` and use its inputs as needed. Do not read the entire archive to recover the current task.
2. Check the working tree and preserve unrelated edits. Confirm changing facts at their source. Treat the [team submissions](evidence/kaggle.md#team-submissions), [external evaluations](evidence/kaggle.md#external-reader-results), [official timeline](reference/competition.md#dates-to-plan-around) and [dataset register](data-sources.md) as separate records. The [strategy documents](winning/README.md) describe proposals.
3. Record each result once in the relevant evidence section. Refresh the matching fields in [state.json](state.json), including the observation time, and remove completed steps from [the plan](plan.md#next-experiment). Follow [the score policy](evaluation.md#record-a-result). Never turn a projection or external validation into a team score. Keep historical experiments dated and link to later decisions. Track planned, requested, downloaded, fitted and rejected sources in the register.
4. Validate JSON, relative links, heading anchors and scope. Check staged paths, `git diff --cached --check` and the diff for restricted material. For periodic commits verify **both** Git identities are `Junaid2-7777` with the approved repository email (see commit `d3e7224`). Stage exact paths, push the working branch and verify the remote commit.
5. Report what changed, what remains unverified and the next unresolved decision. Keep numeric progress, final placement and eligibility separate.
