# SageGUI - GDPR Compliance Management Interface

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

Web interface for managing GDPR data subject requests through the [CIRISAgent](https://github.com/CIRISAI/CIRISAgent) multi-source DSAR orchestration system.

## Overview

SageGUI provides a management interface for:
- Processing data subject access requests (DSARs) across multiple data sources
- Managing database connections and privacy schemas
- Tracking GDPR compliance metrics
- Generating audit reports

## Architecture

```
SageGUI (Next.js) → TypeScript SDK → CIRISAgent API → Data Sources
```

## Current Features

- Multi-source DSAR submission and tracking
- SQL database connector management
- YAML-based privacy schema editor
- Basic compliance reporting
- Role-based access control

## Installation

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- Running CIRISAgent instance with multi-source-dsar-orchestration branch

### Setup

```bash
git clone https://github.com/CIRISAI/SageGUI.git
cd SageGUI

# Install dependencies
pnpm install

# Copy environment configuration
cp .env.example .env.local
# Edit .env.local with your CIRISAgent API URL and credentials

# Start development server
pnpm dev
```

Visit http://localhost:3000

## Deployment

SageGUI is configured for deployment to Cloudflare Pages at **sage.ciris.ai**.

### Quick Deploy

```bash
# Install dependencies
npm install

# Build and deploy to Cloudflare Pages
npm run deploy
```

For detailed deployment instructions, environment configuration, and troubleshooting, see [DEPLOYMENT.md](./DEPLOYMENT.md).

### Project Structure

```
SageGUI/
├── app/                        # Next.js 14 App Router
│   ├── (dashboard)/           # Protected dashboard routes
│   │   ├── dashboard/         # Main dashboard
│   │   ├── data-sources/      # Connector management
│   │   ├── dsar/              # DSAR requests
│   │   ├── privacy-schemas/   # Privacy schema editor
│   │   ├── reports/           # Compliance reports
│   │   └── settings/          # System settings
│   ├── globals.css            # Global styles
│   ├── layout.tsx             # Root layout
│   ├── page.tsx               # Landing page
│   └── providers.tsx          # React Query provider
├── components/
│   └── layouts/               # Layout components (Sidebar, Header)
├── lib/
│   ├── ciris-sdk/            # TypeScript SDK
│   │   ├── client.ts         # Main CIRIS client
│   │   ├── transport.ts      # HTTP transport layer
│   │   ├── types/            # Type definitions
│   │   └── resources/        # API resources
│   └── utils.ts              # Utility functions
└── ...config files
```

### Environment Variables

```env
# Production (sage.ciris.ai)
NEXT_PUBLIC_API_URL=https://scoutapilb.ciris.ai
CIRIS_API_KEY=your-api-key
NEXTAUTH_URL=https://sage.ciris.ai
NEXTAUTH_SECRET=generate-with-openssl-rand-base64-32

# Local Development
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXTAUTH_URL=http://localhost:3000
```

## Privacy Schema Format

```yaml
version: 1.0
source:
  type: postgresql
  identifier: users_db
  
tables:
  users:
    pii_fields:
      - email: {type: email, purpose: authentication}
      - first_name: {type: name, purpose: identification}
    retention: 7_years
```

## Development Status

**Version**: 0.0.1 (November 2025)

### Current Release (v0.0.1)
This is the initial foundation release with:
- ✅ Project structure and configuration
- ✅ TypeScript SDK foundation (Transport, Resources, Types)
- ✅ Base page layouts and navigation
- ✅ Dashboard, Data Sources, DSAR, Privacy Schemas, Reports, Settings pages
- ✅ UI components structure (ready for shadcn/ui)

### Next Steps (v0.1.0)
- Implement React Query hooks for data fetching
- Add shadcn/ui components
- Connect pages to CIRISAgent API
- Add form validation with Zod
- Implement real-time DSAR progress tracking

### Planned (v1.0.0)
- REST API connectors
- Enhanced reporting with charts
- Bulk DSAR operations
- NextAuth authentication
- Privacy schema validation
- Internationalization

## License and ethical use

SageGUI is licensed under the **GNU AGPL-3.0** (see `LICENSE`). This project is intended
for **ethical use cases only**, as understood by the
[CIRIS Constitution](https://github.com/CIRISAI/CIRISConstitution). We state precisely how
that intention binds, because pretending a copyright license can carry it would be false:

- **The code license is pure AGPL-3.0, with no added restrictions.** The AGPL grants its
  freedoms without discrimination by field of use, and its terms (§7, §10) do not permit
  bolting an ethics clause onto it; a license modified to do so would no longer be the AGPL
  and would be incompatible with the ecosystem this project belongs to. The AGPL's network
  copyleft is itself the structural safeguard we rely on most: anyone operating a modified
  SageGUI as a service must offer its source to that service's users.
- **The name is where the ethics gate is enforceable.** "SageGUI" and the CIRIS marks
  (CIRIS is a trademark of CIRIS L3C) may be used only by deployments consistent with the
  CIRIS Constitution. Forks are welcome under the AGPL; calling an unethical deployment by
  this project's name is not.
- **The community is governed by the Constitution.** Contribution, maintainer support,
  partnership, and any commercial licensing beyond the AGPL are extended only to
  Constitution-aligned uses, at the maintainers' discretion.

If your use case needs a grant the AGPL does not give, the ethical-use review IS the
licensing conversation: contact the maintainers.

For proprietary modifications, contact `sales@ciris.ai` for commercial licensing.

## Commercial Support

CIRIS L3C offers:
- Commercial licensing for proprietary use
- Deployment assistance
- Privacy schema development
- Custom connector development

Contact: sales@ciris.ai

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## Acknowledgments

- Built with [Next.js](https://nextjs.org) and [shadcn/ui](https://ui.shadcn.com)
- Based on [ScoutGUI](https://github.com/CIRISAI/ScoutGUI) architecture
