# Pathfinder — AI Career Matching for Africa & Global Development

A single-file web application that reads your CV, extracts your skills with AI, and matches you against 100+ curated development, trade, governance, and NGO opportunities.

---

## How it works (architecture)

```
Browser (public/index.html)
  │
  │  POST /api/claude  (your profile data — NO API key in browser)
  │
  ▼
Netlify Serverless Function (netlify/functions/claude.js)
  │
  │  Reads ANTHROPIC_API_KEY from secure environment variable
  │  Forwards request to Anthropic
  │
  ▼
Anthropic API → returns match scores & CV extraction
  │
  ▼
Back to browser → renders ranked results
```

Your API key **never touches the browser**. It lives only in Netlify's encrypted environment variables.

---

## Deploy to Netlify (free — takes ~5 minutes)

### Step 1 — Get a free Netlify account
Go to [netlify.com](https://netlify.com) and sign up (free tier is fine).

### Step 2 — Get an Anthropic API key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up / log in
3. Click **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-...`) — you only see it once

### Step 3 — Deploy via Netlify Drop (simplest — no terminal needed)

1. Download this entire `pathfinder` folder to your computer
2. Go to [app.netlify.com](https://app.netlify.com)
3. In your dashboard, find the **"Deploy manually"** section or go to **Sites → Add new site → Deploy manually**
4. Drag and drop the entire `pathfinder` folder onto the deploy area
5. Netlify will deploy it and give you a URL like `https://your-site-name.netlify.app`

### Step 4 — Add your API key (critical)

1. In your Netlify dashboard, click your site
2. Go to **Site configuration** → **Environment variables**
3. Click **Add a variable**
4. Set:
   - **Key**: `ANTHROPIC_API_KEY`
   - **Value**: your key from Step 2 (`sk-ant-...`)
5. Click **Save**
6. Go to **Deploys** → **Trigger deploy** → **Deploy site** (to pick up the new env var)

That's it. Your site is live and secure.

---

## Deploy via Terminal (if you prefer)

```bash
# Install Node.js first if you don't have it: https://nodejs.org

# 1. Navigate to the pathfinder folder
cd pathfinder

# 2. Install Netlify CLI
npm install

# 3. Log in to Netlify
npx netlify login

# 4. Create a new site and deploy
npx netlify deploy --prod

# 5. Add your API key via CLI
npx netlify env:set ANTHROPIC_API_KEY "sk-ant-your-key-here"

# 6. Redeploy to pick up the env var
npx netlify deploy --prod
```

---

## Local development (test before deploying)

```bash
# Run locally with the serverless function working
cd pathfinder
npm install
npx netlify dev
# Open http://localhost:8888
```

The site will prompt you for your API key if the proxy isn't running.

---

## Alternative: Deploy to Vercel

Vercel works almost identically. The one difference is the function format:

1. Rename `netlify/functions/claude.js` → `api/claude.js`
2. Change the export from `exports.handler = async function(event, context)` to:
   ```js
   export default async function handler(req, res) {
     // req.body instead of JSON.parse(event.body)
     // res.json() instead of return { statusCode, body }
   }
   ```
3. Deploy via [vercel.com](https://vercel.com) → drag and drop, or `npx vercel`
4. Add `ANTHROPIC_API_KEY` in Vercel dashboard → Settings → Environment Variables

---

## Customising the job database

The 100 opportunities are in `public/index.html` as a JavaScript array called `JOBS`.

To add a new opportunity, copy an existing entry and change the fields:
```js
{
  "num": 101,
  "org": "Organisation Name",
  "role": "Role Title",
  "location": "Country - City",
  "cat": "Category / Sector",
  "comp": "Paid (stipend)",
  "safety": "Safe",
  "likelihood": "Moderate",
  "deadline": "Rolling - website.org",
  "deadline_sort": "rolling",   // or "YYYY-MM-DD" or "proj-YYYY-MM"
  "blurb": "Short description...",
  "pros": "Pro 1; Pro 2; Pro 3",
  "cons": "Con 1; Con 2",
  "pitch": "Advice on how to apply...",
  "link": "https://apply-here.org"
}
```

`deadline_sort` values:
- `"rolling"` — no fixed deadline, apply any time
- `"2026-06-15"` — exact date (YYYY-MM-DD)
- `"proj-2026-06"` — projected approximate month

---

## Extending to other regions / sectors

The profile matcher works for **any job database** — it's not Africa-specific.
To create a version for a different region or sector:
1. Replace the `JOBS` array with your own database
2. Update the filter buttons in the results controls to match your regions
3. Update the skill/interest tags in the profile builder to match your sector
4. That's it — the AI matching works on any job data

---

## Cost

- **Netlify hosting**: Free (generous free tier, 100GB bandwidth/month)
- **Anthropic API**: Approx. $0.003–0.015 per user match (Claude Sonnet 4)
  - CV extraction: ~1,000 tokens ≈ $0.003
  - Job scoring (top 30): ~2,000 tokens ≈ $0.006
  - **Total per user session: ~$0.01**
  - 1,000 users/month ≈ $10 in API costs

---

## File structure

```
pathfinder/
├── public/
│   └── index.html          ← The entire frontend (one file)
├── netlify/
│   └── functions/
│       └── claude.js       ← Serverless API proxy (keeps key secure)
├── netlify.toml            ← Netlify routing + security config
├── package.json            ← Dev dependencies
└── README.md               ← This file
```

---

## Questions / issues

- **"API key not configured"**: Make sure you added `ANTHROPIC_API_KEY` in Netlify env vars and redeployed
- **"Failed to reach Anthropic API"**: Check your API key is valid at console.anthropic.com
- **Jobs not loading**: Open browser DevTools → Console for error details
- **Slow matching**: Normal — the AI scoring call takes 3–8 seconds

