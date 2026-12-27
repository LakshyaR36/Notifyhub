\# NotifyHub — Software Requirements Specification



| Field | Value |

|---|---|

| Version | 0.1 |

| Status | Initial draft |

| Phase | Requirements engineering |

| Date | 27 December 2026 |



\## 1. Purpose



This document defines the initial scope and requirements for NotifyHub. It will guide domain modelling, architecture, implementation and testing. Requirements may be refined as the design develops.



\## 2. Problem and product vision



Applications commonly need to send email, SMS and push notifications. Building and operating this infrastructure in-house takes engineering time and ongoing operational effort that could otherwise be spent on the organisation's core product.



NotifyHub aims to provide a developer-friendly notification platform that applications can integrate through APIs. It will manage the notification-processing lifecycle, while using external providers to perform delivery. The goal is to make integration straightforward and the underlying operation dependable and observable.



\## 3. Users and core concepts



\- \*\*Tenant:\*\* An organisation or customer account using NotifyHub.

\- \*\*Application:\*\* A product or service owned by a tenant and integrated with NotifyHub. A tenant may own multiple applications.

\- \*\*Developer:\*\* A user who configures an application, manages credentials and integrates the API.

\- \*\*Recipient:\*\* The end user who receives a notification.

\- \*\*Delivery provider:\*\* An external service that performs email, SMS or push delivery.

\- \*\*Platform administrator:\*\* An operator responsible for NotifyHub's security, configuration and operational health.



A tenant's data, credentials, configuration and usage information must be isolated from those of other tenants.



\## 4. Primary user journey



1\. A developer registers and signs in to the NotifyHub portal.

2\. The developer creates or joins a tenant and creates an application.

3\. The developer generates an API key and configures it securely in the client application.

4\. The client application submits a notification request to the NotifyHub API.

5\. NotifyHub authenticates the request, identifies its tenant and application, validates it, and durably records it.

6\. NotifyHub acknowledges acceptance. Processing and delivery continue asynchronously.

7\. A worker sends the notification through the configured provider. NotifyHub records processing and delivery outcomes and handles eligible failures.

8\. The developer can inspect notification history, status and relevant failure details in the portal or through the API.



An HTTP `202 Accepted` response means that NotifyHub has durably accepted the request for processing. It does not mean that the provider has sent the message or that the recipient has received it.



\## 5. Functional requirements



\### 5.1 Accounts, tenants and credentials



\- \*\*FR-01:\*\* The platform shall support developer registration and authentication.

\- \*\*FR-02:\*\* The platform shall support tenant and application creation and management.

\- \*\*FR-03:\*\* Each application shall belong to a tenant.

\- \*\*FR-04:\*\* The platform shall generate unique API keys for applications, show the secret to the user only at creation, and store a secure verifier rather than the plaintext key.

\- \*\*FR-05:\*\* The platform shall support API-key validation, revocation and rotation. A replacement key should be usable before the old key is revoked, allowing a controlled rotation.

\- \*\*FR-06:\*\* The platform shall enforce tenant-scoped authorization for all tenant-owned resources.



\### 5.2 Notification submission and processing



\- \*\*FR-07:\*\* The platform shall expose an authenticated REST API for submitting notification requests.

\- \*\*FR-08:\*\* The platform shall validate requests before accepting them and assign each accepted notification a unique identifier.

\- \*\*FR-09:\*\* The processing design shall be channel-independent. Email is the first fully implemented channel; SMS and push are future extensions.

\- \*\*FR-10:\*\* The platform shall support notification templates and template data.

\- \*\*FR-11:\*\* The platform shall durably record an accepted notification before acknowledging acceptance.

\- \*\*FR-12:\*\* Accepted notifications shall be processed asynchronously, independently of the client request.

\- \*\*FR-13:\*\* The platform shall maintain notification status and relevant delivery-attempt history.



\### 5.3 Delivery reliability



\- \*\*FR-14:\*\* The platform shall integrate with external delivery providers through a provider abstraction.

\- \*\*FR-15:\*\* The platform shall retry eligible transient failures according to a defined retry policy.

\- \*\*FR-16:\*\* The platform shall provide a dead-letter or equivalent recovery path for events that exhaust their retry policy.

\- \*\*FR-17:\*\* The platform shall handle repeated event processing idempotently where possible, using stable identifiers and deduplication. Provider-supported idempotency shall be used where available. The design shall account for uncertain outcomes when a provider does not support idempotency.

\- \*\*FR-18:\*\* The platform shall use a reliable mechanism to ensure that a committed notification is not silently lost before its processing event is published. The initial design direction is the Transactional Outbox Pattern.



\### 5.4 Capacity, fairness and visibility



\- \*\*FR-19:\*\* The platform shall support configurable tenant quotas and controlled processing rates that respect provider capacity.

\- \*\*FR-20:\*\* The platform shall support notification priorities and validate requested priorities against tenant permissions and platform policy.

\- \*\*FR-21:\*\* Scheduling shall consider both tenant fairness and notification urgency, while preventing lower-priority work from waiting indefinitely.

\- \*\*FR-22:\*\* Developers shall be able to inspect notification history, status and relevant failure details for their own tenant and applications.

\- \*\*FR-23:\*\* The platform shall expose tenant-level usage information and operational visibility into processing failures and queue health.



\## 6. Non-functional requirements



\- \*\*Reliability:\*\* Once a request is acknowledged as accepted, it must be durably recorded and recoverable for processing. Failures must be visible and handled through defined policies.

\- \*\*Security:\*\* Credentials and customer data must be protected. Requests and resources must be authorised against the authenticated tenant.

\- \*\*Tenant isolation:\*\* One tenant must not be able to read or modify another tenant's resources, even when it knows a resource identifier.

\- \*\*Scalability:\*\* Processing capacity should be increased independently of request ingestion where practical. Queue growth and provider limits must be monitored and managed.

\- \*\*Performance:\*\* Request acknowledgement should not wait for final notification delivery. Specific latency targets will be defined after workload assumptions are established.

\- \*\*Observability:\*\* The platform should provide structured logs, metrics and traceable notification identifiers across processing stages.

\- \*\*Maintainability:\*\* Components should have clear responsibilities, be testable and be capable of evolving without unnecessary coupling.



\## 7. MVP scope



The MVP will establish a channel-independent notification-processing core and implement \*\*email as the first complete delivery channel\*\*.



\### Included in the initial scope



\- Developer, tenant and application management.

\- Application API keys and their lifecycle.

\- Authenticated notification submission API.

\- Durable notification records and asynchronous processing.

\- Email provider integration.

\- Basic templates and template data.

\- Delivery status and attempt history.

\- Retry handling, idempotency controls and failure recovery.

\- Basic tenant isolation, quotas and operational visibility.



\### Deferred until after the core is proven



\- SMS and push delivery integrations.

\- Advanced scheduling and service-tier policies.

\- Extensive analytics and advanced dashboard features.

\- Public SDKs and broader provider integrations.



\## 8. Initial technical direction



The following technologies are current candidates for the implementation, not irreversible architectural decisions:



\- \*\*Java and Spring Boot:\*\* Backend application development.

\- \*\*PostgreSQL:\*\* Durable application data and notification records.

\- \*\*Apache Kafka:\*\* Asynchronous event transport.

\- \*\*Redis:\*\* A potential choice for caching and rate-limiting support.

\- \*\*Docker:\*\* Local development and packaging.



The initial implementation should favour clear module boundaries. Service decomposition and deployment topology will be decided during architecture design, based on the requirements and operational trade-offs rather than assumed in advance.



\## 9. Assumptions and open questions



\### Assumptions



\- Customers integrate through an API and do not operate NotifyHub's internal infrastructure.

\- External providers perform the actual message delivery.

\- Provider capabilities differ; delivery confirmation and idempotency may not be available from every provider.

\- Email is sufficient to validate the initial end-to-end processing lifecycle.



\### Open questions



\- Which email provider should be used for the first implementation?

\- What are the initial request-rate, throughput and latency targets?

\- What tenant quotas and priority levels should the first release support?

\- Which authentication method will protect the developer portal?

\- What retention period should apply to notification records and delivery logs?

\- Which deployment environment and operational budget will the MVP target?



\## 10. Initial acceptance criteria



The first end-to-end MVP milestone will be considered demonstrated when:



1\. A developer can create a tenant and application and generate an API key.

2\. An authenticated client can submit a valid email notification and receive an acceptance response only after the request is durably recorded.

3\. The notification is processed asynchronously and submitted to the configured email provider.

4\. The system records the processing outcome and exposes it to the owning tenant.

5\. Transient failures can be retried, and repeated event processing is handled without avoidable duplicate side effects.

6\. A tenant cannot access another tenant's notification or application data.



\---



\*This is an initial requirements baseline. Detailed API contracts, domain models, state transitions, service boundaries, security controls and measurable service-level targets will be specified in later design documents.\*



