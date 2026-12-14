# Agendé: case study

[agende.site](https://agende.site) is a multi-tenant SaaS for appointment booking that I designed, built and operate on my own. This repo explains how it works and why it's built that way. The source code is private.

## The problem

In Costa Rica, small service businesses mostly take bookings through WhatsApp chats and a paper notebook. That leads to double bookings, no-shows nobody follows up on, and no record of a client's history. Many of these businesses also need invoicing, inventory or client records in the same place, in Spanish.

## Who uses it

Barbershops, beauty salons, a dental clinic and a law firm.

## Features

- **Public booking page** for each business at its own URL, with services, staff, availability and its own colors and logo
- **Calendar** for admins and employees, with confirmations, cancellations and reschedule requests that the client approves or rejects from a link
- **Notifications** by email and WhatsApp, sent from the business's own WhatsApp number
- **Client records** that adapt to the business type: notes and photos for salons, health history and an odontogram for dental, case files for legal
- **Back office:** invoices and quotes as PDF, products and inventory per employee, expenses, payroll, tasks and reports
- **Subscription plans** (Trial, Starter, Pro, Business). Limits on employees, monthly appointments and features are enforced by the API.
- **Multiple locations** per business on the top plan

## Screenshots

| Calendar | Admin dashboard |
|---|---|
| ![Calendar](screenshots/calendar.png) | ![Admin dashboard](screenshots/admin-dashboard.png) |

| Public booking page | WhatsApp notification |
|---|---|
| ![Booking page](screenshots/booking-page.png) | ![WhatsApp notification](screenshots/whatsapp-notification.png) |

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>(staff and clients)"] --> Web["Next.js frontend"]
    Web -->|REST + JWT| API[".NET 8 Web API"]
    API --> DB[("PostgreSQL")]
    API -->|images and files| R2["Cloudflare R2"]
    API -->|HTML to PDF| PDF["Gotenberg"]
    API -->|webhooks| N8N["n8n"]
    API -->|one instance per business| WA["WhatsApp API"]
    N8N --> Resend["Resend (email)"]
    N8N --> WA

    subgraph VPS["VPS, Docker Compose"]
        Web
        API
        DB
        PDF
        N8N
        WA
    end
```

The backend is split into Domain, Application, Infrastructure and API projects. The frontend is a Next.js app with route groups for the marketing site, the business dashboard, the superadmin panel and the public booking pages. Everything runs as containers on one VPS.

## How tenant isolation works

All businesses share one PostgreSQL database. Every tenant-owned table has a `TenantId` column.

1. When staff log in, they get a JWT with a `tenantId` claim.
2. A middleware validates the token and puts the tenant ID in a scoped `ICurrentTenantService`.
3. `AppDbContext` adds a global query filter to every tenant-owned entity, so any EF Core query only returns rows for the current tenant, without each query having to remember it.
4. Public booking pages have no logged-in user. The API looks up the business by its URL slug, then scopes every query to that tenant's ID explicitly.
5. Emails are unique per tenant, not globally, so the same person can be a client at two businesses.

A second middleware checks the tenant's plan on each request and returns `402 Payment Required` once a trial has expired.

## Technical decisions and trade-offs

**1. Shared database with a `TenantId` column instead of one schema or database per tenant.**
One database to migrate, back up and monitor, which is the right size for a one-person operation. The cost is that isolation depends on the application layer being correct everywhere, instead of being guaranteed by the database. Next step: hardening tenant isolation to fail closed, so that any query without a resolved tenant returns nothing unless an endpoint explicitly and visibly opts out.

**2. Notifications go through n8n instead of being sent from the API.**
The API fires a webhook with the event data, and n8n builds and sends the email through Resend or the WhatsApp message. I can change templates and add flows without redeploying the API. The trade-off is one more service to keep running, and the calls are fire-and-forget: if n8n is down, the notification is lost. An outbox table with retries would fix that.

**3. Each business sends WhatsApp messages from its own number.**
The API creates one WhatsApp API instance per business, which the business links once by scanning a QR code. Clients get messages from the number they already know, which builds more trust than a shared platform number. The trade-off is that sessions can drop and the business has to reconnect, so the dashboard shows the connection status.

**4. One VPS with Docker Compose instead of a managed cloud platform.**
Fixed monthly cost and full control, which matters for a product priced for small Costa Rican businesses. The trade-off is a single point of failure and deploys that I run by hand with a script.

### What I would improve next

- Harden tenant isolation to fail closed (see decision 1).
- More automated tests. Today there is a small xUnit suite and a Playwright end-to-end suite (login, admin, employee, role permissions, responsive layout). The scheduling rules and plan limits need proper unit and integration tests, especially cross-tenant isolation tests.
- CI that builds, runs tests and deploys on every push to main.
- An outbox for notifications (see decision 2).

## Stack

- **Backend:** C#, .NET 8, ASP.NET Core Web API, EF Core, JWT auth, built-in rate limiting (login, registration, API)
- **Frontend:** TypeScript, Next.js, React, TanStack Query, Zustand, React Hook Form + Zod, Tailwind CSS
- **Data and storage:** PostgreSQL, Cloudflare R2
- **Integrations:** n8n, Resend, WhatsApp API, Gotenberg for PDFs
- **Infrastructure:** Docker Compose on a VPS
- **Testing:** xUnit, Playwright

## Links

- Live product: [agende.site](https://agende.site)
- Author: [Daniel Robles](https://github.com/DaRobles24)

Licensed under MIT (applies to this write-up and diagrams only).