# OpenShelves

OpenShelves is a collaborative publishing platform with separate services for identity and content.

| Service | Responsibilities | Documentation |
| --- | --- | --- |
| [Auth](auth/) | Accounts, authentication, roles and trust scores | [Auth guide](auth/README.md) |
| [Core](core/) | Content, media uploads, search and governance | [Core guide](core/README.md) |

## Working with the services

Run each service's commands from its directory. Each has its own Docker Compose file, environment template, dependencies and tests. Keep local environment files and private keys out of version control.

See the [architecture report](core/docs/technical-report.md) for how the services interact.

## History

The original histories of `openshelves-auth` and `openshelves-core` are the two parents of the initial integration commit. Each service had its files at the repository root before the integration.
