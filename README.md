# InsurePlan Explorer — Health Insurance Plan Finder

A web app that helps users find a suitable health insurance plan in seconds: compare plans side by side and get instant AI-powered advice based on state, budget, and medical needs.

**Live app:** https://health-insurance-plan.vercel.app

## Features

- 🔍 **Compare and explore health plans** easily
- 🤖 **AI-powered recommendations** (Google Gemini) based on the user's state, budget, and medical needs
- 🔐 **Secure login** with Supabase / Firebase
- 📊 Plan data visualised with charts
- ☁️ Fast deployment on Vercel

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| AI | Google Gemini API (`@google/genai`) |
| Auth / Backend | Supabase, Firebase |
| UI / Charts | Lucide icons, Recharts |
| Routing | React Router |
| Deployment | Vercel |

## Run locally

```bash
git clone https://github.com/ameyshinde04/Health_Insurance_Plan.git
cd Health_Insurance_Plan
npm install
```

Create a `.env.local` file with **your own** keys (never commit real keys to GitHub):

```env
GEMINI_API_KEY=your_gemini_api_key
VITE_SUPABASE_URL=your_supabase_url
VITE_FIREBASE_API_KEY=your_firebase_api_key
```

Then start the dev server:

```bash
npm run dev
```

Production build: `npm run build`, then `npm run preview`.

## Author

**Amey Shinde** — AI / Data Analyst fresher, Pune
GitHub: [@ameyshinde04](https://github.com/ameyshinde04)
