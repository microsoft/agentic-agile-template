# GitHub Actions Quickstart

1. In the derived project, create and commit `.ci/lint.sh`, `.ci/test.sh` and
   `.ci/verify-story.sh` according to the [gate contract](../README.md#gate-contract).
   Run each using `bash -euo pipefail` and its path.
2. Copy `platform-adapters/ci-cd/github-actions/agentic-ci.yml` to
   `.github/workflows/agentic-ci.yml`. Merge with an existing workflow deliberately;
   do not overwrite existing deployment or policy jobs.
3. If the default branch is not `main`, update the push branch filter. Add any
   project-specific toolchain setup before each gate, since jobs are independent.
4. Open an isolated test PR. Confirm `lint`, `test` and `verify-story` all run on
   GitHub's merge ref, not only the source head. If the repository uses a merge
   queue, confirm the jobs also run for `merge_group`. Make each gate fail in
   turn, then test a missing script; each case must fail, not skip or succeed.
5. Restore the scripts, rerun and record the run URL. Ask a maintainer to require
   the three check contexts actually shown in that run before merge. Fork runs
   may need maintainer approval; never grant them deployment secrets.

## Review Cycle

Use the successful exact-head run as evidence in the PR's Review-Cycle Log, then
request one review for the validated batch. Keep the adapter at starter
verification level until the hosted positive and negative cases are observed.
