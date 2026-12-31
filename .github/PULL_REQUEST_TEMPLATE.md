## Summary
<!-- Briefly describe what this PR changes and why. -->

## Linked Issue
<!-- Use `Closes #<number>` for the sub-issue this PR completes, or `Refs #<number>` if a later PR will complete it. -->
Closes #

## Type of Change
- [ ] `feat` — New feature or capability
- [ ] `fix` — Bug fix
- [ ] `docs` — Documentation only
- [ ] `refactor` — Code change without behavior change
- [ ] `test` — Tests or fixtures
- [ ] `ci` / `chore` — Tooling, CI, or repo maintenance
- [ ] `security` — Security hardening or vulnerability fix

## Testing & Verification
<!-- Describe how you tested these changes (unit tests, integration tests, manual verification). -->
- [ ] Added/updated automated tests
- [ ] Verified locally

## Project Invariants (check all that apply)
- [ ] Every stage sees only earlier layers, the inputs and its own stream (invariant 1)
- [ ] No hidden inputs in the world module; a partial re-run equals a fresh run (invariant 2)
- [ ] A regional map treats what it inherits as fixed (invariant 3)
- [ ] A saved-format change has a migration and a fixture (invariant 4)
- [ ] Every edit is honoured or reported, and a failure changes nothing (invariant 5)
- [ ] No request to another origin (invariant 6)
- [ ] No secrets or real personal data in code, fixtures or logs
- [ ] N/A (docs or chore only)
