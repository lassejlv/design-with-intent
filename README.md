# Design with intent

An agent skill for designing and reviewing interfaces around what people are trying to do.

Ask an agent to build an account menu and you'll probably get Profile, Settings, Billing and Log out. If people mostly open that menu to silence notifications before client calls, **Pause notifications for 1 hour** deserves a spot at the top.

## Install

```sh
npx skills add lassejlv/design-with-intent
```

## Try it

Tell the agent which screen you're working on, who uses it and what they need to do.

> Use $design-with-intent to design onboarding for a task tracker used by small agencies. A project lead just signed up to get one client project under control with a few teammates.

Before building, the agent writes a short **intent brief** for each screen or flow.

| Intent brief | First-run onboarding |
| --- | --- |
| **Why** | Just signed up to get one client project under control. |
| **How** | Create that project and get the first tasks into it. |
| **Next** | Invite the two or three people working on it. |
| **Cut** | The feature tour and the empty dashboard landing. |
| **Assumed** | Most sign-ups arrive with one specific project in mind. |

`Assumed` is the line to check. If most people sign up just to look around, the flow should start somewhere else.

In a codebase, the agent first reads the data model, routes and analytics events, and notes where each answer came from. Only what the project doesn't say ends up in `Assumed`.

## Small changes

> Use $design-with-intent to add a sort dropdown to our task list.

A single element gets one line of intent instead of a full brief, plus a short list of what the agent cut.

## Review an existing interface

> Use $design-with-intent to review our task detail screen. Before reassigning a task, a project lead needs to check the project deadline and see who has time this week.

The agent flags structural problems first, then explains what to change and why. Here, it might suggest showing the deadline beside the project name and each teammate's workload in the assignee picker.

Read the [full Tally example](references/example.md) or explore the [skill instructions](SKILL.md).
