Cloud Posture Dashboard

A centralized dashboard to view, filter, prioritize, and assign cloud security misconfigurations across AWS, Azure, and GCP environments.

Live Prototype: "View Dashboard" (https://agent-6b1805685667c690e32--curious-klepon-5b661c.netlify.app/)

---

1. The Problem

Cloud security teams monitor dozens of accounts and thousands of configuration findings. Most posture tools present these findings in long lists, leaving engineers to manually filter through the noise before identifying what actually matters.

The real question a security engineer needs answered is simple:

«What's exposed right now, who owns it, and how do I narrow it down to the handful of things I should look at this morning?»

This project explores how a centralized cloud posture dashboard can make that process faster.

The goal is to bring findings from multiple cloud accounts into one place and help security engineers move from an overwhelming list to a short, prioritized, actionable list without writing queries.

Design principles

- Simple filtering: Use dropdowns, search, and clicks instead of a query language.
- Actionable overview: Stat cards double as filters, making critical and unassigned findings immediately accessible.
- Multi-account visibility: Group similar misconfigurations to understand their impact across accounts.
- Clear ownership: Make unassigned findings easy to identify and route to the right people.
- Context without switching tools: Show configuration evidence and remediation guidance inside the finding detail panel.

---

2. Who Is This For?

Primary persona: Priya — Cloud Security Engineer

Priya works on a four-person security team at a mid-size SaaS company. She manages around 40 AWS accounts, along with Azure and GCP environments.

Every morning, she opens the posture dashboard to identify security issues, assign findings to the responsible teams, and report important risks to her manager.

What she needs:

- A quick way to separate real risks from noise.
- Visibility into who owns each finding.
- A short list of issues to investigate and prioritize.
- Enough context to understand a finding without switching between cloud consoles.

What slows her down:

- Findings without an assigned owner.
- The same misconfiguration appearing across multiple accounts.
- Unclear responsibility between security and platform teams.
- Exporting data to spreadsheets just to filter it.

A good day: Priya opens the dashboard, clicks Critical and Unassigned, identifies three distinct issues affecting nine accounts, and assigns them to the appropriate engineers — all in under a minute.

Secondary personas

Persona| Primary need
Marcus — Security Lead| Risk trends, account-level summaries, and team performance
Dana — Platform Engineer| Findings assigned to her team, with clear investigation and remediation steps

---

3. What's in V1?

Filtering and Search

- Six interactive stat cards: Critical, High, Medium, Low, Unassigned, and Total.
- Dropdown filters for cloud provider, account, severity, owner, and finding type.
- Search across finding titles, resources, accounts, and finding IDs.
- Press "/" to focus the search box.
- Removable filter chips to show which filters are currently active.

Multi-Account Management

- Group findings by account, severity, or finding type.
- View similar misconfigurations across multiple accounts as grouped findings.
- Display the number of affected accounts and severity distribution.
- Reduce duplicate rows and make the wider impact easier to understand.

Ownership and Assignment

- Dedicated owner column for every finding.
- Highlight unassigned findings.
- Filter by unassigned findings or select Assigned to Me.
- Assign and reassign findings to team members.
- Support bulk assignment for multiple findings.

Finding Investigation

Clicking a finding opens a side panel containing:

- Finding description and severity.
- Cloud provider, account, and affected resource.
- Misconfigured policy or configuration evidence in JSON.
- Relevant security rule or compliance context.
- Recommended remediation steps.
- Assignment and status information.
- Link to the deeper investigation workflow or cloud console.

Bulk Actions

- Select multiple findings using checkboxes.
- Assign findings to an engineer.
- Suppress findings with a mandatory reason.
- Export selected findings.

Suppression requires a note, which becomes part of the audit history.

---

4. Proposed System Architecture

The current prototype uses mock findings stored in a JavaScript array. The proposed production version would connect to cloud security services, collect findings through a backend, normalize the data, and expose it through APIs.

The architecture has three main layers:

1. Cloud integrations: Collect findings from AWS, Azure, and GCP.
2. Backend services: Process, normalize, store, and manage findings.
3. Frontend: Display findings and allow users to investigate, filter, and assign work.

High-Level Architecture

flowchart TD
    A[AWS Security Hub / AWS Config]
    B[Azure Defender for Cloud]
    C[GCP Security Command Center]

    A --> D[Event Ingestion Layer]
    B --> D
    C --> D

    D --> E[Backend API - FastAPI]
    E --> F[Finding Normalization]
    F --> G[Risk Evaluation & Deduplication]
    G --> H[(PostgreSQL Database)]

    H --> I[Dashboard API]
    I --> J[React / Next.js Dashboard]

    E --> K[Notification Service]
    K --> L[In-App Notifications]
    K --> M[Email Notifications]

    N[Scheduled Background Jobs] --> E
    J <--> O[WebSockets / SSE]

Conceptual production architecture. The integrations and backend services shown here are proposed, not currently connected to the live prototype.

Cloud Provider Integrations

The platform would use existing security services provided by each cloud provider instead of building its own scanning infrastructure.

Cloud| Security service| Supporting event/data service
AWS| AWS Security Hub| AWS Config, Amazon EventBridge
Azure| Microsoft Defender for Cloud| Azure Resource Graph, Event Grid
GCP| Security Command Center| Pub/Sub

AWS

- AWS Security Hub provides centralized security findings.
- AWS Config helps evaluate resource configurations.
- EventBridge forwards relevant security events to the backend.

Azure

- Microsoft Defender for Cloud provides security recommendations and alerts.
- Azure Resource Graph retrieves information about cloud resources.
- Event Grid forwards relevant events.

GCP

- Security Command Center provides security findings across projects.
- Pub/Sub can deliver finding events to the backend.

Connecting Customer Accounts

Customers would connect their cloud environments through a guided onboarding workflow.

1. An administrator selects a cloud provider.
2. The platform displays the required connection instructions.
3. The customer grants access using the provider's supported identity and permission model.
4. The backend verifies the connection.
5. Findings start flowing into the dashboard.

Proposed authentication models:

- AWS: Cross-account IAM role with narrowly scoped permissions.
- Azure: Service principal or managed identity.
- GCP: Service account or workload identity.

The initial integration should be read-only. The platform needs permission to retrieve findings and resource information, not to modify customer infrastructure.

Credentials and tokens should be securely handled, encrypted where stored, and protected using least-privilege access.

Backend Processing Workflow

When a finding arrives, the backend would:

1. Receive the finding from the cloud provider.
2. Convert it into a common internal data format.
3. Identify the provider, account, resource, severity, and finding type.
4. Check for existing records to avoid duplicate findings.
5. Store or update the finding in PostgreSQL.
6. Apply internal risk and prioritization rules.
7. Trigger notifications when necessary.
8. Make the updated finding available through the dashboard API.

A common data model allows the frontend to work consistently regardless of the original cloud provider.

Proposed Technology Stack

Component| Suggested technology| Purpose
Frontend| React / Next.js| Dashboard and user interface
Backend| Python / FastAPI| API and business logic
Database| PostgreSQL| Findings, users, assignments, and history
Background jobs| Celery + Redis| Scheduled processing and verification
Event processing| EventBridge, Event Grid, Pub/Sub| Cloud event ingestion
Live updates| WebSockets / SSE| Real-time dashboard updates
Authentication| OAuth / SSO| User authentication and access control

These are proposed production technologies, not dependencies of the current HTML prototype.

---

5. Assignment and Notification Workflow

Finding a security issue is only half the job. Someone needs to take responsibility for fixing it.

The assignment system connects findings to the engineers or teams responsible for the affected resources.

Assignment Flow

flowchart TD
    A[Finding Detected] --> B[Security Engineer Investigates]
    B --> C[Select Responsible Engineer]
    C --> D[Assign Finding]
    D --> E[Backend Updates Owner]
    E --> F[Record Assignment History]
    F --> G[Create Notification]
    G --> H[Engineer Receives Notification]
    H --> I[Finding Appears in My Tasks]
    I --> J[Engineer Investigates and Fixes]
    J --> K[Verify Remediation]
    K --> L[Mark as Resolved]

Example Assignment

Field| Value
Finding| Publicly accessible S3 bucket
Finding ID| CSPM-1041
Severity| Critical
Assigned to| Rahul Sharma
Role| Cloud Security Engineer
Assigned by| Priya

After assignment:

1. The backend updates the finding's owner.
2. The assignment event is recorded.
3. An in-app notification is created.
4. An optional email notification is sent.
5. The finding appears in Rahul's My Tasks section.

Notification System

Notifications are generated by the backend rather than being simulated only in the frontend.

A notification can contain:

- Finding title and ID.
- Severity and cloud provider.
- Affected account or resource.
- Name of the person who assigned it.
- Direct link to the finding.

Additional notification events can include:

- New critical security findings.
- Finding reassignment.
- Overdue task reminders.
- Status changes.
- Escalations to team leads.

Assignment notifications should normally reach the assigned engineer. Critical security alerts can be sent to the wider security team based on notification settings.

User Roles

Role| Permissions
Admin| Manage users, cloud connections, permissions, and settings
Security Lead| View findings, assign work, and monitor team workload
Security Engineer| Investigate findings and manage assigned work
Platform Engineer| View and update findings assigned to their team

Access should be controlled by role and organisation-level permissions.

Finding Lifecycle

Open → Assigned → In Progress → Pending Review → Resolved

Findings can be reopened if the issue returns or remediation is unsuccessful.

The system should maintain a history of ownership changes, status updates, and user actions.

Proposed Database Tables

Table| Purpose
Users| User profiles, email addresses, and roles
Cloud Accounts| Connected AWS, Azure, and GCP accounts
Findings| Finding details, evidence, severity, and status
Assignment History| Previous and current owners and assignment changes
Notifications| Recipient, message, read status, and timestamp
Audit Logs| Important user and system actions

---

6. Keeping Findings Up to Date

Cloud configurations change constantly. A finding that exists today may be fixed tomorrow, while new issues can appear at any time.

The platform would use two complementary approaches.

Event-driven updates

When a cloud provider reports a new or updated finding, the event is forwarded to the backend and processed. The dashboard receives updates through WebSockets or Server-Sent Events.

Scheduled verification

Background jobs periodically retrieve findings and verify their current state. This helps catch missed events and confirms whether previously reported issues have actually been resolved.

The system should not mark a finding as resolved simply because an engineer clicks a button. Where possible, remediation should be verified against the actual cloud resource configuration.

---

7. Implementation Roadmap

Rather than building all cloud integrations, notifications, and reporting features at once, I'd start by making one complete workflow work reliably.

Phase| Scope| Goal
1| Dashboard UI and common finding model| Establish the core experience
2| AWS Security Hub and AWS Config integration| Ingest real security findings
3| FastAPI backend and PostgreSQL| Replace hardcoded data with persistent records
4| Authentication, user roles, and assignment| Make findings actionable across teams
5| In-app notifications and email alerts| Notify engineers when work is assigned
6| Live updates and scheduled verification| Keep findings current
7| Azure and GCP integrations| Expand to multi-cloud environments
8| Audit logs and reporting| Support larger teams and production usage

AWS is a sensible starting point. Once the ingestion pipeline and common finding model work, adding Azure and GCP becomes an integration task rather than a complete redesign.

---

8. Product Prioritization

Features were prioritized based on user frequency, impact on the morning triage workflow, and implementation effort.

Priority| Feature| Why it matters
High| Faceted filters, search, and chips| Makes large finding lists manageable
High| Clickable stat cards| Turns common queries into single clicks
High| Owner column and unassigned filter| Addresses a major triage bottleneck
Medium| Group by account, severity, or type| Helps manage findings across many accounts
Medium| Side panel with evidence| Reduces context switching
Medium| Age colour-coding and sorting| Highlights findings that have been open for weeks
Medium| Assignment and notifications| Routes findings to the people responsible
Low| Bulk select and assign/suppress| Useful once the finding data is trustworthy

Deliberately Out of Scope for V1

- Saved views.
- Custom severity overrides.
- MTTR trend charts.
- Ticket-system synchronisation.
- Advanced reporting dashboards.

These features can be added later. The first priority is making finding ownership, investigation, and remediation work reliably.

---

9. Success Metrics

The following targets are proposed for the first 90 days after launch, measured against a baseline captured before implementation.

Adoption

- 80% or more of daily-active security engineers use the dashboard as their first posture tool.
- Median time to first filter is under 15 seconds.
- Group-by is used in at least 40% of sessions.

Behaviour Change

- Time to shortlist: under 60 seconds from landing on the dashboard to a filtered list of ten or fewer owned findings.
- Findings assigned within seven days: improve from around 60% to at least 85%.
- At least 70% of triage sessions start from a filtered view.
- 100% of accepted-risk closures go through the dashboard.
- At least 99% of eligible assignment notifications are successfully delivered.

Outcomes

- Median age of open Critical and High findings drops by 30%.
- Mean time to remediate critical findings stays under 72 hours.
- At least 50% of findings are resolved without leaving the side panel by day 90.

Guardrails

- False-suppression rate stays under 5%.
- Filter abandonment stays under 10%.
- Duplicate finding rate remains low.
- Failed assignment notifications are monitored and retried.

These metrics can be measured through event logging on filter application, stat card clicks, group-by changes, finding opens, assignments, notifications, and bulk actions.

Joining these events to the finding lifecycle on the backend helps measure whether the product actually improves remediation rather than simply displaying security information.

---

10. Current Prototype vs. Production Architecture

The current prototype demonstrates the product experience. It does not yet have live cloud integrations or a production backend.

Capability| Current prototype| Proposed production version
Dashboard and filtering| Working with mock data| Connected to backend API
Search and grouping| Working with mock data| Uses real findings
Finding detail panel| Demonstrates intended experience| Displays provider evidence and remediation
Ownership| Demonstrated in UI| Persisted in database
Assignment| UI-level demonstration| Backend updates ownership and history
Notifications| Not connected| In-app and optional email
AWS, Azure, GCP| Mock findings| Real provider integrations
Live updates| Not connected| Event-driven updates
Audit history| Demonstrated conceptually| Persistent audit logs

The production architecture described above is the proposed next step. It requires cloud accounts, appropriate permissions, backend services, authentication, and persistent storage.

---

11. Running Locally

The current prototype is a single HTML file with no build step or external dependencies.

git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html

---

12. Repository Structure

cloud-posture-dashboard/
│
├── index.html
└── README.md

File| Description
"index.html"| Complete self-contained frontend prototype
"README.md"| Product overview, design decisions, and proposed architecture

The current findings are mocked in a JavaScript array. The intention is to replace that data source with a backend API while keeping the dashboard experience largely unchanged.

Companion projects — Alert Triage Workflow and IAM Permissions Explorer — build on the same severity, ownership, and investigation model.

---

13. References

Official cloud provider documentation:

- "AWS Security Hub" (https://docs.aws.amazon.com/securityhub/)
- "AWS Config" (https://docs.aws.amazon.com/config/)
- "Microsoft Defender for Cloud" (https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- "Azure Resource Graph" (https://learn.microsoft.com/en-us/azure/governance/resource-graph/)
- "Google Cloud Security Command Center" (https://cloud.google.com/security-command-center/docs)

---

Final Thoughts

I wanted to approach this as more than another cloud security dashboard.

The value isn't just showing a team that thousands of misconfigurations exist. It's helping them understand which issues matter, how widely they affect the environment, who should take responsibility, and whether the problem has actually been fixed.

The prototype focuses on making that first triage decision quick. The proposed architecture takes the same idea into a multi-cloud environment where findings, ownership, notifications, and remediation can be managed in one place.