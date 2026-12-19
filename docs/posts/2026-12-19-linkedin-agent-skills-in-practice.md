# LinkedIn: Agent skills in practice, checking the skills and the defaults

| | |
|---|---|
| **Title** | Agent skills in practice: how CI checks the skills, and whether the defaults are used |
| **Date** | 19 Dec 2026 |
| **Status** | draft, not yet published |
| **Angle** | How agent workflows are handled across repos, following the Excalidraw diagram (revised from the "deleted three skills" hook at Tony's request) |
| **Related** | [ADR-0023](../decisions/0023-central-agent-skills.md), [blog post (site-customer #28)](https://github.com/aeroflow-air/site-customer/pull/28), [diagram (site-customer #29)](https://github.com/aeroflow-air/site-customer/pull/29), [previous LinkedIn draft: agent skills](2026-11-22-linkedin-agent-skills.md) |
| **Image** | The Excalidraw diagram from the post: [agent-skills-checks.svg](https://aeroflow-air.github.io/site-customer/images/engineering/agent-skills-in-practice/agent-skills-checks.svg). Upload a PNG export with the post. |

**LinkedIn post:** <!-- TODO: replace with the LinkedIn post URL once published -->

---

## Post body (no link)

Give every repo its own AI agent instructions and, within a few months, you have copies that disagree.

That's what I found on AeroFlow Air, my platform built in public. The same conventions block had been copied into four repos, and some of it was already out of date.

Here's how I'm handling agent workflows across the repos now. The diagram shows the whole setup.

One versioned source
- The platform team owns one repo, agent-skills. Each skill is a short Markdown file for one task: adding an endpoint, adding a queue consumer, wiring OpenTelemetry, writing a decision record, starting a new service.
- default-set.txt lists the skills every repo gets by default. Releases are tagged, like any dependency.

Pinned in each service repo
- .agent-skills.yaml pins a release and says skills: default. Anything that doesn't apply is an explicit exclusion, with the reason next to it.
- The skills are synced into .claude/skills/. The platform's aeroflow-* skills sit next to the squad's own skills, which the sync never touches.
- A short AGENTS.md holds the non-negotiables for that repo.

Checked on every pull request
- sync-agent-skills.yml fails the PR if a platform skill was hand-edited, a declared default is missing, or a squad skill uses the reserved aeroflow- prefix.
- Once a week, the same workflow looks for a newer release and prepares a bump.

The code is guarded separately
- Skills guide the agent. They don't prove the code is right.
- build-and-test does that, with the ServiceDefaults analysers and the observability, health and domain purity tests.

The honest gap
- The drift check trusts what .agent-skills.yaml declares, and it doesn't read AGENTS.md. Changes to the pin or AGENTS.md still rely on CODEOWNERS review for now.

How are you keeping AI agent instructions and skills consistent across your repos?

#PlatformEngineering #DevOps #AIAgents #GitHubActions

---

## First comment (post straight after publishing)

The full write-up, with the diagram and what the drift check does and doesn't catch:
https://aeroflow-air.github.io/site-customer/engineering/agent-skills-in-practice-checking-the-defaults/

---

## Engagement checklist

- Hook: the first two lines name a problem most teams with several repos will recognise (copied agent instructions that drift), before the "see more" fold.
- Angle: a walkthrough of how agent workflows are handled across repos, in the same order as the diagram: one versioned source, the pin in each repo, the PR check and weekly bump, the separate code guards, and the honest gap. The 22 Nov draft covered why skills exist and who owns them; this one covers how the workflow runs day to day.
- Link: none in the body, so no link card. The blog URL goes in the first comment.
- Visual: attach the diagram PNG (6560 x 4040, crisp).
- Format: short labelled sections with bullets, UK English, no hype.
- Close: one specific question about keeping agent instructions and skills consistent across repos.
- Hashtags: 4 (#PlatformEngineering #DevOps #AIAgents #GitHubActions).
- Timing: a weekday morning, Tuesday to Thursday 08:00 to 09:00 UK time. The next window is Tuesday 22 December 2026, though it falls in Christmas week, so Tuesday 5 or Wednesday 6 January 2027 may reach more people.
- Accuracy note: the weekly bump pushes its branch, but on 23 November it couldn't open the PR because the organisation doesn't let Actions create pull requests, so the bump PRs were opened by hand. The post says "prepares a bump" rather than "opens a bump PR" for that reason.
