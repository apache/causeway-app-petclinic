# Apache Causeway Petclinic agent guidance

Work from the application repository root.
Write Markdown prose with one sentence per source line.
Follow the [branch and commit conventions](.agents/standards/commit-messages.md).

## Verification

Run applicable checks and report failures, skips and anything left unverified.
Check `git diff --check` and `git diff --cached --check`.
For documentation and agent instructions alone, check links, examples, formatting and skill references without a Java build.

This branch still uses the 2.0.0 parent and Java 11 in [pom.xml](pom.xml).
Check `mvn --version` before application changes.
Run `mvn clean install` at the root to exercise the six-module reactor, including [pet owners](module-petowner/pom.xml), [visits](module-visit/pom.xml), module-simple, module-simple-tests, webapp and webapp-tests.
Check the actual test reports for failures and skipped suites.
For manual checks follow the [README](README.adoc) for Spring instrumentation and database setup before `mvn -pl webapp spring-boot:run`.
Record the active database profile and the scenario exercised.
Revisit these instructions when migrating to v4.

## OpenSpec

OpenSpec is optional.
Use the OpenSpec CLI and [local workflow](.agents/standards/openspec-workflow.md).
Start with `$openspec` for routing or `$openspec-oneshot` to run through archive.
Keep one active change per worktree.
By default have a second agent run `openspec-review` after implementation and before archive.
Commit the report separately and only push on request.
Run `openspec validate "<name>" --type change --strict` before archive and validate affected main specs after sync.
Keep synced specs and archived changes together in version control.

## Shared skills

The [lock](.agents/upstream.lock) records the reviewed [source revision](https://github.com/apache/causeway-agent-skills).
Propose shared fixes upstream and keep project guidance here.
To update, set `tool` to the absolute path of the reviewed source checkout's `scripts/sync.sh` and `revision` to its full commit ID.
From the application root preview with `"$tool" --revision "$revision"`, review the plan and run `"$tool" --revision "$revision" --apply`.
Repeat the preview and commit the managed files and lock together.
Use the default layout without `--harness`.
