# The ratchet pattern

How we introduce a mechanical constraint into a codebase that already violates it.

**The rule: land the ratchet, grandfather the exceptions, pay down the exceptions as a follow-up.**

Three parts, in this order, and never combined:

1. **Land the ratchet.** Add the check. Fix only what the check forces you to fix.
2. **Grandfather the rest.** Put every remaining violation in a baseline allowlist, each with a reason and a tracking issue.
3. **Pay it down.** A follow-up issue clears the baseline, ideally a few entries per pull request.

## Why

A new constraint on an old codebase has two bad shapes. Either it lands with the whole cleanup attached — one enormous pull request nobody can review — or it does not land at all, and the codebase keeps drifting.

The ratchet is the third shape. It stops the bleeding immediately, at the cost of an honest, visible list of what is still wrong. That trade is almost always worth taking:

- CI goes green on the new rule the day it lands, so no new violation can be added.
- Each pull request stays small enough to review properly.
- The debt is accountable rather than implicit — it has a reason, an owner, and an issue.

## What makes it a ratchet

The allowlist is enforced in **both** directions by [`assertRatchet`](https://github.com/grafana/grafana-pathfinder-app/blob/main/src/validation/import-graph.ts):

- A violation that is not in the allowlist **fails** the build. The rule cannot be re-violated.
- An allowlist entry that no longer matches a real violation **also fails** the build. The list cannot rot.

That second half is what makes paydown self-cleaning: when you fix an edge, the stale entry breaks the suite until you delete it. You cannot fix the code and forget the bookkeeping.

Entries carry an accountable shape — `{ violation, reason, tracking }` — where `tracking` is either an issue reference or the explicit `by-design` marker for a permanent boundary exception. See [#1753](https://github.com/grafana/grafana-pathfinder-app/issues/1753) for why bare string allowlists were not enough.

## Worked examples in this repository

| Ratchet | Landed in | Baseline | Paydown |
| --- | --- | --- | --- |
| File-level import cycles | [#1358](https://github.com/grafana/grafana-pathfinder-app/pull/1358) | `ALLOWED_CYCLES`, 5 clusters | [#1359](https://github.com/grafana/grafana-pathfinder-app/issues/1359) — [#1391](https://github.com/grafana/grafana-pathfinder-app/pull/1391) dissolved 3, two remain |
| Accountable allowlist entries | [#1756](https://github.com/grafana/grafana-pathfinder-app/pull/1756) | 13 non-cycle exceptions | [#1763](https://github.com/grafana/grafana-pathfinder-app/issues/1763) for the 5 lateral edges |
| Environment reachability for Node contexts | [#1378](https://github.com/grafana/grafana-pathfinder-app/pull/1378) | `NODE_SAFE_EXTERNALS` | Growing the allowlist with a genuinely Node-safe dependency is normal maintenance, not debt |
| Undescribed `eslint-disable` directives | — | `UNDESCRIBED_ESLINT_DISABLE_BASELINE` | Must not grow; shrinks on touch |
| `@typescript-eslint/no-unused-vars` | [#1816](https://github.com/grafana/grafana-pathfinder-app/pull/1816) | Grandfathered baseline | Open |
| Total block-type registries | [#1531](https://github.com/grafana/grafana-pathfinder-app/pull/1531) | — | [#603](https://github.com/grafana/grafana-pathfinder-app/issues/603) |

The umbrella epic for mechanical enforcement is [#603](https://github.com/grafana/grafana-pathfinder-app/issues/603).

## Anti-patterns

**Clearing the whole baseline in one pull request.** The goal is zero grandfathered entries on the *follow-up* pull requests, never on the first one. A paydown that touches dozens of files to clear a low-severity internal boundary inverts the trade the ratchet exists to make: it reintroduces exactly the unreviewable blast radius that grandfathering was meant to avoid. Clear a few entries at a time.

**Bundling the ratchet with unrelated cleanup.** One mechanical ratchet per pull request, plus only the fixes it forces. A relocation, a refactor, and a ratchet in one change cannot be reviewed or reverted independently.

**An entry with no tracking issue.** An allowlist without accountability is a permission list. Either the exception is permanent — mark it `by-design` with a specific rationale — or it is debt and needs an issue.

**Deleting the check instead of the entry.** If a ratchet becomes noisy, fix the rule or narrow its scope. Removing the assertion silently reopens the drift.

## Applying it to a paydown pull request

- Name which baseline entries this change removes, and confirm the count that remains.
- Keep the paydown separate from any relocation or refactor it enables.
- Leave the tracking issue open until the baseline is empty.
- If the change moves modules that a contract anchor in [`docs/design/CONCERN_DETAILS.md`](https://github.com/grafana/grafana-pathfinder-app/blob/main/docs/design/CONCERN_DETAILS.md) describes, update that anchor in the same pull request.