# REST API Versioning and Maintenance Policy

- [Introduction](#introduction)
- [Versioning Principles](#versioning-principles)
- [API Lifecycle Stages](#api-lifecycle-stages)
- [Transition Periods](#transition-periods)
- [Migration Guidelines](#migration-guidelines)
- [Notifications](#notifications)
- [API versions and transition deadlines](#api-versions-and-transition-deadlines)

## Introduction

This document describes the versioning strategy for the Estfeed Datahub REST APIs, including lifecycle stages, deprecation timelines, and transition rules.

## Versioning Principles

- REST APIs are versioned using a **major version number** in the URL:
  - Example:  
    - `https://datahub.elering.ee/api/v1/...`  
    - `https://datahub.elering.ee/api/v2/...`

- **Minor changes** (non-breaking) may be introduced without creating a new version.  
- **Breaking changes** always result in a new major version.

## API Lifecycle Stages

Each API version goes through the following stages:

1. **Active** – Fully supported and maintained.  
2. **Deprecated** – Still accessible but scheduled for shutdown.  
3. **Retired** – Disabled and no longer accessible.

## Transition Periods

- A **minimum 6-month transition window** is guaranteed after a version is marked as *Deprecated*.   
- During this period both old and new versions run in parallel. 

## Migration Guidelines

- Always start new integrations with the **latest active version**.    
- If using a deprecated version:
  - Plan migration **before the retirement date**.  
  - Follow the published migration guides if any for smooth transition.  
- Detailed information regarding the versions can be found from this documentation and from Swagger.

## Notifications

- All version changes are communicated via:
  - Email is sent to administrators that are marked in the agreement.
  - Changes are documented in Github.
  - API error headers (where applicable). 
- Breaking changes will **never** be introduced without announcing a deprecation timeline.


## API versions and transition deadlines

| Type   | Endpoint                                                        | Version | Status     | Valid from date | Deprecated date | Retirement date | Notes                                                                                                                          |
|--------|-----------------------------------------------------------------|---------|------------|-----------------|-----------------|-----------------|--------------------------------------------------------------------------------------------------------------------------------|
| POST   | /api/v2/agreements                                              | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v2/agreements                                              | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v2/agreements/{id}                                         | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v2/metering-points/{eic}/agreements                        | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v2/agreements/export                                       | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| DELETE | /api/v2/agreements/{id}                                         | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| POST   | /api/v2/agreements/bulk                                         | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| PUT    | /api/v2/agreements/{id}                                         | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| PUT    | /api/v2/agreements/{id}                                         | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| PUT    | /api/v2/meter                                                   | v2      | active     | 10.11.2025      | -               | -               |                                                                                                                                |
| PUT    | /api/v3/metering-points/electricity/{eic}                       | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| PUT    | /api/v3/metering-points/aggregation/{eic}                       | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| PUT    | /api/v3/metering-points/natural-gas/{eic}                       | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v2/meter                                                   | v2      | active     | 10.11.2025      | -               | -               |                                                                                                                                |
| POST   | /api/v3/metering-points/electricity                             | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v3/metering-points/aggregation                             | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v3/metering-points/natural-gas                             | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v2/meter/search                                            | v2      | active     | 10.11.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v3/metering-points/electricity                             | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| GET    | /api/v3/metering-points/aggregation                             | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| GET    | /api/v3/metering-points/natural-gas                             | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v2/meter/search/customer                                   | v2      | active     | 10.11.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v3/customers/{customerEic}/metering-points/electricity     | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| GET    | /api/v3/customers/{customerEic}/metering-points/natural-gas     | v3      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v1/meter/search/border                                     | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/meter/eic/amount                                        | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/meter/eic/range                                         | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/meter-data                                              | v1      | deprecated | 22.11.2024      | 20.07.2026      | 31.01.2027      | From 20.07.2026, this endpoint cannot be used by grid operators or closed distribution network operators.                      |
| POST   | /api/v2/metering-data/electricity                               | v2      | active     | 20.07.2026      | -               | -               |                                                                                                                                |
| POST   | /api/V2/metering-data/natural-gas                               | V2      | active     | 17.11.2026      | -               | -               |                                                                                                                                |
| GET    | /api/V2/metering-data/natural-gas                               | V2      | active     | 17.11.2026      | -               | -               |                                                                                                                                |
| POST   | /api/v1/meter-data/status                                       | v1      | deprecated | 22.11.2024      | 30.06.2026      | 31.01.2027      | Please transition to V2. From 17.11.2026, gas metering data statuses can only be retrieved through the V2 API.                 |
| GET    | /api/V2/metering-data/status                                    | V2      | active     | 30.06.2026      | -               | -               | From 17.11.2026, gas metering data statuses can only be retrieved through this API.                                            |
| POST   | /api/v1/meter-data/search                                       | v1      | deprecated | 22.11.2024      | 26.06.2026      | 31.01.2027      | This version cannot be used to retrieve net metered quantities.                                                                |
| GET    | /api/v2/metering-data/electricity                               | v2      | active     | 26.06.2026      | -               | -               |                                                                                                                                |
| POST   | /api/v1/network-bill                                            | v1      | deprecated | 22.11.2024      | 20.07.2026      | 31.01.2027      |                                                                                                                                |
| POST   | /api/v2/network-bills                                           | v2      | active     | 20.07.2026      | -               | -               |                                                                                                                                |
| POST   | /api/v1/network-bill/search                                     | v1      | deprecated | 22.11.2024      | 20.07.2026      | 31.01.2027      |                                                                                                                                |
| PUT    | /api/v1/joint-invoice                                           | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/joint-invoice                                           | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/joint-invoice/search                                    | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/joint-invoice/download                                  | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/customer-authorization/search                           | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/connection-state/search                                 | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/connection-state/message                                | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/connection-state/message-history                        | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/connection-state/initiate                               | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/customer                                                | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/customer/search                                         | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/report/export/json                                      | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/report/export/excel                                     | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/report/search                                           | v1      | active     | 22.11.2024      | -               | -               |                                                                                                                                |
| POST   | /api/v1/data-distribution/search                                | v1      | active     | 22.11.2024      | -               | -               | From 31.03.2026, agreement messages are no longer generated. From 01.08.2026, metering data and V2 network bill messages are no longer generated. |
| GET    | /api/v2/data-distributions/agreement                            | v2      | active     | 17.09.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v2/data-distributions/metering-data/electricity            | v2      | active     | 26.06.2026      | -               | -               | Connections can be established, but no data is returned before 20.07.2026.                                                     |
| GET    | /api/v2/data-distributions/network-bill                         | v2      | active     | 26.06.2026      | -               | -               | Connections can be established, but no data is returned before 20.07.2026.                                                     |
| GET    | /api/v2/data-distributions/metering-point/electricity           | v2      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| GET    | /api/v2/data-distributions/metering-point/aggregation           | v2      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| GET    | /api/v2/data-distributions/metering-point/natural-gas           | v2      | upcoming   | Q1 2027         | -               | -               |                                                                                                                                |
| POST   | /api/v1/agreement-coordinations/bulk                            | v1      | active     | 13.10.2025      | -               | -               |                                                                                                                                |
| POST   | /api/v1/agreement-coordinations/{id}/approve                    | v1      | active     | 13.10.2025      | -               | -               |                                                                                                                                |
| POST   | /api/v1/agreement-coordinations/{id}/deny                       | v1      | active     | 13.10.2025      | -               | -               |                                                                                                                                |
| POST   | /api/v1/agreement-coordinations/{id}/cancel                     | v1      | active     | 13.10.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v1/agreement-coordinations                                 | v1      | active     | 13.10.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v1/agreement-coordinations/{id}                            | v1      | active     | 13.10.2025      | -               | -               |                                                                                                                                |
| GET    | /api/v1/aggregation-resources                                   | v1      | upcoming   | 01.05.2027      | -               | -               | Available in the public test environment from 01.02.2027.                                                                      |
| POST   | /api/v1/baseline-data                                           | v1      | upcoming   | 01.05.2027      | -               | -               | Available in the public test environment from 01.02.2027.                                                                      |
| GET    | /api/v1/baseline-data                                           | v1      | upcoming   | 01.05.2027      | -               | -               | Available in the public test environment from 01.02.2027.                                                                      |
| GET    | /api/v1/baseline-data/status                                    | v1      | upcoming   | 01.05.2027      | -               | -               | Available in the public test environment from 01.02.2027.                                                                      |




