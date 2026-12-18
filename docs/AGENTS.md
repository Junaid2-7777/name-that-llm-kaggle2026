# Agent instructions for Name That LLM

Read [state.json](state.json) first. Resolve its paths from `docs/`. Use the [task index](README.md#find-the-right-document) to open only the relevant sections. For project status, follow the user's latest instructions and update stale state explicitly. For competition requirements consult [Kaggle](reference/competition.md). A historical observation or proposed experiment cannot change either.

## Current scope

- **Private local and zero-cost Kaggle work are authorized.** On December 18 the user authorized private notebooks, necessary private uploads, free GPU runs and up to five scoring attempts per day. Check remaining team quota and previous attempts before each submission. Keep spending at zero. Preserve privacy, attribution and competition compliance.
- **Aim for 0.950 final private balanced accuracy.** The inclusive minimum is **0.752**. Matching it leaves the objective open. Use the [score rules](evaluation.md#score-decisions) before claiming progress.
- Use the ChatGPT extension in Vivaldi for webpage checks. Save downloads to `$HOME/Downloads/` on this workstation. Verified project downloads may move to ignored `docs/inputs/`. Check there first. Keep private runs under ignored `docs/outputs/`. Check available archives, accelerator quota and private local resources before assuming they exist in a fresh clone.
- Keep tracked work inside `docs/`. Keep competition records, reconstructed prompts, row predictions, credentials, weights and private scripts out of Git. For local work use ignored `docs/local/` and verify ignore coverage before writing. Do not send competition text to external services.

## How to resume

1. Read `phase`, `verified_team_results` and `next_task`. A null result means unknown. Open `next_task.instructions` and its listed inputs. If the user asks about something else, follow that request.
2. Check the working tree and preserve unrelated edits. Use [reference](reference/competition.md) for rules and original sources, [evidence](evidence/final-stack.md) for measurements and limits, and [winning](winning/README.md) for proposals. Keep the dates and populations attached to numbers.
3. Update the [dataset register](data-sources.md) for every planned source, access request, download and training decision. Record measurements in the document that owns the topic. Keep the handoff short. When a decision changes, update [state.json](state.json) and affected summaries together. Only enter an own verified result with the evidence specified in [evaluation.md](evaluation.md#record-a-result).
4. Validate JSON, relative links, heading anchors and scope. Check staged paths, `git diff --cached --check` and the diff for restricted material. For periodic commits verify **both** Git identities are `Junaid2-7777` with the approved repository email (see commit `d3e7224`). Stage exact paths, push the working branch and verify the remote commit.
5. Report what changed, what remains unverified and the next unresolved decision. Keep numeric progress, final placement and eligibility separate.
