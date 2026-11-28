# Backend

This repository does not own a server, database, worker, or migration. The static page consumes the separately maintained Villa Payment3 development backend. That backend owns validation and the resulting redirect. The bank sandbox owns its SDK UI and authentication. The callback destination owns receipt and any storage of returned parameters.

See the [interface map](../api.md) and [environment map](../environments.md). Do not add production configuration to this harness.
