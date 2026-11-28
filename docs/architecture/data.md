# Data and lifecycle

The harness uses transient form state and displays returned test status and correlation information in the browser. It has no owned durable storage or migrations. The payment backend owns payment state and the callback receiver controls any retention outside the browser. Avoid copying the on-page log, request, callback URL or filled inputs into GitHub. Use synthetic values and an approved callback for any interaction.
