# Milestone home assignment: Hibit AI assessment workspace

Version: 2.1
Date: May 7, 2026

## Context

Milestone builds software that helps cybersecurity advisory teams turn messy customer evidence into structured observations, evidence-linked findings, and practical recommendations.

In this assignment, you will build a product slice for a demo customer called Hibit.

Hibit is undergoing an AI security assessment. You will receive several mock customer files, including policies, interview transcripts, assessment notes, and technical artifacts. Your job is to build a web application that helps a reviewer analyze those files and produce structured findings.

You are not expected to be a cybersecurity expert. We care about product engineering: TypeScript, backend design, React behavior, AI-assisted development, debugging, and clear communication.

## Timebox

Plan for 2 to 3 hours of focused work.

Spread it across an evening or two if that suits you. We are not running a stopwatch and we want you to enjoy the work.

The scope below is intentionally wider than what fits in 2 to 3 hours. Strong submissions will not implement everything. They will pick the right cuts, ship the core flow well, and explain the tradeoffs in writing.

If you find yourself approaching 6 hours, stop and submit what you have. Going significantly past that is a negative signal, not a positive one. We grade scope discipline as part of the assignment, alongside the code itself.

## AI tools

You may use any AI tool, including Cursor, Claude Code, ChatGPT, Gemini, Copilot, Cline, Windsurf, or others.

We care about how you use AI: where it helped, where you caught it being wrong, what you decided not to trust.

You will be asked to explain:

- what AI helped you build
- where AI was wrong or incomplete
- what you verified manually
- what you would not trust in production without further review

## Your task

Build a working product slice that helps a reviewer turn Hibit's assessment files into structured, evidence-linked findings.

The app should support this flow:

1. Load or ingest the Hibit demo files.
2. Show the evidence items extracted from the files.
3. Help identify structured observations from the evidence.
4. Group related observations into structured findings.
5. Let a reviewer edit, accept, reject, or delete findings.
6. Preserve data after page refresh.
7. Expose a clear backend API.
8. Include a short explanation of the architecture and tradeoffs.

You may implement file upload, or you may preload the Hibit files into the app in a documented way. File upload is a plus, but not required. A clean preload flow is acceptable.

## Hibit demo files

You will receive several mock files for Hibit.

The files include:

- AI usage policy
- information security policy
- access control policy
- interview transcripts with the Chief Information Security Officer, an engineering leader, and product/data team members
- existing audit note or assessment summary
- technical inventory or control spreadsheet

You may ingest all of them or pick a subset. Ingesting more is a small bonus signal but not required. Picking a subset and explaining your choice is fine.

Your app should not only display the files. It should help turn them into reviewable assessment output.

## What to look for in the files

When reading the Hibit files, look for evidence that can become observations.

Useful evidence may include:

- A policy requirement, for example: "All AI tools must be approved before use."
- A process description, for example: "Developers request access through Slack."
- A gap, for example: "There is no formal owner."
- A contradiction, for example: the policy says quarterly reviews, but an interview says reviews happen ad hoc.
- A risk indicator, for example: customer data is pasted into external AI tools.
- A compensating control, for example: legal approval, logging, approval workflow, data masking, or restricted access.
- Missing evidence, for example: no access review record, no AI tool inventory, or no model-risk review.
- A maturity signal, for example: documented process, repeatable workflow, named owner, audit trail, monitoring, or automation.

Your job is to decide what matters and explain your reasoning.

## The evidence to observation to finding model

The model has three layers. Each has a clear job.

### Concepts

An evidence item is a raw source artifact pulled from a customer file. It is something that physically exists in the documents: a policy paragraph, an interview quote, a spreadsheet row. The app does not invent evidence. It captures what is already there.

An observation is a structured statement about one fact, extracted from one evidence item. "The AI policy requires approval before using external tools" is an observation. "Approval is sometimes skipped in practice" is a different observation, even when it concerns the same topic, because it comes from a different source.

A finding is an assessment-level conclusion that groups one or more observations into something a reviewer would write in a report. "Hibit's AI tool approval policy is not consistently enforced" is a finding. Findings are where contradictions, gaps, and risks become explicit by combining observations from different sources.

### Cardinality rules

- One evidence item can produce many observations.
- One observation cites exactly one evidence item.
- One finding groups one or more observations.
- An observation may belong to more than one finding, but this is uncommon.

### Worked example

Suppose Hibit's AI usage policy says:

> "All employees must obtain approval from the AI Governance Committee before using any external AI tool that processes customer data."

And the engineering interview transcript contains:

> "Yeah, we use ChatGPT for a lot of code review. I don't think we have a formal approval for it. It's kind of just what everyone does."

These are two evidence items. From them, you might extract three observations:

1. From the policy: a requirement that approval is needed for external AI tools processing customer data. observationType: `requirement`.
2. From the interview: a practice of using ChatGPT without formal approval. observationType: `practice`.
3. From the interview: a gap in the approval workflow. observationType: `gap`.

These three observations support one finding:

- title: "AI tool approval policy is not enforced"
- severity: `medium`
- summary: "Hibit's policy requires approval for external AI tools, but engineering staff use ChatGPT for code review without going through the approval workflow."
- relatedObservationIds: the three observation IDs above
- relatedEvidenceIds: the policy, the interview
- suggestedRemediation: "Implement a documented approval workflow for external AI tools, with audit logging and quarterly review."

This is one example, not a template. Your extraction approach is your judgment. We are not grading whether your observations match ours.

### Schemas

All three entities are scoped to a customer through `customerId`. Confidence is a number between 0 and 1, where 1 is highest confidence.

#### EvidenceItem

```ts
type EvidenceItem = {
  id: string;
  customerId: string;
  sourceFileName: string;
  sourceType: "policy" | "interview" | "spreadsheet" | "audit_note" | "other";
  contentPreview: string;
  fullText?: string;
  uploadedAt?: string;
};
```

#### Observation

```ts
type Observation = {
  id: string;
  customerId: string;
  evidenceId: string;
  text: string;
  observationType:
    | "requirement"
    | "practice"
    | "gap"
    | "risk"
    | "control"
    | "missing_evidence";
  confidence: number;
  relatedFrameworkArea?: string;
};
```

Note: `contradiction` is not an observation type. Contradictions are inherently relational and surface at the finding level, when observations from different sources are grouped together (as in the worked example above).

#### Finding

```ts
type Finding = {
  id: string;
  customerId: string;
  title: string;
  severity: "low" | "medium" | "high";
  status: "draft" | "reviewed" | "accepted" | "rejected";
  summary: string;
  relatedObservationIds: string[];
  relatedEvidenceIds: string[];
  suggestedRemediation: string;
  confidence: number;
  createdAt: string;
  updatedAt: string;
};
```

## Required product behavior

The app should include three work areas. Within each, you may simplify or trim. Just document what you cut.

### Evidence workspace

Show the Hibit evidence files or extracted evidence items.

For each item, show:

- file name
- source type
- content preview
- extracted observations
- linked findings

The user should be able to click an evidence item and see the relevant extracted observations.

### Observation workspace

Show structured observations extracted from the files.

For each observation, show:

- observation text
- source evidence
- type: requirement, practice, gap, risk, control, or missing evidence
- confidence score
- related framework area, if you choose to include one

The reviewer should be able to understand why this observation exists.

### Findings workspace

Show structured findings created from the observations.

For each finding, show:

- title
- severity
- status
- summary
- related evidence
- related observations
- suggested remediation
- confidence score
- created timestamp
- updated timestamp

The user should be able to:

- edit a finding
- change status
- delete a finding
- refresh the page without losing data
- see loading states
- see error states

## Backend requirements

Create an API layer.

Minimum endpoints:

```text
GET    /evidence
GET    /evidence/:id
GET    /observations
GET    /observations?evidenceId=...
GET    /findings
GET    /findings/:id
POST   /analyze
POST   /findings
PATCH  /findings/:id
DELETE /findings/:id
```

Observation creation and deletion happen as a side effect of `/analyze` and finding deletion. You do not need separate observation mutation endpoints unless you want them.

### The /analyze contract

`POST /analyze` takes one or more evidence items and returns:

- a list of structured observations extracted from the evidence
- a draft set of suggested findings, where each suggested finding is a grouping of observation IDs plus a proposed title, severity, and summary

Suggested findings are drafts only. They are not persisted by `/analyze`. The reviewer accepts, edits, or rejects them via `POST /findings`.

### Runtime schema validation

Validate the `/analyze` response shape with a runtime schema library (Zod, Valibot, io-ts, or equivalent).

The schema must reject malformed analysis output before it touches stored data. Document your choice and your reasoning.

### Implementing /analyze

You may implement `/analyze` in one of two ways. Both are acceptable. We grade them on the same validation criteria. We do not prefer real-model submissions over deterministic ones.

#### Option A: real large language model API

Use a real model API.

Include in your README:

- how prompts are built
- how model output is validated
- how malformed output is handled
- where the API key is configured
- what happens if the model fails
- how you avoid corrupting stored findings with bad model output

#### Option B: deterministic or simulated analysis

Use deterministic rules or mock analysis.

Include in your README:

- why you chose simulation
- how you would replace it with a real model
- what validation layer would remain the same
- how the app would handle model failures in production

## Frontend requirements

Use React.

MUI is preferred but not mandatory.

The frontend should show that you understand:

- reusable components
- state updates
- page refresh behavior
- API loading states
- API error states
- editing forms
- basic debugging of React rendering issues

Do not overinvest in visual design. Clean and usable is enough.

## Persistence

Use any reasonable persistence layer.

Acceptable options:

- Firebase or Firestore
- Supabase
- SQLite
- local JSON file
- browser local storage
- in-memory storage with documented limitations

If you do not use Firebase or Firestore, include a short migration plan in the README covering:

- collections or tables you would create
- how you would model evidence, observations, and findings
- what indexes you might need

We will discuss the security and tenancy aspects of the migration in the live session, not in writing.

## Tests

Include at least one automated test of any meaningful behavior. Any framework. The choice of what to test is part of the signal.

## Secrets and deployment

Document where any secrets go. Do not commit them.

Local-only is fine. Do not deploy. We will run the app on our own machines using your documented setup.

## README requirements

Include a `README.md`.

The README should explain:

- how to run the app
- what stack you chose
- what works
- what does not work
- what you cut from the spec and why
- architectural decisions
- persistence choice
- migration plan (collections, modeling, indexes)
- what you would improve next

## AI usage requirements

Include an `AI_USAGE.md`.

Use this structure:

```md
# AI usage

## Tools used

- Tool:
- Where it helped:
- Where it failed or needed correction:

## Best AI-assisted moment

- What problem I gave the tool:
- How I evaluated the answer:
- What I changed manually:

## Verification

- What I tested myself:
- What I refused to trust from the tool:
- What I would inspect more deeply in production:
```

Optional but encouraged: include one exported coding-agent session you are proud of.

We are not grading prompt volume. We are looking for judgment.

## Submission

Send:

- GitHub repository link or zip file
- `README.md`
- `AI_USAGE.md`
- optional exported agent session
- optional 2 to 3 minute video walkthrough

The video is a chance to show that you can pick the most important thing to say and say it clearly in a short window. Skip it if you prefer. Long or rambling videos are a negative signal.

If you do record one, cover any of these you find useful:

1. What works.
2. What does not work.
3. The main architecture.
4. The evidence-to-observation-to-finding flow.
5. How you used AI tools.
6. One bug or tradeoff you handled.
7. What you would build next.

## What we will evaluate

We will evaluate:

- Can you ship a working product slice?
- Can you model messy evidence into useful structured data?
- Can you use TypeScript effectively?
- Can you build a reasonable backend API?
- Can you build a usable React interface?
- Can your app survive refresh and basic editing flows?
- Can you explain your architecture?
- Can you use AI tools without blindly trusting them?
- Can you debug live?
- Can you scope down ruthlessly under a tight timebox?

## Live follow-up session

After submission, we will run a 45 minute live session.

You may use AI tools during the live session.

We will ask you to:

1. Walk through your implementation (10 minutes).
2. Make a small product or data-model change (20 minutes).
3. Debug one issue live (15 minutes).

We will also discuss:

- how you would handle customer isolation if Hibit, Acme, and BetaCo all used this app
- what authorization or security rules would matter in a real deployment
- how you would handle two reviewers editing the same finding at the same time

These topics are not part of the written submission. Come ready to think out loud.

### Example live change

Add a `riskCategory` field to findings:

```ts
type RiskCategory =
  | "ai_governance"
  | "data_protection"
  | "access_control"
  | "third_party_risk"
  | "monitoring"
  | "other";
```

You would need to:

- update the type/model
- update backend validation
- update the UI
- update generated findings
- explain how old data would be migrated

### Example debugging discussion

"After editing a finding and refreshing the page, the old value comes back. How would you debug it?"

Strong answer:

- inspect the network request
- inspect backend response
- inspect persistence update
- inspect React state update
- check optimistic update behavior
- add a regression test or logging

Weak answer:

- randomly change frontend state
- blame the browser
- blame the AI tool
- cannot explain the data flow
