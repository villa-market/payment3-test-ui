# Gotchas

- A local page still contains external payment actions. Rendering the shell is an offline smoke only if neither action is invoked.
- The prefilled diagnostic callback is external. Do not send it test records or payment data. Obtain an approved sandbox destination before exercising the integration.
- A backend error page is not the expected failure redirect. Check the response path with the maintainers in the approved sandbox before drawing conclusions.
