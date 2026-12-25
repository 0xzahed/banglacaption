# BanglaCaption

Writes Bangla sales captions for Facebook sellers. Enter a product and get ready-to-post captions with the discount, hashtags and a call to action.

## Features

- Three tones: casual, formal and urgent
- Five categories: fashion, food, beauty, electronics and other
- Discount worked out from the old and new price
- One-click copy, history and delete

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/banglacaption.git
cd banglacaption
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/banglacaption
```

Without `MONGODB_URI` the app saves to a local file in `.data/`, which is git-ignored.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/captions` | GET, POST, DELETE | Caption history, generate (1 to 5 captions) and delete |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.
- Captions come from built-in templates, not from an AI model. `lib/captions.ts` has a placeholder where an AI provider can be added.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
