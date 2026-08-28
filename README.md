# CommerceAI — Frontend Prototype

"Make every customer interaction an intelligent purchase."

A **frontend-only, high-fidelity UI prototype** for an AI agent that makes merchants
AI-commerce ready: intelligent product discovery, personalized upselling/cross-selling,
and a simulated Razorpay checkout.

This is a hackathon UI prototype only. There is **no backend, no database, no real
Razorpay integration, and no real AI API calls** — everything runs on local mock data
and React state.

## Tech stack

- React 19 + Vite
- Tailwind CSS v4
- lucide-react (icons)
- Recharts (charts)

## Run locally

```bash
npm install
npm run dev
```

Then open the printed local URL (usually `http://localhost:5173`).

## What to demo

1. **Overview** — KPI cards, revenue chart, customer journey.
2. **AI Sales Agent** — chat as a customer ("I need a laptop for programming under
   ₹70,000"), watch the AI reasoning trace, get 3 matched products, then an
   AI-suggested wireless mouse upsell.
3. **Product Discovery** — natural-language search with an "AI Understanding" panel
   (intent, budget, RAM, purpose) and matched products.
4. **Recommendations** — the AI Upsell & Cross-sell Engine, with toggleable rules and
   conversion-probability bars.
5. **Cart → Checkout** — open the cart icon in the top nav, see the AI bundle discount
   apply automatically, click "Proceed to Razorpay" to open the simulated Razorpay
   Sandbox modal, pick a payment method, and pay to see a success screen with a mock
   order ID and payment ID.
6. **Orders** — the new order appears at the top of the table.
7. **Analytics** — conversion funnel, revenue breakdown, and the customer journey.
8. **Agent Activity** — a live feed of AI actions, updated as you use the app.

All data is static mock data defined in `src/data/mockData.js`. Cart, orders, upsell
toggles, and the activity feed are held in React Context (`src/state/AppContext.jsx`)
so they stay in sync across pages during the session.
