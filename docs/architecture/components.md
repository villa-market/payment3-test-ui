# Components

| Component | Source | Responsibility | Verification |
|---|---|---|---|
| Static form and status panel | [index.html](../../index.html) | Test inputs, loading, outcome and on-page log | Local visual smoke |
| Redirect check | `testBackendRedirect` | Check the development backend redirect without loading the SDK | Maintainer-approved sandbox check |
| Sandbox form | `loadKBankForm` | Load and hand off to the bank sandbox SDK | Maintainer-approved sandbox check |

The development API, bank sandbox and callback receiver are external to this static checkout.
