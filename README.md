# Payment3 Test UI

A single-page developer harness for validating redirect handling and the sandbox payment form used by Villa Payment3.

Start with [the onboarding guide](docs/START-HERE.md), then use the [contribution workflow](CONTRIBUTING.md).

## Branches: where to work

Development trunk: `main`

- Base each change on the current development trunk. Open a task branch using `docs/<slug> or work/<issue>-<slug>` and target the development trunk with your PR unless the maintainer documents an exception.
- Branch and environment mapping: `main` is the only standalone integration branch and GitHub default. No standalone dev/prod deployment or release pipeline is recorded. The page is a local static artifact that targets a separate development API. The proposed import into [Villa Payment3](https://github.com/villa-market/villaPayment3/pull/205) is not on its default branch, so it does not change this PR base.
- Release and deployment branches are not development bases. Verify the target branch and environment before you open a PR or deploy.

## Run and verify

See [local setup](CONTRIBUTING.md#prerequisites-and-first-run) and the [active plan](docs/PLAN.md).

## What the page checks

- **Test Backend Redirect** checks that an unsuccessful test request yields a callback redirect rather than a raw server error. This path does not load the bank SDK.
- **Load KBank Payment Form** loads the external sandbox SDK on demand for an approved end-to-end test. The harness displays the return outcome and callback parameters. Never use real card or customer data.

The default callback goes to a third-party diagnostic service. It is not a safe destination for real data. Use an approved sandbox callback for any interactive test.

## Tools and knowledge

Gortex is the standard code-graph tool for Villa navigation. Use the [Villa-only setup guide](docs/wiki/how-to/use-gortex.md), and verify graph findings against source.

The [repository wiki](docs/wiki/index.md) is the knowledge base. Update it in the same PR as changes that affect it.

## Find your way

- [Architecture and dependencies](docs/architecture/index.md)
- [Project wiki and decisions](docs/wiki/index.md)
- [Surface design reference](DESIGN.md) and [design contribution process](docs/design-workflow.md)
- [Team and agent rules](AGENTS.md)
- [Report a security issue privately](SECURITY.md)
