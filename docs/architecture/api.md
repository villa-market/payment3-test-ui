# API and integration contracts

| Interface | Consumer | Contract and error behavior | Verification |
|---|---|---|---|
| Static page `/` or `/index.html` | Browser | One HTML file, no routing or application build | Local visual smoke |
| Payment3 development card-payment endpoint | Redirect check and sandbox form | The app expects a callback redirect for a failed test request; raw server errors are a separate failure mode | Maintainer-approved sandbox check |
| External bank SDK | Sandbox form | Loaded on demand; failures are surfaced by the browser harness | Sandbox only |
| Callback | Test operator | Return status and test correlation fields; destination controls any retention | Use an approved callback and synthetic inputs only |

The implementation reference is [index.html](../../index.html). This checkout does not version the backend contract or supply private service configuration.
