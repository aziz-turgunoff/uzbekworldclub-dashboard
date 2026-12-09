# Uzbek World Club — Progress Dashboard

Internal progress dashboard for the Uzbek World Club fan project around the Uzbekistan national team's first FIFA World Cup (2026). One page shows the project phases and task status, live KPIs, match results and the product changelog. A small API route reads Telegram channel member counts.

Built end to end with Next.js and React as a single deployable app.

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS and shadcn/ui components
- Telegram Bot API (member counts), cached for 60 seconds

## What is in it

- `src/app/page.tsx` — the dashboard: phases with progress bars, task checklists, KPIs, match results
- `src/app/api/telegram/route.ts` — `GET /api/telegram`: member counts for the tracked Telegram channels
- `src/components/ui/` — shadcn/ui building blocks

## Run locally

```bash
npm install
BOT_TOKEN=<your Telegram bot token> npm run dev
```

Open http://localhost:3000. Without `BOT_TOKEN`, `/api/telegram` returns a 500 with the error `BOT_TOKEN not configured`.

## Environment

| Variable | Purpose |
| --- | --- |
| `BOT_TOKEN` | Telegram bot token used by `/api/telegram`. Set it as a server-side environment variable on the host; never commit it. |

## Author

Azizbek Turgunov — [LinkedIn](https://www.linkedin.com/in/azizbek-turgunov)
