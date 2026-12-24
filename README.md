<p align="center"><img src="docs/images/cover.png" alt="wacrm | WhatsApp CRM template" width="100%" /></p>

# wacrm | WhatsApp CRM template

![Next.js 16](https://img.shields.io/badge/Next.js%2016-245B79?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-594495?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-106554?style=flat-square) ![MIT](https://img.shields.io/badge/MIT-934327?style=flat-square)

Manage WhatsApp Business conversations in a shared inbox. Assign a chat to a teammate, add a note and move its deal through the sales pipeline. This is a fork of [Arnas Donauskas's wacrm](https://github.com/ArnasDon/wacrm).

[Quick start](#quick-start) · [Docker](docs/docker.md) · [REST API](docs/public-api.md) · [MCP server](docs/mcp.md) · [Upstream documentation](https://wacrm.tech/docs)

## Quick start

Use a current Node.js LTS release with npm, a Supabase project and a Meta app for WhatsApp Business. Use a test number and a separate database for development.

```sh
git clone https://github.com/techdev-haris/wacrm.git
cd wacrm
npm ci
cp .env.local.example .env.local
```

1. Follow the [Supabase guide](https://wacrm.tech/docs/supabase-setup) and apply the [migrations](supabase/migrations) in order.
2. Fill in the required values from [the environment example](.env.local.example). Keep the service role key and app secrets on the server. Keep `.env.local` out of Git.
3. Run `npm run dev` and open [localhost:3000](http://localhost:3000). Confirm you can sign in before you connect the test number.
4. Follow the [WhatsApp setup guide](https://wacrm.tech/docs/whatsapp-setup). Use a public HTTPS URL for webhook delivery. Check the [connection guide](docs/whatsapp-connection-troubleshooting.md) if verification fails.

Set `NEXT_PUBLIC_APP_LOCALE` to `en`, `ko`, `pt` or `es` in `.env.local` to select English, Korean, Brazilian Portuguese or Spanish. The [message catalogs](messages) contain the translations.

## What you can build

| Area | Included features |
| --- | --- |
| Customer service | Assign WhatsApp conversations to agents. Track status, add notes and organize contacts with tags and custom fields. |
| Sales | Import contacts from CSV and move deals through a Kanban pipeline linked to the original chats. |
| Messaging | Send approved templates and track delivery. Trigger workflows from a message or schedule. |
| AI assistance | Connect an OpenAI or Anthropic key for drafts and optional automatic replies. Review what you send to the provider before enabling this on live conversations. |
| Teams | Invite teammates, set access roles and review response times on the dashboard. |
| Integrations | Issue scoped REST API keys or connect the [MCP server](mcp-server), which starts in read-only mode. |

## Deployment

Use the [Docker guide](docs/docker.md) for a container deployment or the upstream [Hostinger instructions](https://wacrm.tech/docs/deployment-hostinger) for managed Node.js hosting. Before going live, verify the canonical URL, authentication redirects and webhook delivery. Use a separate set of production credentials.

## Local checks

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

## Documentation

The [upstream guides](https://wacrm.tech/docs) cover deployment and configuration. Their source lives in [ArnasDon/wacrm-site](https://github.com/ArnasDon/wacrm-site).

Key pages:

- [Getting started](https://wacrm.tech/docs/getting-started)
- [Supabase setup](https://wacrm.tech/docs/supabase-setup)
- [WhatsApp setup](https://wacrm.tech/docs/whatsapp-setup)
- [Environment variables](https://wacrm.tech/docs/environment-variables)
- [Deploy on Hostinger](https://wacrm.tech/docs/deployment-hostinger)
- [Architecture](https://wacrm.tech/docs/architecture)
- [Troubleshooting](https://wacrm.tech/docs/troubleshooting)
- [WhatsApp connection troubleshooting](./docs/whatsapp-connection-troubleshooting.md): what each "Save Configuration" error means, and the Meta code /
  trace id to quote to Meta support
- [Several WABAs on one deployment](./docs/multi-waba.md): one Meta
  App or several; how `META_APP_SECRET` takes a comma-separated list
- [Auth emails](./docs/auth-emails.md): what Supabase must allow so
  confirmation and password-reset links come back to *your* domain
  instead of `localhost:3000`, and how `/auth/callback` handles them

## Stack

- **App**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4.
- **Data**: Supabase (Postgres + Auth + Storage + RLS).
- **WhatsApp**: Meta Cloud API (official WhatsApp Business API).

## Contributing and license

Keep deployment-specific features in your own fork. Review the upstream [contribution guidelines](CONTRIBUTING.md) and [security policy](.github/SECURITY.md) before reporting a problem. Remove contact details and message content from examples.

Original work © 2026 Arnas Donauskas. Distributed under the [MIT license](LICENSE).
