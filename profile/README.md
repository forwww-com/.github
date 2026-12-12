# Fenix

Fenix is a modular platform for Laravel. It gives your project a shared admin
panel for managing content, customers, and sales. Start with Fenix Admin and
add the modules your project needs.

## Packages

### Development

- **fenix/lab** — Local sandbox for integration testing and UI previews.
- **fenix/hello** — Starter template for new Fenix packages.
- **fenix/dev-kit** — Architecture documentation, asset build tools, package standards, and development workflows.

### UI

- **fenix/ui** — Reusable Blade components for forms, navigation, and other common interfaces.
- **fenix/theme-default** — Default theme, colors, and UI styles.

### Core

- **fenix/core** — Shared backend services, authentication, roles, and permissions.
- **fenix/admin** — The admin panel with shared navigation, user management, and settings.
- **fenix/localization** — Manage languages, translations, and language selection.
- **fenix/media-library** — Upload and manage images, files, and private attachments.

## Modules

Modules add features to your project and give you a place to manage them in
Fenix Admin. For example, add Pages to edit landing pages, CRM to work with
customers and conversations, or Shop to manage your catalog and orders.

- **fenix/blog** — Write and publish posts, organize them with categories and tags, and manage comments.
- **fenix/pages** — Build localized landing pages from configurable content blocks.
- **fenix/crm** — Manage customers, sales funnels, conversations, and orders.
- **fenix/shop** — Manage products, pricing, checkout, payments, and orders.
- **fenix/assistant** — Add an AI chat widget to your site and review conversations.
- **fenix/job** — Monitor freelance listings and send new matches to messanger.

## How it fits together

Fenix Admin brings user access, navigation, forms, translations, and media into
one panel. When you add CRM, your team gets a CRM workspace inside that panel.
The other modules follow the same approach, with their own screens for managing
content, products, conversations, or listings.

Each package has its own repository, documentation, and release cycle. This
lets you add features as your project grows and update packages independently.

## Goals

- Build on Laravel conventions.
- Keep features organized in packages with clear responsibilities.
- Give teams one place to manage their projects.
- Support maintainable development with documented workflows.

---

Built with ❤️ using Laravel.
