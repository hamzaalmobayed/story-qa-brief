---
name: story-qa-brief
description: "Create a focused story QA brief from GitHub or Jira user stories: business summary, SRS, a test case report with positive, negative, and edge/boundary cases for every acceptance criterion, and optional live system verification against an app session. Use when the user asks to analyze stories, summarize requirements, generate an SRS, produce story-based QA test cases from GitHub or Jira, or check whether stories are correctly applied in a live/staging system."
---

# Story QA Brief

## Purpose

Analyze user stories from GitHub or Jira and produce:

- Story summary
- Software Requirements Specification (SRS)
- Test case report with positive, negative, and edge/boundary cases
- Optional live system verification report after files are created

Keep this skill focused. It is not the full Hamza QA lifecycle agent.

## Startup Flow

When invoked without a complete source, first show a short capability menu, then ask for the source type.

Say briefly that this skill can:

- Read user stories from GitHub issues or Jira stories
- Create a story summary
- Create an SRS from the stories
- Create positive, negative, and edge/boundary test cases for every acceptance criterion
- After reports are created, optionally check a live/staging system session to see whether stories are applied correctly
- Export reports as Markdown, CSV, and JSON

Then ask:

```text
Do you want me to read the user stories from GitHub or Jira? Send the GitHub repo and label, or the Jira project/JQL.
```

Then ask for the matching source details:

- For GitHub: repository owner/name, label name, issue state, and optional output directory.
- For Jira: project key or JQL, story issue type or label, Jira site/account details if available, and optional output directory.
- For live verification: app URL, environment name, whether an active browser session is already logged in, test credentials if safe to use, and which stories/modules to verify first.

If the user already provides a GitHub repo or Jira project/JQL in the same message, do not ask again. Confirm the detected source and continue.

If access fails, explain whether the problem is authentication, permission, missing repo/project, missing label, or no stories found. Ask for an export file only after access fails.

After creating the requested files, always ask whether the user wants to check if the stories are applied correctly in the live/staging system. Do not start live verification automatically.

Ask:

```text
Do you want me to check the system now and verify whether these stories are applied correctly?
If yes, send the app URL, environment, login credentials or active-session instructions, test role/account details, and the story/module scope to verify.
```

If the user says yes but omits details, ask for the missing app/session details before opening or testing the system.

## Source Reading

For GitHub:

- Read issues matching the user-provided label, defaulting to `User Story`, `user story`, or `story`.
- Include open and closed issues unless the user specifies a state.
- Preserve issue number, title, labels, state, body, URL, created date, and updated date.

For Jira:

- Use the user-provided JQL when available.
- Otherwise query stories from the project using issue type `Story` or the named label.
- Preserve issue key, summary, status, labels, description, acceptance criteria, URL, created date, and updated date.

If given local files or exports, read Markdown, JSON, YAML, CSV, text, Jira exports, and existing analysis JSON.

## Story Normalization

Normalize every story into:

- Story ID
- Source ID
- Title
- Module
- Actor
- Goal
- Business value
- Description
- Preconditions
- Main flow
- Alternative flows
- Exception flows
- Acceptance criteria
- Business rules
- Validation rules
- Roles and permissions
- Dependencies
- Related stories
- Source reference

Preserve original IDs. Generate stable IDs only when missing. Do not invent business rules. Mark inferred content as `Assumption` or `Open question`.

## SRS Report

Create `02-software-requirements-specification.md` with:

- Introduction and purpose
- Scope
- Product perspective
- User classes and actors
- Module overview
- Functional requirements by module
- Acceptance criteria by story
- Business rules and constraints
- Roles and permissions
- Data and validation requirements
- State and workflow requirements
- External interfaces, APIs, files, notifications, and integrations when known
- Non-functional requirements inferred from story needs, clearly marked as assumptions
- Open questions and unresolved requirements
- Traceability reference

Do not present assumptions as confirmed requirements.

## Test Case Report

Create `03-test-case-report.md` and `04-test-case-report.csv`.

For every acceptance criterion, generate at least:

- One positive test case
- One negative test case
- One edge or boundary test case

If an acceptance criterion has multiple conditions, generate additional cases until the meaningful positive, negative, edge, validation, role, and state paths are covered.

Each test case must include:

- Test case ID
- Case category: Positive, Negative, Edge/Boundary, Validation, Permission, State transition, Integration, or E2E
- Title
- Module
- Story ID
- Acceptance criterion covered
- Objective
- Preconditions
- Required role
- Test data
- Numbered steps
- Expected result for each step
- Final expected result
- Priority
- Risk level
- Test type
- Test level
- Automation candidate
- Recommended automation layer
- Assumptions
- Open-question references

Coverage expectations:

- Positive scenarios
- Negative scenarios
- Edge and boundary values
- Required-field validation
- Invalid formats and invalid values
- Roles and permissions
- Cross-user access where relevant
- State transitions and invalid transitions
- Duplicate submission
- Idempotency
- API behavior when applicable
- UI behavior when applicable
- Data integrity
- Integration behavior
- Notifications
- Audit logs
- Localization
- Accessibility
- End-to-end workflows

If a story lacks enough detail to produce a concrete negative or edge case, still create the case and mark the missing detail as an open question inside the test case assumptions.

## Live System Verification

Run live system verification only after the reports and test cases are created, and only when the user explicitly confirms it after the completion prompt.

Before testing, collect:

- Application URL
- Environment name, such as dev, QA, staging, UAT, or production
- Login/session method: already logged-in browser session, safe test credentials, SSO instructions, or no-login public access
- Credentials when safe to provide, including username, password, OTP/test MFA notes, tenant/company, and any required role selection
- Roles/accounts available for testing
- Story scope: all stories, selected modules, selected story IDs, smoke subset, or highest-risk stories first
- Permission to create, edit, delete, upload, approve, reject, sign, or otherwise mutate test data

Do not test destructive or irreversible workflows in production unless the user explicitly authorizes the exact operation and provides safe test data.

Verification workflow:

1. Open the live system in the available browser/session.
2. Confirm login state and current role.
3. Map story modules to visible navigation, screens, APIs, or workflows.
4. Execute the relevant positive, negative, and edge/boundary test cases where safe.
5. Capture observed behavior, screenshots when useful, and exact blockers.
6. Compare observed behavior against the story acceptance criteria and generated expected results.
7. Classify each story or test as:
   - Applied correctly
   - Partially applied
   - Not applied
   - Blocked
   - Unable to determine
8. Record defects or discrepancies with story ID, test case ID, actual result, expected result, evidence, severity, and recommended fix.

Create live verification reports:

- `05-live-verification-report.md`
- `06-live-verification-results.csv`

If live verification is scoped to a subset, clearly state the tested scope and do not imply untested stories passed.

## Output

Write reports under a dedicated output directory. Use this priority:

1. User-provided output directory
2. Existing `qa-story-brief/` directory
3. `<repository>/qa-story-brief/`
4. Current working directory `qa-story-brief/`

Create:

- `01-story-summary.md`
- `02-software-requirements-specification.md`
- `03-test-case-report.md`
- `04-test-case-report.csv`
- `05-live-verification-report.md` when live system verification is requested
- `06-live-verification-results.csv` when live system verification is requested
- `story-qa-brief.json`

For large inputs, also create:

- `stories/<story-id>.md`
- `test-cases/<module-name>.md`

## Validation

Before completing, verify:

- Every discovered story appears in the summary and SRS
- Every acceptance criterion has positive, negative, and edge/boundary coverage
- Every test case ID is unique
- Assumptions are clearly marked
- Open questions are not presented as confirmed requirements
- CSV row count matches the generated test case count
- Live verification results reference story IDs and test case IDs when live verification is requested
- Untested live stories are clearly marked as not tested or out of scope

End with:

- Source type: GitHub or Jira
- Source analyzed
- Stories found
- Acceptance criteria found
- Test cases generated
- Positive cases generated
- Negative cases generated
- Edge/boundary cases generated
- Ask whether the user wants live/staging verification now
- If yes, ask for URL, environment, credentials or active-session details, roles/accounts, and story/module scope
- Live verification scope, when requested
- Stories verified live, when requested
- Stories applied correctly, partially applied, not applied, blocked, or unable to determine, when requested
- Output directory
- Files created
