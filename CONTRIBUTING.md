# Contributing & DevOps Conventions

Welcome to `Ortelium`! This document establishes the repository workflow, branch naming, commit conventions, and branch protection standards used to take `Ortelium` cleanly to `v1.0.0` and beyond.

---

## 1. Branch Protection (`main`)

Where GitHub offers rulesets to this repository, the `main` branch is protected by an active GitHub Repository Ruleset (**Protect main**) and these settings; `SECURITY.md` lists any protection GitHub does not offer it:

- **Pull Requests required:** Direct pushes to `main` are blocked; every change lands via a PR.
- **Linear history enforced:** Merge commits are disabled; **Squash & Merge** is the default (using the PR title as the commit subject), with Rebase & Merge available when multi-commit history is intentional.
- **Force pushes & deletions blocked:** `main` cannot be force-pushed or deleted.
- **Required status checks:** `PR Conventions` and `Secret scan` from the first session; the scaffold sub-issue adds the project's CI checks. CodeQL runs on every pull request and reports to the Security tab; it is not a required check until the scaffold sub-issue decides.
- **Conversation resolution:** All PR review threads must be resolved prior to merge.
- **Auto-delete head branches:** Merged PR branches are deleted automatically on GitHub.

---

## 2. Branch Naming Convention

All feature and maintenance branches must follow:

```text
<type>/<issue-number>-<short-kebab-summary>
```

For small maintenance or documentation changes that have no sub-issue, and only for those, `<issue-number>-` is omitted:

```text
<type>/<short-kebab-summary>
```

A pull request from such a branch closes no issue.

### Allowed Prefixes (`<type>`)

| Prefix | Purpose |
| :--- | :--- |
| `feat/` | New user-facing feature or capability |
| `fix/` | Bug fix |
| `docs/` | Documentation-only changes |
| `chore/` | Tooling, dependencies, repo hygiene |
| `refactor/` | Code restructuring without behavior change |
| `test/` | Adding or improving tests / fixtures |
| `ci/` | GitHub Actions and automation workflows |
| `perf/` | Performance and throughput improvements |
| `security/` | Security fixes and hardening |
| `release/` | Release preparation branches |

> Automated dependency bots (`dependabot/*`, `renovate/*`) are automatically exempted by CI.

**Examples:**

- `chore/4-scaffold-repository-and-ci`: the scaffold sub-issue
- `feat/8-raise-the-land-from-plates`: the sub-issue "Raise the land from plates"
- `feat/50-export-the-map-as-svg`: the sub-issue "Export the map as SVG"
- `fix/61-end-every-river-in-a-lake-or-the-sea`: a bug fix with its own sub-issue
- `docs/explain-what-a-seed-promises`: a documentation change with no sub-issue; its pull request closes no issue
- `release/57-publish-v1.0.0`: the release sub-issue "Publish v1.0.0"

---

## 3. Commit Messages & PR Titles (Conventional Commits)

PR titles and squash commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <concise imperative summary>
```

Allowed types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `perf`, `security`, `build`, `revert`.
Use `!` before `:` (e.g., `feat(api)!: ...`) for breaking changes.

> **Enforced automatically:** The `PR Conventions` GitHub Actions workflow validates both the branch name and PR title on every pull request.

**Examples:**

- `feat(world): raise the land from plates`
- `fix(world): end every river in a lake or the sea`
- `feat(render): export the map as SVG`
- `docs: add the product specification and the roadmap to v1.0.0`
- `ci: run the seed-stability test on every pull request`
- `feat(storage)!: record each layer's release in the saved map format`

---

## 4. Issue & Milestone Workflow

All pre-GA work is tracked under the single **`v1.0.0`** GitHub Milestone:

- **`[v0.N.0]` Parent Issues (`epic`):** Track each vertical release phase and its exit criteria.
- **Sub-Issues:** Linked natively under their parent phase issue.
- **Linking PRs:** The pull request that completes a sub-issue uses `Closes #<number>` in its description, so merging it closes the sub-issue and updates its parent's progress; when a sub-issue needs a second pull request, the earlier one uses `Refs #<number>`.

Each sub-issue is sized for one or two focused pull requests. Each sub-issue owns one branch, named `<type>/<issue-number>-<short-kebab-summary>`. No branch carries work for two issues. Each pull request addresses exactly one sub-issue. The pull request that completes it uses `Closes #<number>`; when a sub-issue needs a second pull request, the earlier one uses `Refs #<number>`.

---

## 5. Pull Request Checklist

Before requesting review or merging a PR, verify:

1. Branch name and PR title pass the `PR Conventions` check.
2. PR links its one sub-issue with `Closes #N`, or `Refs #N` if a later PR will complete it.
3. Tests cover both happy paths and failure/edge cases, and pass.

4. **Ortelium invariants** (when the change touches application code):
   - Every stage is still a function of the earlier layers, the inputs and its own stream, and none is handed the whole world or a later layer (`AGENTS.md` invariant 1).
   - The world module has gained no `Math.random`, clock read or order-dependent iteration, and a partial re-run still equals a fresh run (invariant 2).
   - A regional map still takes what it inherits from its world map as fixed, and the agreement test covers any new kind of inherited feature (invariant 3).
   - A change to the saved format raises its version and adds a migration and a fixture, and no released fixture has changed (invariant 4).
   - Every edit is still honoured or reported as a conflict, and a failed run or save leaves the map as it was and tells the user (invariant 5).
   - The change adds no request to another origin, and the content policy and the request test are unchanged (invariant 6).

---

## 6. Versioning & Releases

`Ortelium` follows [Semantic Versioning 2.0.0](https://semver.org/):

- `v0.1.0` – `v0.N.0`: Vertical pre-GA phases leading to feature completion, as planned in `docs/ROADMAP.md`.
- `v1.0.0-rc.1`: Feature-complete release candidate for final testing and sign-off.
- `v1.0.0`: General Availability release with the backwards-compatibility guarantees below.

From `v1.0.0`, within each major version:

- **World files:** a world file saved by any release opens in every later release with the same world and every edit. A change to the saved format comes with a migration.
- **Maps in the browser:** a new release of the site never loses or changes the maps saved in the browser.
- **Edits:** an edit recorded by any release is still honoured, or reported as a conflict, by every later release.

Two things are deliberately not covered. A seed may give a different world in a later release, because generators improve; the world file is what preserves a map. And a style may draw the same world differently in a later release.

A change that breaks any of the three guarantees waits for the next major version and is marked with `!` in its pull request title.
