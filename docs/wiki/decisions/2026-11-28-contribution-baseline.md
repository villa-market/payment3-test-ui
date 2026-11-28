# Document the standalone baseline without preempting other PRs

## Date and status

2026-11-28 · proposed for maintainer review.

## Context

The standalone repo lacks contributor checks, a local wiki and a documented relationship to the proposed parent import. A parallel PR adds a pinned design pointer.

## Options considered

Use the only standalone integration branch, base the kit on the unmerged move proposal, or apply the kit to the parent repository. For design, replace the pointer with an expanded page or keep the pointer byte-for-byte and link a separate workflow.

## Decision

Target standalone main. Document the proposed move without assuming cutover. Keep the same DESIGN.md contents as the pointer PR and put contributor workflow in its own document. Use the Villa-only Gortex graph for navigation and the repository wiki for retained knowledge.

## Why

A main-based docs PR avoids depending on the proposed move. Matching pointer blobs let Git coalesce the two additions rather than create an add/add conflict. A Villa-only graph keeps unrelated repositories out of lookups, and the wiki makes decisions available from a plain checkout.

## How and who

The contribution-kit implementer compared branch, deployment and PR metadata, the baseline tree, and the Villa WebMCP graph conventions. Adoption and any later cutover remain with the Villa Payment3 maintainers.

## Consequences

The kit does not deploy anything, change settings, start a graph daemon, alter the payment page or settle any other PR. The workflow page is the place to update contributor design rules.

## Verification

Run the three offline checks in [CONTRIBUTING.md](../../../CONTRIBUTING.md#repository-wide-checks). Compare the DESIGN.md blob to [the pointer PR](https://github.com/villa-market/payment3-test-ui/pull/2) and confirm the application artifact is unchanged.
