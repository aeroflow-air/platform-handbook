# LinkedIn: Agent skills in practice, checking the skills and the defaults

| | |
|---|---|
| **Title** | Agent skills in practice: how CI checks the skills, and whether the defaults are used |
| **Date** | 19 Dec 2026 |
| **Status** | draft, not yet published |
| **Related** | [ADR-0023](../decisions/0023-central-agent-skills.md), [blog post (site-customer #28)](https://github.com/aeroflow-air/site-customer/pull/28), [diagram (site-customer #29)](https://github.com/aeroflow-air/site-customer/pull/29), [previous LinkedIn draft: agent skills](2026-11-22-linkedin-agent-skills.md) |
| **Image** | The Excalidraw diagram from the post: [agent-skills-checks.svg](https://aeroflow-air.github.io/site-customer/images/engineering/agent-skills-in-practice/agent-skills-checks.svg). Upload a PNG export with the post. |

**LinkedIn post:** <!-- TODO: replace with the LinkedIn post URL once published -->

---

## Post body (no link)

I deleted three of our default agent skills from a service repo, and the CI check that guards them stayed green.

Not a bug. The check proves the copied skills match what the repo's .agent-skills.yaml says it wants. If the file says "skills: default", dropping a default skill fails the PR. If someone swaps that for a shorter list, the check agrees with the shorter list.

I cloned svc-gate-allocation and ran the check locally, one change at a time:

- default skill deleted: fails
- platform skill hand-edited: fails
- excluded skill left behind: fails
- squad skill named aeroflow-*: fails
- "skills: default" swapped for a one-skill list: passes
- AGENTS.md rewritten: passes

So the build enforces the defaults a repo declares. Whether it declares the defaults, and whether AGENTS.md still says the right things, is left to review. CODEOWNERS lists those files, but code owner review isn't required, and the skills check isn't a required check yet.

The code is guarded separately, by the build: ServiceDefaults analysers, observability and health tests, and domain purity tests. A skills check only proves what the agent reads.

The lesson for me: be precise about which question each green check answers.

If you run shared agent guidance across repos, how do you know teams are still on the defaults, rather than a version they've quietly trimmed?

#PlatformEngineering #DevOps #AI #GitHubActions

---

## First comment (post straight after publishing)

Full write-up, including the diagram and the table of what the check catches: https://aeroflow-air.github.io/site-customer/engineering/agent-skills-in-practice-checking-the-defaults/

---

## Engagement checklist

- Hook: the first two lines open with a concrete, honest result (three default skills deleted, check still green), before the "see more" fold.
- Angle: follows on from the 22 Nov agent skills post but doesn't repeat it. That draft covered the audit, ownership and rollout; this one is about what the CI check proves and where it stops.
- Link: none in the body, so no link card. The blog URL goes in the first comment.
- Visual: attach the diagram PNG (6560 x 4040, crisp). It shows the platform source, the service repo, both PR checks and the review-only gap.
- Format: short paragraphs and a short list, UK English, no hype.
- Close: one specific question for people running shared agent guidance.
- Hashtags: 4, consistent with earlier AeroFlow posts (#PlatformEngineering #AI #GitHubActions plus #DevOps).
- Timing: a weekday morning, Tuesday to Thursday 08:00 to 09:00 UK time. The next window is Tuesday 22 December 2026, though it falls in Christmas week, so Tuesday 5 or Wednesday 6 January 2027 may reach more people.
