# Frontend

One page, [index.html](../../../index.html), served at `/` or `/index.html` by a local static server. It owns the input form, loading state, result panel and on-page log. There is no router, package build, translation pipeline or committed tweak-bar integration.

The redirect-only action exercises the backend response without loading the payment SDK. The other action loads the external sandbox SDK on demand. The page reports redirect or error state without owning the payment result. Use the [local visual smoke](../../../CONTRIBUTING.md#prerequisites-and-first-run) without clicking either payment action.

Use the [surface design reference](../../../DESIGN.md) and [contribution design process](../../design-workflow.md) for changes.
