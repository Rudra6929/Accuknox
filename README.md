# Cloud Posture Dashboard

A simple way to view, filter, prioritize, and assign misconfigurations across multiple cloud accounts.

**Live prototype:** https://agent-6b1805685667c690e32--curious-klepon-5b661c.netlify.app/

---

## The problem

Cloud security teams monitor dozens of accounts and thousands of configuration findings. Most posture tools dump all of that into one long list and call it a dashboard. Engineers end up scrolling and filtering manually before they can figure out what actually matters.

The real question a security engineer opens the tool to answer is simple:

> What's exposed right now, who owns it, and how do I narrow it down to the handful of things I should look at this morning?

This prototype is designed to answer that in under a minute. The idea is to bring findings from multiple cloud accounts into one place, then let someone filter down from everything to a short, owned, prioritized list without writing a query.

A few things shaped the design:

- Filtering is done with dropdowns and clicks, not a query language.
- The stat cards at the top are filters themselves. Critical and unowned findings are one click away.
- The same issue can appear in several accounts. Grouping lets you see it as one problem with a wider blast radius instead of five separate rows.
- Ownership gets its own column. Findings without an owner are easy to spot and filter.
- Clicking a row opens a side panel with the policy, evidence, and remediation steps, so you don't have to jump to the cloud console just to judge how serious something is.

---

## Who this is for

**Priya, a cloud security engineer.**

She's on a four-person security team at a mid-size SaaS company, looking after around 40 AWS accounts along with some Azure and GCP environments.

Every morning she opens the posture tool to understand what needs attention, sends findings to the teams that own them, and reports important trends to her manager.

What she wants:

- A quick way to separate real risks from noise.
- Visibility into who owns each finding.
- A short list of issues she can investigate and defend.
- Enough context to understand a finding without switching between multiple cloud consoles.

She's comfortable with CLIs and JSON, but she doesn't want to write a query just to see her team's findings.

What gets in her way:

- Findings with no owner attached.
- The same problem appearing across multiple accounts.
- Unclear responsibility between security and platform teams.
- Having to export data to a spreadsheet just to filter it.

A good day looks like this: she opens the dashboard, clicks Critical and Unassigned, and sees three distinct issues affecting nine accounts. She assigns them to the right engineers and has a clear shortlist to work from, all in under a minute.

There are two other people worth designing for, but they aren't the primary focus.

- **Marcus, the security lead:** Cares about trends, risk exposure, account-level summaries, and team performance.
- **Dana, the platform engineer:** Wants to see the findings assigned to her team, understand why they matter, and get clear steps to fix them.

---

## What's in v1

### 1. Filtering and search

- Six stat cards: Critical, High, Medium, Low, Unassigned, and Total.
- Dropdown filters for cloud provider, account, severity, owner, and finding type.
- Search across finding titles, resources, accounts, and finding IDs.
- Press `/` to focus the search box.
- Active filters appear as removable chips, so users can always see why the list is narrowed down.

### 2. Handling multiple accounts

- Group findings by account, severity, or finding type.
- Similar misconfigurations across accounts can be viewed together.
- Grouped rows show the number of affected accounts and a small severity breakdown.
- This helps engineers understand the wider impact instead of treating every occurrence as an unrelated problem.

### 3. Ownership and assignment

- Every finding has an owner field.
- Unassigned findings are highlighted so they don't get overlooked.
- Engineers can filter by unassigned findings or select Assigned to Me.
- Individual findings can be assigned or reassigned to team members.
- Bulk assignment is available when several findings need to go to the same person.

### 4. Investigating a finding

Clicking a finding opens a side panel containing:

- Finding description and severity.
- Cloud provider, account, and affected resource.
- Misconfigured policy or configuration evidence in JSON.
- The relevant security rule or compliance context.
- Recommended remediation steps.
- Assignment and status information.
- A link to the deeper investigation workflow or relevant cloud console.

The goal is to give engineers enough information to make a decision without constantly switching tools.

### 5. Bulk actions

- Select multiple findings using checkboxes.
- Assign them to an engineer.
- Suppress findings with a mandatory reason.
- Export selected findings.

Suppression requires a note, which is recorded in the audit history. This helps distinguish an accepted risk from an issue that was simply ignored.

---

## How the system would work

The current prototype uses a JavaScript array containing mock findings. In a production version, the dashboard would sit on top of a backend that collects findings from different cloud providers, standardizes the data, and makes it available through a common API.

The architecture is designed around three main parts:

1. Cloud provider integrations collect security findings.
2. The backend processes, stores, and manages those findings.
3. The frontend displays the data and lets users investigate and assign work.

### 1. Cloud provider integrations

The platform would connect to AWS, Azure, and Google Cloud using their existing security services rather than trying to recreate their entire scanning infrastructure.

**AWS**
- AWS Security Hub provides centralized security findings.
- AWS Config helps identify and evaluate resource configuration issues.
- Amazon EventBridge can forward new or updated findings to the backend.

**Microsoft Azure**
- Microsoft Defender for Cloud provides security recommendations and alerts.
- Azure Resource Graph helps retrieve information about cloud resources.
- Azure Event Grid can be used to forward relevant events.

**Google Cloud**
- Security Command Center provides security findings across Google Cloud projects.
- Pub/Sub can be used to deliver finding events to the backend.

The idea is to use the security information already available in each provider and bring it into one consistent dashboard.

### 2. Connecting customer cloud accounts

A customer would connect their cloud environment through a guided onboarding flow.

The connection process would look something like this:

1. An administrator selects a cloud provider.
2. The platform provides the required connection instructions.
3. The customer grants access using the provider's supported identity and permission model.
4. The backend verifies the connection.
5. The platform starts receiving findings from the connected accounts.

For example:

- AWS: Cross-account IAM role with narrowly scoped permissions.
- Azure: Service principal or managed identity.
- GCP: Service account or workload identity.

The initial integration should be read-only. The platform needs permission to retrieve security findings and resource information, not permission to modify customer infrastructure.

Credentials and tokens must be protected, encrypted where stored, and handled using secure authentication practices. Access should follow the principle of least privilege.

### 3. Backend and data processing

The backend acts as the central layer between cloud providers and the dashboard.

A possible implementation would use:

| Component | Suggested technology | Responsibility |
|---|---|---|
| Frontend | React / Next.js | Dashboard, filters, finding details |
| Backend API | Python / FastAPI | Business logic and API endpoints |
| Database | PostgreSQL | Findings, users, assignments, history |
| Background processing | Celery + Redis | Scheduled scans and background jobs |
| Event processing | EventBridge, Event Grid, Pub/Sub | Receiving cloud events |
| Live updates | WebSockets or Server-Sent Events | Updating the dashboard |
| Authentication | OAuth / SSO | User login and access control |

These are proposed technologies, not dependencies of the current HTML prototype.

When a finding arrives, the backend would:

1. Receive the finding from the cloud provider.
2. Convert it into a common internal format.
3. Identify the cloud account, resource, severity, and finding type.
4. Check whether the finding already exists to avoid duplicates.
5. Store or update the finding in PostgreSQL.
6. Apply any internal risk or prioritization rules.
7. Notify the relevant users or security team when necessary.

This common data model is important because AWS, Azure, and GCP represent findings differently. The dashboard should not need separate filtering logic for every provider.

### 4. A common finding structure

Each finding would be stored using a consistent structure, regardless of its source.

For example:

| Field | Description |
|---|---|
| finding_id | Unique internal finding ID |
| source_finding_id | Original ID from the cloud provider |
| cloud_provider | AWS, Azure, or GCP |
| account_id | Cloud account or project |
| resource_id | Affected resource |
| title | Finding title |
| description | What is wrong |
| severity | Critical, High, Medium, or Low |
| finding_type | Misconfiguration category |
| evidence | Relevant configuration or policy data |
| remediation | Recommended fix |
| assigned_to | Current owner |
| assigned_by | User who made the assignment |
| status | Open, Assigned, In Progress, or Resolved |
| first_seen | When the issue was first detected |
| last_seen | Most recent detection time |

The frontend would consume this common structure through the backend API.

That means the UI can remain largely independent of whether the data originally came from AWS, Azure, or GCP.

---

## Assignment and notification workflow

Finding an issue is only half the job. Someone needs to take responsibility for fixing it.

The assignment system connects security findings to the engineers or teams responsible for the affected resources.

### How assignment works

1. Priya opens a finding.
2. She selects an engineer from the team member list.
3. She assigns the finding and optionally sets a due date.
4. The backend updates the finding's owner and records who assigned it.
5. A notification is created for the assigned engineer.
6. The finding appears in that engineer's My Tasks section.

For example:

**Finding:** Publicly accessible S3 bucket  
**Finding ID:** CSPM-1041  
**Severity:** Critical  
**Assigned to:** Rahul Sharma, Cloud Security Engineer  
**Assigned by:** Priya, Security Engineer

Rahul receives an in-app notification and, if email notifications are enabled, an email as well.

The notification would contain:

- Finding title and ID.
- Severity and cloud provider.
- Affected account or resource.
- Name of the person who assigned it.
- A direct link to open the finding.

### Notification system

Notifications should be generated by the backend, not just displayed by the frontend.

A basic notification flow would be:

1. An assignment is submitted.
2. The backend saves the new owner.
3. An assignment event is recorded.
4. A notification is created for the assigned user.
5. The user sees it in the notification centre.
6. An optional email notification is sent.

The same system can later support:

- New critical finding alerts.
- Finding reassignment notifications.
- Overdue task reminders.
- Status change notifications.
- Escalations to a team lead.

Assignment notifications should normally go to the assigned engineer. Critical security alerts can be sent to the wider security team, depending on the organisation's notification settings.

### User roles and dashboards

| Role | What they can do |
|---|---|
| Admin | Manage users, cloud connections, permissions, and settings |
| Security Lead | View all findings, assign work, monitor team workload |
| Security Engineer | Investigate findings and manage assigned work |
| Platform Engineer | View and update findings assigned to their team |

A user should only see or modify information permitted by their role and organisation's access policies.

### Finding lifecycle

A finding should have a clear lifecycle so the team knows what is happening at every stage.

**Open → Assigned → In Progress → Pending Review → Resolved**

If the issue appears again or the fix is not effective, it can be reopened.

The system should maintain an assignment and status history, including who changed the owner, who updated the status, and when the change happened.

### Suggested database tables

| Table | Purpose |
|---|---|
| Users | User profiles, email addresses, and roles |
| Cloud Accounts | Connected AWS, Azure, and GCP accounts |
| Findings | Finding details, evidence, severity, and status |
| Assignment History | Previous and current owners, assignment changes |
| Notifications | Recipient, message, read status, and timestamp |
| Audit Logs | Important user and system actions |

Keeping assignment history and audit logs separate from the current finding record makes it easier to understand what happened over time.

---

## Keeping findings up to date

Cloud configurations change constantly. A finding that exists today may be fixed tomorrow, while a new issue can appear at any time.

The platform should use two complementary approaches:

**Event-driven updates**

When a cloud provider reports a new or updated finding, the event is forwarded to the backend and processed. The dashboard can then receive the update through WebSockets or Server-Sent Events.

**Scheduled verification**

Background jobs periodically retrieve findings and verify their current state. This helps catch missed events and confirms whether previously reported issues have actually been resolved.

This is particularly important for critical findings. The dashboard should not mark an issue as resolved just because an engineer clicked a button. It should ideally verify the resource's current configuration through the cloud provider.

---

## How I'd prioritize the implementation

I would avoid trying to build all three cloud integrations, the notification system, and the reporting layer at once.

The first goal should be to make one complete workflow work reliably.

| Phase | What gets built | Why |
|---|---|---|
| Phase 1 | Dashboard UI, common finding model, filters, and search | Establish the core experience |
| Phase 2 | AWS Security Hub and AWS Config integration | Get real security findings into the dashboard |
| Phase 3 | FastAPI backend and PostgreSQL storage | Replace hardcoded data with persistent records |
| Phase 4 | User authentication, roles, and assignment | Make findings actionable across a team |
| Phase 5 | In-app notifications and email alerts | Ensure assigned users know when work reaches them |
| Phase 6 | Live updates and scheduled verification | Keep the dashboard current |
| Phase 7 | Azure and GCP integrations | Expand to multi-cloud environments |
| Phase 8 | Audit logs, reporting, and operational improvements | Support larger teams and production use |

The AWS integration is a sensible starting point. Once the ingestion pipeline and common finding model work, adding Azure and GCP becomes an integration task rather than a complete redesign.

---

## How I prioritized the product features

I ranked features by how many people would use them, how often they would use them, and how much effort they would take.

A feature made v1 if it removed a step from the morning triage loop or directly answered: "What's exposed, who owns it, and how do I narrow it down?"

| Priority | Feature | Why it made v1 |
|---|---|---|
| High | Faceted filters, search, and chips | Without these, the tool is just an inventory |
| High | Clickable stat cards | Turns common queries into single clicks |
| High | Owner column and unassigned filter | Addresses one of the biggest triage bottlenecks |
| Medium | Group by account, severity, or type | Helps when the number of accounts grows |
| Medium | Side panel with evidence | Reduces the need to switch to the cloud console |
| Medium | Age colour-coding and sorting | Helps identify findings that have been sitting for weeks |
| Medium | Assignment and notifications | Makes sure findings reach the people responsible for fixing them |
| Low | Bulk select and assign/suppress | Useful once the list is trustworthy enough for bulk actions |

What I left out for now: saved views, custom severity overrides, MTTR trend charts, and ticket-system synchronisation.

These are useful features, particularly for Marcus and the management team, but they don't solve the immediate morning triage problem. I'd rather make finding ownership and remediation work reliably before adding more reporting features.

---

## How I'd measure success

I'd look at three things: whether people use it, whether it changes what they do, and whether it improves outcomes.

The targets below are for the first 90 days, measured against a baseline captured before launch.

### Adoption

- 80% or more of daily-active security engineers use the dashboard as their first posture tool.
- Median time to first filter under 15 seconds.
- Group-by used in at least 40% of sessions.

### Behaviour change

- Time to shortlist: landing on the dashboard to a filtered list of ten or fewer owned findings, under 60 seconds.
- Findings with an owner assigned within seven days: from around 60% to 85% or higher.
- At least 70% of triage sessions start from a filtered view instead of the full list.
- 100% of accepted-risk closures go through the dashboard, not through side channels.
- Assignment notifications successfully delivered for at least 99% of eligible assignment events.

### Outcomes

- Median age of open Critical and High findings drops by 30% from baseline.
- Mean time to remediate (MTTR) for critical findings stays under 72 hours.
- At least 50% of findings get resolved without leaving the side panel, by day 90. This is a proxy for whether the evidence and remediation guidance are sufficient.

### Things I'd watch to make sure nothing goes wrong

- False-suppression rate (findings reopened after being suppressed) stays under 5%.
- Filter abandonment (sessions that end with no filters applied and no rows opened) stays under 10%.
- Duplicate finding rate stays low.
- Assignment notifications that fail to reach their intended users are monitored and retried.

These metrics can be measured through event logging on filter application and removal, stat card clicks, group-by changes, row and panel opens, assignments, notifications, and bulk actions.

Joining these events to the finding lifecycle on the backend gives a much better picture of whether the product is actually helping teams fix issues, rather than simply displaying them.

---

## Current prototype vs. production version

It's important to separate what works in the current prototype from what is part of the proposed production architecture.

| Capability | Current prototype | Production version |
|---|---|---|
| Dashboard and filtering | Working with mock data | Connected to backend API |
| Search and grouping | Working with mock data | Uses real findings |
| Finding detail panel | Demonstrates the intended experience | Displays provider evidence and remediation |
| Ownership | Demonstrated in the UI | Persisted in the database |
| Assignment | UI-level demonstration | Backend updates ownership and assignment history |
| Notifications | Not connected to a notification service | In-app and optional email notifications |
| AWS, Azure, GCP | Mock findings | Real provider integrations |
| Live updates | Not connected | Event-driven updates |
| Audit history | Demonstrated conceptually | Persistent and searchable audit logs |

The current prototype is a single HTML file with no backend or external dependencies. It demonstrates the product experience, not a live cloud security integration.

The production architecture described above is the proposed next step. It would require cloud accounts, appropriate permissions, backend services, authentication, and persistent storage.

---

## Running it locally

No build step or dependencies are required for the current prototype.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

---

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The complete self-contained frontend prototype |
| `README.md` | Product overview, design decisions, and proposed architecture |

The current data is mocked in a JavaScript array. The intention is to replace that data source with a backend API while keeping the dashboard experience largely unchanged.

Companion pieces for this project — Alert Triage Workflow and IAM Permissions Explorer — build on the same severity, ownership, and investigation model.

---

## Final thought

I wanted to approach this as more than another cloud security dashboard.

The value isn't just showing a team that thousands of misconfigurations exist. It's helping them understand which issues matter, how widely they affect the environment, who should take responsibility, and whether the problem has actually been fixed.

The prototype focuses on making that first triage decision quick. The proposed architecture takes the same idea into a multi-cloud environment where findings, ownership, notifications, and remediation can all be managed in one place.
