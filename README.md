# Rx Analyzer — Deploy to Vercel

## Step-by-step (5 minutes)

### 1. Get your Anthropic API key
Go to https://console.anthropic.com → API Keys → Create Key
Copy it somewhere safe.

### 2. Put this folder on GitHub
- Go to https://github.com/new → create a new repo (e.g. `rx-analyzer`)
- Upload all files from this zip into it (drag and drop works)
- Click "Commit changes"

### 3. Deploy on Vercel
- Go to https://vercel.com → Sign up free (use GitHub login)
- Click "Add New Project"
- Import your `rx-analyzer` repo
- Click "Deploy" — it will fail first time (no API key yet), that's fine

### 4. Add your API key
- In Vercel dashboard → your project → Settings → Environment Variables
- Add: Name = `ANTHROPIC_API_KEY`, Value = your key from step 1
- Click Save
- Go to Deployments → click the 3 dots → Redeploy

### 5. Done!
You get a live URL like: `https://rx-analyzer-yourname.vercel.app`

---

## Project structure
```
rx-analyzer/
├── api/
│   └── analyze.js      ← Serverless function (calls Anthropic)
├── public/
│   └── index.html      ← Frontend UI
├── vercel.json         ← Vercel routing config
├── package.json        ← Dependencies
└── README.md
```

## Environment Variables needed
| Variable | Value |
|----------|-------|
| `ANTHROPIC_API_KEY` | Your key from console.anthropic.com |
