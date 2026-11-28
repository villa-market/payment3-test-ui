# Architecture of Payment3 Test UI

This directory describes the current system. Update it with implementation changes. For decisions and rejected alternatives, use the [wiki](../wiki/index.md).

## System at a glance

- [Frontend](frontend/overview.md): One static HTML document with inline CSS and vanilla JavaScript. There is no router or frontend build step.
- [Backend](backend/overview.md): This repository owns no backend. The browser harness is a client of the separate Villa Payment3 development integration.
- [Components and boundaries](components.md)
- [Data and lifecycle](data.md)
- [API and integration contracts](api.md)
- [Dependencies](dependencies.md)
- [Environments](environments.md)
- [Architecture decisions](decisions.md)
- [Glossary](glossary.md)

Start at [START-HERE](../START-HERE.md) if you need an initial checkout.
