# Design with intent

An agent skill for designing and reviewing interfaces around what people are trying to do.

Ask an agent to build an account menu and you'll probably get Profile, Settings, Billing and Log out. If people mostly open that menu to silence notifications before client calls, **Pause notifications for 1 hour** deserves a spot at the top.

## Install

```sh
npx skills add lassejlv/design-with-intent
```

## Try it

Tell the agent which screen you're working on, who uses it and what they need to do.

> Use $design-with-intent to design onboarding for a task tracker used by small agencies. A project lead just signed up to get a client project underway with two teammates.

Before building, the agent writes a short **intent brief** for each screen or flow.

| Intent brief | First-run onboarding |
| --- | --- |
| **Why** | Get a client project organised before the team joins. |
| **How** | Name the project and add the first few tasks. |
| **Next** | Invite the two teammates working on it. |
| **Cut** | The feature tour and the empty dashboard. |
| **Assumed** | The lead already knows which tasks to add. |

What if the lead only has a project name? Requiring a task list would block the invitation. Make task entry optional so the team can plan together.

## Review an existing interface

> Use $design-with-intent to review our task detail screen. Before reassigning a task, a project lead needs to check the project deadline and see who has time this week.

The agent flags structural problems first, then explains what to change and why. Here, it might suggest showing the deadline beside the project name and each teammate's workload in the assignee picker.

Read the [full Tally example](references/example.md) or explore the [skill instructions](SKILL.md).
