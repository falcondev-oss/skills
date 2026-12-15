---
name: council
description: Run each review or subagent dispatch on a council of models from three providers. Use when the user says "council".
---

# Council

The council replaces one subagent with one delegate per member. The task, its brief and the way you handle the result stay as the calling skill describes them (for example the reviews in `$implement-pr` step 5).

## Members

Unless the user names other members:

- Opus 5.5, medium reasoning effort
- GPT 6.3 Astra, medium reasoning effort
- Gemini 4 Neon, medium reasoning effort

## Dispatch

1. Call `orchestrator_capabilities` to resolve each member to a provider and model. When a member is unavailable, report it to the user and stop: a substitute is not the council.
2. For each dispatch, start one `delegate_task` per member, all in parallel, each with the same brief. When the brief runs a skill, give the skill name and the path to its `SKILL.md`, so a harness without the skill can still read it.
3. Each delegate's completion is your wake signal. Verify its findings while the others still run, and edit files only after every delegate that reads the same checkout has finished.

## Feedback

Merge the members' findings per dispatch: the same issue from several members is one finding. Then handle each finding as the calling skill says. Agreement between members is a signal, not a verdict: verify every finding against the code, including one that only a single member raised.

A re-dispatch goes to the members whose findings drove a fix, each with its own prior findings and your verdicts. Round caps count rounds of the dispatch, not delegates.
