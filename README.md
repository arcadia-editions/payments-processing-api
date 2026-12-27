# payments-processing-api

> [!IMPORTANT]
> **The application was not built from the new specs.** `main` is the current spec, and `website-docs/2026-12` the original one.
>
> Which code corresponds to which tag of the specs is in the README of each service: [payments-processing-service-java](https://github.com/arcadia-editions/payments-processing-service-java).

AsyncAPI-first service repository for the Arcadia Editions payment contracts.

The latest release is [`release/service-all/v0.3.0`](https://github.com/arcadia-editions/payments-processing-api/tree/release/service-all/v0.3.0); the microservice was built from [`release/service-all/v0.2.2`](https://github.com/arcadia-editions/payments-processing-api/tree/release/service-all/v0.2.2).

It takes part in the [Place Order flow](https://github.com/arcadia-editions/orders-domain/blob/main/business-flows/place-order-flow.zfl) of [orders-domain](https://github.com/arcadia-editions/orders-domain).

## Contents

- [SUMMARY.md](./SUMMARY.md): bounded context description, scope, and main domain elements
- [CHANGELOG.md](./CHANGELOG.md): documentation change history for this repository
- [domain-model.zdl](./domain-model.zdl): source of truth for the payment aggregate, lifecycle, commands, and events
- [asyncapi.yml](./asyncapi.yml): AsyncAPI contract generated from the ZDL model
- [openapi.yml](./openapi.yml): HTTP API contract generated from the ZDL model
- [avro/](./avro/): Avro event schemas referenced by the AsyncAPI document
