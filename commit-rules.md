# Commit Best Practices (Agents and Developers)

Use this guide before creating any commit in this repository.

---

## Required Commit Workflow

1. Check staged changes first:
   - `git diff --staged`
2. Confirm what is still unstaged:
   - `git diff`
3. Verify status and branch:
   - `git status`
4. Commit only intentional changes.

---

## Do's

- Use **Conventional Commits** for every commit message.
- Start with a valid type such as:
  - `feat:`
  - `fix:`
  - `refactor:`
  - `docs:`
  - `test:`
  - `chore:`
- Write the **entire commit message as a single line** — type, scope, and full description together.
- Do NOT split the message into a subject line and a separate body.
- Keep the message focused on one core change.
- The description after the colon should be detailed enough to explain what changed, where, and why — all in one sentence or a few connected sentences.
- Check staged files before committing to avoid accidental commits.
- Prefer small, reviewable commits.

---

## Don'ts

- Do not commit without reviewing staged changes first.
- Do not use vague titles like `update`, `changes`, or `misc fixes`.
- Do not mix unrelated features and fixes in one commit.
- Do not split the commit into a subject line and a separate body — keep it as one single line.
- Do not use bullet points in the commit message.
- Do not include generated noise or unrelated file changes.

---

## Commit Message Convention

Format (single line only — no separate body):

`<type>: <detailed description of what changed, where, and why>`

When using a scope:

`<type>(<scope-with-hyphen>): <detailed description of what changed, where, and why>`

Scope rule:

- Scope MUST be lowercase and hyphenated (kebab-case).
- Invalid: `refactor(SplashScreen): ...`
- Valid: `refactor(splash-screen): ...`

Message rule:

- The entire commit message MUST be a **single line** — no line break, no separate body paragraph.
- The description after the colon should be detailed, covering what changed, where it changed, and why — written as connected sentences.

Example:

```text
fix(solar-permit): prevent duplicate solar permit submission by blocking repeated taps in the submit handler while the request is pending, ensuring duplicate payloads are not sent to the API
```

```text
feat(solar-permit): update Solar Initiator Permit API documentation to reflect recent changes in app flow and API calls, including new local selection for Permit Type, updated API calls for Work Details, PPE & Tools, Hazards, Precautions, and Declaration steps, refined payload handling to only include required fields, and streamlined user authentication using the auth store
```

---

## Commit Quality Rules (Strict)

- The commit message MUST describe in a single line:
  - What changed (action)
  - Where it changed (scope)
  - The actual outcome (result)
- Avoid generic phrases like:
  - `improve logic`
  - `update handling`
  - `refactor code`
  - `enhance experience`
- These are invalid unless qualified with specific behavior changes.

### Weak vs Strong Examples

Weak:
`refactor: improve navigation logic`

Strong:
`refactor(work-permit-closure): route to Home tab on success modal close using parent navigator, replacing the previous stack-based navigation that left stale screens in memory`

---

## Mental Checklist Before Commit

Ask yourself:

- If someone reads only the commit title, will they understand exactly what changed?
- Does this explain behavior change, not just "code improvement"?
- Would this help during debugging 3 months later?

If not, rewrite it.

---

## Golden Rule

If your commit message can apply to 10 different files, it is too generic.
Make it specific enough that it only applies to that change.
