# Commerce76

## Goal

Commerce76 is a merchant operations platform for small and medium online stores. It brings store events, shipping, customer messages, and AI-assisted support into one workspace with clear approval controls.

The product targets merchants who use tools like Shopify and WhatsApp Business but lack an operations team. It helps them respond faster, recover carts, catch delivery problems, and keep automation under human control.

## Existing Features

- Responsive merchant dashboard with workspace signup, login, password reset, and tenant-scoped data.
- Database-driven module catalog with a Go module registry and provider adapters.
- Shopify, WhatsApp Business, and EasyPost integrations, plus placeholders for WooCommerce and Klaviyo.
- OAuth and embedded signup flows for Shopify and Meta, plus manual credential setup.
- AES-256-GCM encrypted provider credentials bound to each tenant and module.
- Provider signature checks, canonical events, deduplicated webhook ingress, retries, dead letters, and manual replay.
- Transactional order, shipment, and conversation projections with an action outbox.
- Real provider tools for Shopify storefront search, ShopifyQL analytics, discount creation, WhatsApp templates, and EasyPost tracker registration.
- Authenticated JSON-RPC MCP endpoint that discovers tools by active modules and feature flags.
- Human approval and autonomous modes, discount ceilings, and execution-time permission checks.
- Optional Anthropic customer analyst that drafts or sends replies inside the WhatsApp 24-hour service window.
- Operations center with daily briefings, carrier metrics, checkout recovery, delivery exceptions, policies, privacy requests, and campaign drafts.
- Built-in scheduler and background worker, with no extra cron process needed.
- Configuration through `.env` or `~/.config/Commerce76/config.ini`, with validation and secret redaction.
- Go unit tests, Godog BDD scenarios, and Playwright browser tests for dashboard flows.

## Next Steps

- **WooCommerce and Klaviyo adapters** — Ship the two placeholder modules as working integrations. This widens the addressable market beyond Shopify stores.
- **Guided provider onboarding** — Add a step-by-step setup checklist with live credential checks and webhook test buttons. This shortens the path to first value for new merchants.
- **Live provider sandbox tests** — Add opt-in sandbox test accounts and recorded fixtures for Shopify, Meta, and EasyPost. This reduces the risk of launch failures with real stores.
- **Team roles and audit log** — Add staff invites, owner/agent/viewer roles, and a filterable audit trail. This makes the product usable by growing stores that need shared access.
- **More messaging channels** — Add email and SMS adapters through Klaviyo or Twilio. This lets merchants reach customers outside WhatsApp.
- **Billing and usage plans** — Add Stripe subscriptions, plan limits, and usage meters for AI actions and messages. This turns the project into a sellable SaaS product.
- **Public MCP with OAuth** — Add OAuth discovery and SSE support to the MCP endpoint. This lets external AI clients connect safely without workspace session cookies.
- **Production deployment package** — Add Docker Compose or Helm, health metrics, structured logs, and backup steps. This cuts the work needed to run Commerce76 outside local development.
- **Analytics and revenue view** — Add dashboards for recovered carts, response time, delivery exceptions, and AI action results. This gives merchants a clear reason to return daily.
