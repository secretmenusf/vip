# Secret Menu VIP - LLM Context

> Private VIP culinary membership & weekly chef-crafted organic meals in the San Francisco Bay Area.

**Live Site**: https://secretmenu.vip
**Hosting**: 100% Native Hanzo Cloud Sites Plane (`s3://hanzo-sites/secretmenusf/vip` via Hanzo Edge)

## Tech Stack (100% Native Hanzo Backend & Hosting)

| Layer | Technology |
|-------|------------|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS + shadcn/ui (Radix) |
| State | React Context + TanStack Query + Zustand |
| Backend / DB / Auth / Storage / Realtime | **Hanzo Base** (`https://secretmenusf.hanzo.app/v1/base/*`) + **Hanzo IAM OAuth2** |
| AI Chat | **Hanzo API** (`https://api.hanzo.ai/v1/chat/completions`) |
| Analytics | **Hanzo Analytics / Hanzo Insights** (zero third-party ad trackers) |
| Support Tickets | **Hanzo Base** (`sm_support_tickets` collection) |
| Payments | Stripe (subscriptions) + Square + Crypto (wagmi/viem) |
| 3D | Three.js + React Three Fiber |
| Hosting & Deploy | **Hanzo Sites Plane** (`hanzo.yml` + `hanzoai/ci/v2/bin/site`) |

## Environment Variables

```env
VITE_HANZO_BASE_URL=https://secretmenusf.hanzo.app
VITE_SITE_VARIANT=vip
VITE_STRIPE_PUBLISHABLE_KEY=
VITE_HANZO_INSIGHTS_URL=
```

## Commands

```bash
bun install        # Install dependencies
bun run dev        # Start dev server (port 5173)
bun run lint       # Lint TypeScript/React
bun run build      # Build for production
```
