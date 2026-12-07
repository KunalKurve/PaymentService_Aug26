# Payment Service

Payment creates payment links through payment-provider integrations for the ecommerce platform. It is a Java 17 and Spring Boot service in a five-repository microservice system.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product/category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | Registration, login, roles, and user/token operations | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| **Payment** (this repository) | Payment initiation and provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

## Application overview

`PaymentController` accepts a payment request and delegates to `PaymentService`, which uses a gateway interface to create and return a provider payment-link URL. The request DTO contains `amount`, `phone`, `name`, `email`, and `orderId`.

The service contains Stripe and Razorpay gateway implementations. Stripe is currently the primary/default gateway selected by Spring. Its implementation creates a USD recurring price and a payment link; the current product name and completion redirect are fixed in the implementation. A Razorpay link implementation is also present and uses INR. Configure and review provider-specific currency, amount units, product/plan, callback, and redirect settings for the intended application before using live credentials.

The Stripe webhook route currently accepts a raw event body and logs it; it does not yet verify the webhook signature or process payment state. Treat webhook handling as a development stub rather than an order-fulfillment integration.

## REST API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/payment` | Create a payment link; JSON body fields: `amount`, `phone`, `name`, `email`, `orderId`; returns the payment-link URL as text |
| `POST` | `/stripeWebhook` | Receive a Stripe event body (currently logged only) |

## Technology and configuration

- Java 17 and Spring Boot Web
- Stripe Java SDK (default gateway)
- Razorpay Java SDK (alternate implementation)

Review [`src/main/resources/application.properties`](src/main/resources/application.properties) for provider configuration. Supply Stripe and/or Razorpay test credentials through a secure configuration mechanism; never commit live keys or webhook secrets. Use provider test/sandbox environments while developing.

## Run and test

From the repository root:

```bash
./mvnw spring-boot:run
./mvnw test
```

On Windows, use `mvnw.cmd` in place of `./mvnw`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
