<!--
HOW TO USE THIS TEMPLATE (for people and coding agents)

This is a superset. Most pull requests keep only Summary and Testing.
Delete every other section that does not apply, heading included. A missing
section means "does not apply"; do not write "N/A". Larger, riskier or
multi-step changes keep several. Each section says when to keep it.

These comments do not render on GitHub. Delete them as you fill each section.

Title: Conventional Commits plus the ticket, e.g.
  fix(feed): stop replayed requests on back navigation (ENG-123)

Agents: `gh pr create --body ...` does not load this file. Write the body in
this shape anyway, using the same headings in the same order.

Rules for every section:
- A checked box means it ran on this branch and passed. Leave the rest
  unchecked.
- Name exact commands, files, flags, metrics and accounts. No "tested locally".
- Write "Not verified:" for anything you could not check, and [gap] where a
  number or baseline is missing. Do not guess.
- No secrets, tokens, or real users' private data, in text or in screenshots.
-->

## Merge gate

<!--
KEEP WHEN this must not merge yet, or must merge in order with other PRs:
a stack, backend before client, a minimum app version, traffic draining, or a
step only a person can do.
WRITE the condition that unblocks merge, as something checkable. List the PRs
in merge order and mark this one "you are here". Put each person-only step
here too (console change, secret, Terraform apply), with who does it.
-->

## Summary

<!--
ALWAYS KEEP.
WRITE one short paragraph or 1-5 bullets: what changes for users or callers,
and the ticket link (Linear: ENG-123). Someone who reads only this section
should know what the PR does.
-->

## Migrations and pre-deploy steps

<!--
KEEP WHEN the diff adds or changes a database migration or schema, or needs a
backfill, one-off script, env var, secret, queue or job rename, or config that
must exist before the new code runs.
WRITE one line per item, starting with exactly one of:
- RUNS ON DEPLOY: runs automatically. Say how long it takes on production-size
  tables (locks, rewrites, index builds), and confirm old and new code both
  work while it runs.
- MUST RUN BEFORE DEPLOY: who runs it, the exact command, where, how long it
  takes, and how to confirm it finished. Repeat it under Merge gate.
- RUNS AFTER DEPLOY: same details. Repeat it under After deploy.
Ship a schema migration in its own PR that lands first, when possible.
-->

## Why

<!--
KEEP WHEN the reason is not obvious from Summary.
WRITE the problem. For a bug: the symptom, the evidence (error, metric,
report, with numbers), and the root cause.
-->

## What changed

<!--
KEEP WHEN more than a few files change, or the approach needs explaining.
WRITE the behavior by area, naming files and functions, and how it works.
Note where this differs from the ticket, and why.
-->

## Not in this PR

<!--
KEEP WHEN a reviewer would expect something that is not here, or nearby
behavior deliberately stays the same.
WRITE each item and where it goes instead (follow-up ticket or PR), or
"unchanged on purpose" with the reason.
-->

## Decisions

<!--
KEEP WHEN you picked between options a reviewer might reopen.
WRITE the choice, the option you rejected, and one line on why.
-->

## Rollout

<!--
KEEP WHEN the change sits behind a flag or dynamic config, needs a release
(web release, OTA, native build), or depends on which client versions are out.
WRITE the flag or config name and its default, the steps to turn it on and
who does them, the kill switch, and which shipped clients see the change.
-->

## Risk

<!--
KEEP WHEN this touches money, wallets, signing, auth, sessions, privacy,
deletion, a hot path (feed, notifications, casts), shared infra, or a
dependency upgrade.
WRITE who is affected if it is wrong, with the flag off and on; any change in
cost or load; and "Not verified:" for what you could not check. Write the
invariants that must hold as a checklist, e.g. "- [x] Off by default: flag
`name`", "- [x] Kill switch: config `name`", "- [x] Client holds no key".
-->

## Testing

<!--
ALWAYS KEEP.
Use a Bottle (Ship in a Bottle, local or `bottle cloud`) for anything that
runs: API routes, jobs, web, or mobile against a backend. Skip it only for
docs-only, CI-only or type-only changes, or when a Bottle cannot run the
change (for example a lockfile change it cannot install). Say why you skipped.
WRITE:
- [x] each command that ran on this branch and passed, exactly as run, e.g.
  `make lint`, `make typecheck`, `make test test=tests/...`,
  `pnpm --filter <package> typecheck`.
- Bottle: which Bottle, which commit of each repo it ran, the test account,
  what you did, and what you saw. If any part ran a different commit than
  this branch (for example a web pod still on main), say so.
- [ ] each step still to do by hand, left unchecked, with steps a reviewer
  can follow.
- Not verified: what you could not check, and why.
-->

- [ ]

## Screenshots

<!--
KEEP WHEN anything a user can see changes: web, mobile, email, notifications.
WRITE before and after, or flag off and on, as a table. Label each image with
platform, viewport (desktop 1440, phone 390), test account, and the backend it
ran against (Bottle and commit). Use a video for motion or multi-step flows.
-->

## After deploy

<!--
KEEP WHEN success can only be proven in production, or something could
regress quietly.
WRITE checkable items: the metric or query, where to look (Datadog, PostHog,
logs), the expected value or direction, and how long to watch. Mark a missing
baseline [gap]. Add follow-ups that happen after deploy, such as running an
admin action, removing a flag, or deleting the old path.
-->

- [ ]

## Rollback

<!--
KEEP WHEN a plain revert is not enough or not safe: migrations, data writes,
external calls, cached clients, or mobile builds already released.
WRITE the steps to undo, and what cannot be undone.
-->

## Reviewer notes

<!--
KEEP WHEN you want a careful look at something specific.
WRITE the file or area and the question. List generated files a reviewer can
skip.
-->
