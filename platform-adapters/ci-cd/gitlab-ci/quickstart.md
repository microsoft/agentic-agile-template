# GitLab CI/CD Quickstart

1. Commit and locally exercise `.ci/lint.sh`, `.ci/test.sh` and
   `.ci/verify-story.sh` following the [gate contract](../README.md#gate-contract).
2. Copy `platform-adapters/ci-cd/gitlab-ci/.gitlab-ci.yml` to `.gitlab-ci.yml` at
   the derived project's root. If a pipeline exists, integrate the stages and
   workflow rules rather than replacing it.
3. Select an approved image with Bash and the project toolchain. Confirm that an
   isolated runner can execute it without privileged mode or deployment secrets.
   Use the project's CI Lint tool to validate the complete, integrated YAML.
4. Open an isolated MR. Confirm all three jobs run and test each script failing
   and one script missing. Also verify a default-branch push produces a pipeline;
   a feature-branch push without an MR intentionally does not.
5. Restore the scripts and record a successful run. On GitLab Premium or
   Ultimate, enable merged results pipelines (or merge trains) and verify that
   the required pipeline tests the current target branch together with the MR.
   If unavailable, have a maintainer require the source branch to be up-to-date
   before merge. A conflict fallback to a standard MR pipeline is not a
   merge-result check. Confirm fork settings before allowing contributor code
   to run in the parent project.

## Review Cycle

Record the MR revision and successful pipeline URL in the Review-Cycle Log, then
request one review for the whole batch. Hosted verification and merge policy
remain explicit adoption steps, not outcomes claimed by copying the file.
