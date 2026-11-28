# Keep redirect verification independent of the sandbox form

## Date and status

2026-02-19 · accepted in the initial implementation. This is a retrospective record.

## Context

A developer needs to distinguish a backend redirect problem from SDK loading or sandbox authentication.

## Options considered

The initial implementation supports both redirect-only verification and a full sandbox form. Two possible alternatives are relying only on the full form or owning a separate local test backend. The commit does not record a formal alternatives review.

## Decision

Ship a single static document with a dedicated redirect-only action and a separate SDK-backed sandbox-form action. Leave payment processing in the external backend.

## Why

The split makes it possible to exercise redirect handling without waiting for the bank form. Keeping the SDK path allows an authorized tester to check the integration end to end separately.

## How and who

Recorded by the initial repository contributor in [the implementation commit](https://github.com/villa-market/payment3-test-ui/commit/fbcb56126f55ce189d22d6a344d5be8487b979f0), whose subject identifies redirect verification as the purpose. The rationale above is inferred from that commit and the checked-in controls. No separate approval record is claimed.

## Consequences

No app build or backend is installed from this repo. The two interactive paths still require an approved environment, synthetic inputs and callback, and must not be included in an offline smoke.

## Verification

Both controls exist in [index.html](../../../index.html). The [contributor guide](../../../CONTRIBUTING.md#repository-wide-checks) separates local rendering from integration testing.
