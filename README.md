# Cloud Posture Dashboard

A simple way to view and filter misconfigurations across multiple cloud accounts.

**Live prototype:** https://agent-6b1805685667c690e32--curious-klepon-5b661c.netlify.app/

---

## The problem

Cloud security teams watch dozens of accounts and thousands of config findings. Most posture
tools dump all of that into one long list and call it a dashboard. You end up scrolling and
filtering by hand before you can figure out what actually matters. The real question a
security engineer opens the tool to answer is simple:

> What's exposed right now, who owns it, and how do I narrow down to the handful of things
> I should look at this morning?

This prototype tries to answer that in under a minute. The idea is to pull findings from
many accounts into one place, then let someone filter down from "everything" to a short,
owned, prioritized list without writing a query.

A few things shaped the design:

- Filtering is done with dropdowns and clicks, not a query language.
- The stat cards at the top are filters themselves. Critical and unowned are one click away.
- The same issue usually shows up in several accounts. Grouping lets you see it as one
  problem with a blast radius instead of five separate rows.
- Ownership gets its own column. Findings without an owner are the biggest slowdown in
  triage, so they're easy to spot and easy to filter.
- Clicking a row opens a side panel with the actual policy and remediation steps, so you
  don't have to jump to the console just to judge how bad something is.

---

## Who this is for

**Priya, a cloud security engineer.** She's on a four-person security team at a mid-size
SaaS company, looking after around 40 AWS accounts plus some Azure and GCP. Every morning
she opens the posture tool to figure out what to chase, sends findings to the teams that own
them, and reports trends to her manager.

What she wants: a way to separate real risk from noise quickly, to know who owns a finding,
and to end up with a short list she can defend. She's comfortable with CLIs and JSON, but
she doesn't want to write a query just to see her own findings.

What gets in her way: findings with no owner attached, the same problem repeated across
accounts, and having to export to a spreadsheet just to filter things.

What a good day looks like: she opens the dashboard, clicks critical and unowned, sees it's
actually three distinct issues spread across nine accounts, and has a shortlist to work
from. All in under a minute.

There are two other people worth designing for but not optimizing for. Marcus, the security
lead, cares about trends and aggregate numbers by account and team. Dana, a platform
engineer, just wants to see the findings assigned to her team with clear steps to fix them.

---

## What's in v1

**Filtering**
- Six stat cards at the top: critical, high, medium, low, unowned, total. Each one is a
  filter.
- Dropdowns for cloud, account, severity, owner, and finding type, plus a search box that
  covers findings, resources, accounts, and IDs. Press `/` to focus search.
- Active filters show up as chips you can remove one at a time, so you always know why the
  list is short.

**Handling many accounts**
- Group by account, severity, or type. When the same misconfiguration shows up in several
  accounts, you see it as one row with a count and a small dot strip showing the severity
  mix.

**Ownership**
- "Unassigned" is shown in a bright accent color, not gray. There's a dedicated unowned
  filter, and "Assigned to me" is one click away.

**Looking at a finding without leaving**
- Clicking a row opens a side panel with the actual misconfigured policy JSON (the dangerous
  parts highlighted), remediation guidance, and a link to the deeper investigation workflow.

**Bulk actions**
- Checkboxes with a sticky bar at the bottom: assign owner, suppress, or export. Suppressing
  requires a note, which becomes the audit trail entry.

**Saved for later:** saved views, custom severity overrides, MTTR trend charts, and syncing
with the ticket system.

---

## How I prioritized

I ranked features by how many people would use them, how often, and how much effort they
took. A feature made v1 only if it removed a step from the morning triage loop, or if it
directly answered "what's exposed, who owns it, how do I narrow."

| Priority | Feature | Why it made v1 |
|---|---|---|
| High | Faceted filters, search, chips | This is the whole point. Without it, the tool is just an inventory. |
| High | Clickable stat cards | Cheapest win. Turns the two most common queries into single clicks. |
| High | Owner column and unowned filter | The biggest bottleneck Priya described. Cheap to add and routes findings faster. |
| Medium | Group by account / severity / type | Matters a lot at 40+ accounts. Without it, duplicates flood the list. |
| Medium | Side panel with evidence | Stops the context switch to the console just to judge severity. |
| Medium | Age color-coding and sorting | Lets you tell new findings from ones that have been sitting for weeks. |
| Low | Bulk select and assign/suppress | Useful, but only once the list is trustworthy enough to act on in bulk. |

What I left out on purpose: trend charts, custom dashboards, and saved views. Those matter
to Marcus, the security lead, but they don't help Priya get through her morning. Shipping
them first would mean optimizing for reporting over actually fixing things.

---

## How I'd measure success

I'd look at three things: whether people use it, whether it changes what they do, and
whether it improves outcomes. The targets below are for the first 90 days, measured against
a baseline captured before launch.

**Adoption**
- 80% or more of daily-active security engineers use the dashboard as their first posture tool.
- Median time to first filter under 15 seconds, which tells us the stat cards are discoverable.
- Group-by used in at least 40% of sessions, which tells us the multi-account problem is real.

**Behavior change**
- Time to shortlist (landing to a filtered list of ten or fewer owned findings) under 60
  seconds.
- Findings with an owner assigned within 7 days: from around 60% today to 85% or higher.
- At least 70% of triage sessions start from a filtered view instead of the full list.
- 100% of accepted-risk closures go through the dashboard, not through side channels.

**Outcomes**
- Median age of open critical and high findings drops 30% from baseline.
- MTTR for critical findings under 72 hours.
- At least 50% of findings get resolved without leaving the side panel, by day 90. That one
  is a proxy for "was the evidence enough," and it tells us whether to invest more in the
  panel or make the hand-off to triage faster.

**Things I'd watch to make sure nothing goes wrong**
- False-suppression rate (findings reopened after being suppressed) under 5%.
- Filter abandonment (sessions that end with no filters applied and no rows opened) under
  10%. That one catches any regressions in discoverability.

All of this is measurable with event logging on filter apply and remove, stat card clicks,
group-by toggles, row and panel opens, and bulk actions. Join those to the finding lifecycle
(assigned, suppressed, resolved) on the backend and you have everything you need.

---

## Running it locally

No build step, no dependencies. It's one HTML file.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

---

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The whole prototype. Self-contained, no dependencies. |
| `README.md` | This document. |

The data is mocked in a JavaScript array. Swapping it for a real findings feed shouldn't
require touching the UI layer. Companion pieces for this project (Alert Triage Workflow and
IAM Permissions Explorer) build on the same severity and ownership model.
