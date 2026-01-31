# Branching Model

Branches represent **stages**, not just places to commit code. Code must progress clearly through these branches, with testing and review expectations at each stage.

---

## High-level flow

```text
dev/* → issue/* → testing/* → integration → staging → production
              ↖ ← ↙                     ↖ ← ↙
```

Code always moves through the arrows. Skipping stages is not allowed.

---

## Branch groups

### 1. `dev/<maintainer-name>` — Individual Development

**Purpose**  
Used by individual maintainers for small, isolated changes or early experimentation.

**Characteristics**
- Personal / short-lived
- Not expected to be stable

**Rules**
- Must only be merged into `issue/<issue-id>`
- A relevant issue must exist before promotion

**Typical uses**
- Small refactors
- Exploratory work before team collaboration

---

### 2. `issue/<issue-id>` — Resolution of Issue

**Purpose**  
Active work toward resolving a specific issue, bug, or feature request.
This is where team collaboration happens.

**Characteristics**
- Multiple maintainers
- Tests are written or updated here

**Rules**
- May accept merges from `dev/*` and `testing/<same-issue-id>`
- Must only be merged into `testing/<same-issue-id>`
- New or updated tests **must** be present before promotion

**Typical uses**
- Implementing a bug fix
- Developing a feature
- Writing tests that prove the issue is resolved

---

### 3. `testing/<issue-name>` — Verification of Fix

**Purpose**  
Used to verify that an issue is actually resolved and that tests behave as expected.

**Characteristics**
- More stable than `issue/*`
- Focused on verification, not new features

**Rules**
- Must originate from `issue/<same-issue-id>`
- May be merged back into `issue/<same-issue-id>` if problems are found
- May be merged into `integration` only once verification passes

**Typical uses**
- Running full test suites
- Manual testing of new changes

---

### 4. `integration` — Aggregation of Fixes

**Purpose**  
Combines multiple resolved and tested issues.

**Characteristics**
- Integration-focused

**Rules**
- Accepts merges from `testing/*` and `staging`
- May only be merged into `staging`

**Typical uses**
- Resolving merge conflicts from `testing/*`

---

### 4. `staging` — Integration Checks

**Purpose**  
Used to verify integration has not caused regressions.

**Characteristics**
- Production-like

**Rules**
- Accepts merges from `integration/*`
- Must pass all tests
- May only be merged into `production`
- May be merged back into `integration` if problems are found

**Typical uses**
- Fixing broken integration
- Correcting test failures
- Addressing last-minute regressions

---

### 6. `production` — Live Code

**Purpose**  
Represents the code currently running in production.

**Characteristics**
- Stable
- Protected
- Auditable

**Rules**
- No direct pushes
- Must only receive merges from `staging`
- Must pass all production-level checks

---

## Progression rules (summary)

Code must move through branches in the following order. Backward movement is allowed **only where explicitly stated** for fixing problems.

| From branch | Allowed merge targets |
|------------|----------------------|
| `dev/*` | `issue/<issue-id>` |
| `issue/<issue-id>` | `testing/<same-issue-id>` |
| `testing/<issue-id>` | `integration`, `issue/<same-issue-id>` |
| `integration` | `staging` |
| `staging` | `production`, `integration` |
| `production` | *(none)* |

Any merge not listed above is considered invalid.

---

## Backward progression (fix loops)

Backward merges are allowed **only** to correct failures discovered at later stages:

- `testing/<issue-id> → issue/<same-issue-id>`  
  Used when verification fails and additional fixes or tests are required.

- `staging → integration`  
  Used when integration checks fail and fixes must be applied before retrying staging.

Backward merges must not introduce unrelated changes.

---

## Naming conventions

- Use lowercase branch names
- Use hyphens (`-`) to separate words
- Issue branches **must** reference a real issue ID
- `testing/*` branches must use the **same issue ID** as their corresponding `issue/*` branch

Examples:
```text
dev/finn
issue/142-null-pointer
testing/142-null-pointer
```

---

## Enforcement

This branching model is enforced through:

- Branch protection rules
- Required pull requests
- Required CI checks
- Automated merge-policy validation

Pull requests that violate allowed progression paths will be blocked automatically.

---

## Design goals

This branching model is designed to:

- Prevent skipping verification and integration steps
- Encourage writing tests before promotion
- Make regressions easy to trace and correct
- Keep production changes predictable

If you are unsure where a change belongs, start in `dev/*` and progress forward through the pipeline.
