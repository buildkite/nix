# Contributing

## Validate a change

With Nix flakes enabled, evaluate all package outputs and build and run the
agent for your current system:

```sh
nix flake check --all-systems --no-build --no-update-lock-file
nix run --no-update-lock-file .#buildkite-agent -- --version
```

Keep `flake.lock` updates in separate, reviewed PRs from agent version bumps.

The [Buildkite pipeline](.buildkite/pipeline.yml) checks the manifest against
published checksums, evaluates all package outputs, and builds and runs the agent
natively on each platform. It runs on same-repository PRs without publishing
credentials. The required `buildkite/nix` status must pass on an up-to-date
branch.

The Open Source cluster uses `hosted` for Linux amd64, `nix-linux-arm64` for
Linux arm64, and `macos` for macOS arm64.

## Publish the agent package

After publishing the GitHub release, **Agent - Release - Stable** triggers
**Nix - Release Agent** on `buildkite/nix`'s `main`. The trigger passes no
release parameters, and a Nix failure does not fail the Agent release. The
[publisher](scripts/propose-nix-release.sh) selects the highest published
stable v4 release from GitHub and uses its published checksums.

The publisher opens or reuses a PR that changes only
[`nix/release.json`](nix/release.json) and requests auto-merge. CODEOWNERS review
applies to other changes. Auto-merge still waits for the required Buildkite
check and GitHub approvals, including the organisation's required approval.

Buildkite Exchange verifies the publishing pipeline's commit against
`buildkite/nix`'s `main`. It issues a short-lived GitHub App token with contents
and pull-request write access to `buildkite/nix` only, without ruleset bypass.
The Agent trigger and the Nix validation pipeline do not get that token.

If validation fails, follow the PR's `buildkite/nix` status to the Buildkite
build. To catch up, or to refresh an unmodified bump branch after `main`
advances, start a new **Nix - Release Agent** build on `main` without parameters.
The publisher skips equal or older versions and does not reopen a deliberately
closed PR.
