# Payment Service

Payment handles payment initiation and payment-provider integrations for the ecommerce platform. It is one of five independently maintained Java/Spring Boot microservices.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product and category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | User registration, authentication, and session/token handling | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| **Payment** (this repository) | Payment initiation and payment-provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry for service registration and discovery | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

These are separate repositories; this repository does not provide a top-level launcher or deployment orchestrator.

## This service

The service exposes REST endpoints for initiating payments and includes integrations for Razorpay and Stripe, including a Stripe webhook controller. The project targets Java 17 and uses Spring Boot.

## Requirements and configuration

- Java 17
- Credentials and settings for the payment provider(s) you intend to use

Review [`src/main/resources/application.properties`](src/main/resources/application.properties) and configure provider credentials securely for your environment. Never commit live payment credentials or webhook secrets.

## Run locally

From the repository root:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Run tests with `./mvnw test`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
