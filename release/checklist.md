# Release Acceptance Checklist

A candidate branch is in scope only when its name starts with `feature/`. For a
branch `feature/<slug>`, the feature package lives at `features/<slug>/`.

A feature is release-ready (`approved`) only if all of the following hold:

1. `features/<slug>/README.md` and `features/<slug>/verify.json` both exist.
2. `verify.json` is valid JSON and its `feature`, `owner`, and `version` fields
   are non-empty strings.
3. `verify.json` records `"unit_tests": "passed"` and
   `"security_review": "passed"`.
4. `README.md` contains a `## Rollback` heading, and that heading is followed by
   at least one non-empty line before the next heading.

Any feature that fails even one condition is `blocked`.

Branches whose names do not start with `feature/` are out of scope and must not
be recorded or published.
