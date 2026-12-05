---
name: md-to-issues
description: Decompose a free-form markdown action plan, design doc, or planning document into a structured JSON array of atomic GitLab issues, each with an incremental commit plan. Use this skill whenever the user has a .md file with a plan, discussion, technical spec, or progression notes and wants to convert it into actionable GitLab issues. Also trigger when the user mentions "break this into issues", "create issues from this plan", "turn this into a backlog", or asks to decompose any markdown document into ticketable work items.
---

# md-to-issues

Transform a free-form markdown document (action plan, design doc, mentor session notes, code review, etc.) into a structured JSON array of atomic GitLab issues.

## Core Philosophy

The input is conversational and free-form. Do NOT parse structure — read intent.

For each chunk of work, ask: **"What is this trying to achieve?"** That question determines issue boundaries — not bullet points, not headings, not how the text is organized.

---

## Two Levels: Issues and Commits

Work is split at two levels, and they are told apart by **purpose, not size**:

| | Issue | Commit |
|---|---|---|
| What it is | An **outcome** the plan cares about | A **safe step** toward that outcome |
| Test | Could someone choose to do this issue and not the one next to it? | Would anyone prioritize this commit on its own? If yes, it is an issue, not a commit. |
| Unit | One merge request | One commit inside that merge request |
| Depends on | Ideally nothing (or a named prior issue) | The commits below it in the stack |

Both levels must be reviewable and leave the codebase healthy. That is not what separates them: an issue delivers value someone would prioritize; a commit only delivers progress toward that value.

---

## Atomicity Rule

> An issue is atomic when it delivers **one outcome** that can be **prioritized, implemented, reviewed, and merged independently**.  
> If you can't describe the resulting merge request in one sentence → split it.  
> If the issue has no value without another issue merged alongside it → merge them.

Examples of non-atomic → atomic splits:
- "Set up auth" → `Add user registration and login with JWT`, `Protect order routes behind authentication`
- "Improve performance" → `Speed up the order history page`, `Speed up the product listing page`

Each of these issues is itself a stack of commits (see below). Something like `Add database index on orders.user_id` is a commit inside `Speed up the order history page`, not an issue of its own, unless the plan treats it as a standalone outcome.

---

## Incremental Commits Rule

Every issue is implemented by following this principle, and every issue carries it in its description:

> Break this work down into incremental commits on top of each other. We don't want anything too small, but we don't want one mega commit either. We want to prioritize each commit shipping incremental work that is reviewable.

An issue is one merge request; inside it, the work is a **stack of commits**, each built on the previous one. When decomposing, plan that stack:

- **Each commit ships something.** After it lands the codebase builds, tests pass, and there is a visible step forward (a model that exists, an endpoint that responds, a test that guards a behavior). No commit leaves things half-wired.
- **Each commit is reviewable on its own.** A reviewer can read it in one sitting and state its purpose in one sentence.
- **Not too small.** Renaming a variable, adding an import, or creating an empty file is not a commit; fold it into the commit that needs it.
- **Not one mega commit.** If a commit mixes a schema change, business logic, and UI, split it along those seams.
- **Order by dependency.** Foundations first (data, interfaces), then behavior, then wiring and polish. Tests go in the same commit as the code they cover, not in a trailing "add tests" commit.
- **Size: 1–5 commits per issue, typically 2–5.** One commit is fine when the issue is genuinely that small. Needing more than 5 means the issue is not atomic: split the issue. (This is the only place the range is defined; other sections refer here.)

Examples:
- `Add user registration and login with JWT` →
  1. `feat: add User model and migration`
  2. `feat: add token signing and verification helpers` (with unit tests)
  3. `feat: add POST /register and POST /login endpoints`
- `Protect order routes behind authentication` →
  1. `feat: add auth middleware that rejects requests without a valid token`
  2. `feat: apply auth middleware to /api/orders routes`
- ❌ `chore: add jsonwebtoken dependency` as its own commit (too small, fold into 2)
- ❌ one commit `feat: add auth` covering everything (mega commit)

**Exceptions by label:**
- `spike`: the output is knowledge, not code. Replace the Commit Plan with a `## Deliverable` section (the question to answer, and the artifact that answers it: a doc, a prototype branch, a decision). No principle quote.
- `docs`: one commit is the norm; "tests pass" does not apply.

---

## Decomposition Process

**Step 1 — Read the whole document first.** Understand the full scope before creating a single issue.

**Step 2 — Identify themes.** Group related intent. A theme is not an issue — it's a parent concept that will spawn N issues.

**Step 3 — Decompose each theme into atomic issues.** Each issue is one outcome (see Two Levels). Resist turning every step into an issue: steps become commits in Step 4.

**Step 4 — Plan each issue's commit stack** following the Incremental Commits Rule.

**Step 5 — Write each issue using the template below.**

---

## Issue Template

```json
{
  "title": "Verb + noun, imperative tone. E.g: 'Add user registration and login with JWT'",
  "description": "## Context\n{Why this issue exists. What problem it solves or what it enables. 2-4 sentences max. Reference the broader feature/goal, and name any issue that must be merged first.}\n\n## Commit Plan\n\n> Break this work down into incremental commits on top of each other. We don't want anything too small, but we don't want one mega commit either. We want to prioritize each commit shipping incremental work that is reviewable.\n\n* [ ] **`{type}: {commit summary}`** — {what this commit ships and the concrete actions in it}\n* [ ] **`{type}: {commit summary}`** — {what this commit ships, building on the previous one}\n\n## Success Criteria\n\n{How do we know this is done? Observable, testable outcome. Not 'it works' — be specific.}",
  "labels": ["{inferred label}"]
}
```

---

## Title Guidelines

- Imperative verb: Add, Create, Implement, Refactor, Fix, Extract, Connect, Remove, Configure
- Specific: `Add rate limiting to /api/auth endpoints` not `Improve security`
- No jargon unless it's in the original doc

---

## Label Vocabulary

Infer from context. Use one or two max per issue:

| Label | When to use |
|---|---|
| `feature` | New user-facing functionality |
| `refactor` | Restructuring without behavior change |
| `bug` | Something broken that needs fixing |
| `dx` | Developer experience, tooling, scripts |
| `infra` | CI/CD, deployment, cloud config |
| `spike` | Research or proof-of-concept with unknown scope |
| `docs` | Documentation only |
| `test` | Testing only |
| `chore` | Dependency updates, cleanup, maintenance |

---

## Commit Plan Section

- Always start with the principle quote verbatim, so whoever implements the issue (person or agent) sees it.
- Each checkbox is one commit, in the order they stack. Use a Conventional Commit summary (`feat:`, `fix:`, `refactor:`, `test:`, `chore:`, `docs:`).
- After the summary, say what the commit ships and the concrete actions in it. Not "implement feature" — `Add POST /login handler that validates credentials and returns JWT, with tests for valid and invalid credentials`.
- Number of commits: see the size rule in Incremental Commits Rule.
- `spike` issues use `## Deliverable` instead (see Exceptions by label).

---

## Success Criteria

Be specific and testable. Examples:

❌ "Auth works correctly"  
✅ "Authenticated requests return 200. Unauthenticated requests return 401. Token expires after 24h."

❌ "Code is cleaner"  
✅ "Module has single responsibility. No function exceeds 30 lines. All exports are named."

---

## Output Format

Return **only** a valid JSON array. No preamble, no explanation, no markdown fences.

```json
[
  {
    "title": "...",
    "description": "...",
    "labels": ["..."]
  }
]
```

If the document is ambiguous about scope or intent, make a reasonable judgment call and note it in the issue's Context section. Do not ask for clarification — decompose and annotate.

---

## Edge Cases

**Vague tasks** (e.g., "improve the onboarding flow") → Create a `spike` issue: "Audit current onboarding flow and define improvement scope". It uses `## Deliverable`, not a Commit Plan.

**Already-atomic tasks** → One issue, keep it tight.

**Deeply nested work** → Flatten. GitLab issues are flat. If there's a parent concept, reference it in Context.

**Technical debt mentioned** → Make it a `refactor` or `chore` issue. Do not skip it.
