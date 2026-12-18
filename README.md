# Jarvoss solutions

These examples come from the Jarvoss workflow template catalogue (31 solutions, one JSON file each).

- **Daily "what's next?"**: Each weekday: emails needing a reply, GitHub review requests, failed Actions, pending Jarvoss approvals and failed runs, in one notification.
- **Draft email replies**: Finds unanswered threads, drafts replies, and (optionally) sends them only after you approve each one.
- **Weekly GitHub pull request**: Reads closed issues, updates weekly-summary.md on a new branch and opens a pull request. Never merges.
- **Saved prompt library**: Save a prompt you explicitly choose; Jarvoss classifies and tags it so you can search it later.
- **Website change monitor**: Checks a page against its last checkpoint and notifies you only when something meaningful changed.
- **Worker invitation**: Sends an expiring invitation link, reminds after three days and tracks pending, accepted, expired or revoked.
- **Lead follow-up**: A new enquiry arrives: classify service and location, draft a response, label it and follow up if the lead goes quiet.
- **Worker onboarding**: Invites a worker, collects details, requests licence, insurance and white card, reminds incomplete workers and tells the manager when ready.
- **Onboard people from Gmail**: Finds people in matching Gmail messages, skips anyone already invited, and (after you approve the list) sends each a personal secure onboarding link from the template you choose.
- **Quote follow-up**: Finds quotes you sent that have had no reply, drafts reminders (sent only on approval) and notifies you when a quote is accepted.
- **Supply ordering**: Requests prices from suppliers, compares their replies, asks you to approve the best one, emails the purchase order and reminds you to check delivery.
- **Invoice checking**: Reads a supplier invoice from email, extracts fields, checks for duplicates, matches a purchase order and creates a DRAFT bill in Xero with the source attached.
- **Find customer validation prospects**: Find and qualify businesses from public sources for a target industry and operating region.
- **Prepare customer validation drafts**: Verify published business activity and professional contact details, then prepare one Gmail draft for each eligible company.
- **Review customer validation results**: Refresh reply evidence and compare industries and email variants in Runs.
- **Watch GitHub for leads**: Daily: reads open issues in repositories you choose and records the ones that match your ICP as leads. Nothing is posted or sent.
- **Watch Reddit mentions for leads**: Receives signed keyword-monitor webhooks (the redditapis.com scheme) and records matching posts as leads. Nothing is posted.
- **Draft outreach to new leads**: Weekdays: prepares drafts for the best new leads that have a contact address, within your daily limit and never to anyone on the do-not-contact list. Sending needs your approval on every message. In mock mode nothing reaches Gmail.
- **Honour opt-out requests**: When someone replies asking not to be contacted, they go on the do-not-contact list at once, for every flow.
- **Gmail reply and follow-up**: Send an approved message, wait for a reply and prepare one follow-up if the thread stays quiet.
- **Outlook reply and follow-up**: Send an approved message, wait for a reply and prepare one follow-up if the thread stays quiet.
- **Azure DevOps: ask for missing ticket details**: When a Bug or User Story is created or updated without a meaningful description or acceptance criteria, prepares one specific comment for your approval. Complete tickets do nothing and the same unresolved gap is never commented on twice.
- **Azure DevOps: review acceptance criteria**: When a ticket is created or updated, flags acceptance criteria that are vague or hard to test and suggests how to improve them. Never rewrites the ticket.
- **Azure DevOps: flag likely duplicate tickets**: When a ticket is created, searches open tickets of the same type in the project and comments with links to likely duplicates. Never merges or closes anything.
- **Azure DevOps: remind about stale tickets**: Each weekday, finds tickets unchanged for five business days (skipping the states and tags you exclude and anything reminded recently) and prepares one reminder each for your approval.
- **Azure DevOps: link a new pull request to its ticket**: When a pull request is created, finds the ticket it mentions (#123, AB#123 or a branch like feature/123-name) and links it if it is not linked yet. Existing links are never duplicated.
- **Azure DevOps: update the ticket when a pull request is completed**: When Azure DevOps confirms a pull request is completed, comments on its linked tickets and applies only the state change you configure (optional).
- **Azure DevOps: explain a failed build**: When a build fails, comments on its pull request and linked tickets with the failed steps and error messages Azure DevOps reports. Successful builds do nothing.
- **Azure DevOps: flag a pull request without test evidence**: When a pull request is created or updated, checks its changed files for tests (or a test note in the description) and prepares a review comment if none exist. It reads file paths only and never claims tests were run.
- **Azure DevOps: sprint ending summary**: On a schedule, when the current iteration is about to end, lists unfinished work as a saved summary for review. Changes no priority, owner or state.
- **Azure DevOps: daily standup summary**: On weekday mornings, summarises completed, in-progress and blocked work and open pull requests, and saves it in Jarvoss. Nothing is posted to Azure DevOps.

Use the [Jarvoss MCP endpoint](https://jarvoss.com/docs/mcp) to submit a JSON file as the `definition` to `validate_workflow` and `draft_workflow`. Connect the required accounts in your own workspace, test with external writes mocked and request approval before publishing. Saving a draft leaves schedules inactive.

## Workflows are not the only thing you can build

The 31 files above are **workflows**: steps that run on a trigger. Jarvoss also runs **applications**, which are a different kind of solution you describe once and then use:

- **Forms** with typed fields (text, number, date, choice, checkbox, file and photograph), required fields and validation.
- **Persistent records**: every entry is stored as evidence in the workspace and cannot be edited afterwards.
- **Totals and views**: sums of number fields and counts of choices, read back at any time.
- **Scheduled reminders and a weekly summary**, run by the same scheduler as workflows, off until a person approves.
- **Versions**: a change is previewed first, history is untouched, and a new version starts after approval.
- **Publishing and installing**: the publisher reviews the exact definition that leaves (records and credentials never do); another workspace installs an independent copy with its schedules off.
- **Extra capabilities**: an application can name actions from a registered adapter (see the SDK and integrations repositories).

The `applications/` directory has three working definitions: **Daily team reporting** (hours, photographs, sign-off, a reminder and a Friday summary), **Equipment register** and **Household expenses**. Submit one as the `definition` when you create a solution in your own workspace. It is created as a preview, and nothing is active or scheduled until someone approves it.

## AI employees

The `employees/` directory includes generic Chief of Staff and Data Analyst configurations. A workspace administrator can review the capabilities and send the JSON object as the arguments to the Jarvoss MCP `save_role` tool. Each configuration uses the workspace's default AI model and grants only the notification capability and workflow-result context. Importing a role creates its configuration. Run it separately after reviewing its access.
