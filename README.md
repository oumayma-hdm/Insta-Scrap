# IG → Sheets → AI DM (Lite) — n8n Workflow

A minimal, **ready‑to‑run** n8n workflow that takes a list of Instagram usernames + post captions, generates a **DM draft** (with or without OpenAI), and appends results to **Google Sheets**. Built for quick demos and as a foundation for a premium version that pulls data from Apify/PhantomBuster.

## Download (Lite)

- GitHub Release: [v0.1.0 — Lite workflow JSON]([ADD_GITHUB_RELEASE_URL])
- Gumroad (free, collects updates): [IG → Sheets → AI DM — Lite]([ADD_GUMROAD_URL])

> Tip: The Gumroad link helps you collect emails for updates. Keep both links in the README.

## What you get

- Clean node-by-node setup (no APIs required for the Lite path)
- Optional OpenAI step to improve the DM draft
- Clear docs, env vars, and error handling suggestions

## Lite vs Premium

| Area                | Lite (free)                           | Premium (paid)                                                                                                  |
| ------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Input**           | Sample data (Function) or CSV         | Live source (Apify/PhantomBuster/Google Sheets read)                                                            |
| **Message**         | Simple template or single OpenAI call | Polished prompt, multi-language, tone switches                                                                  |
| **Data hygiene**    | None                                  | De-dupe, validation, safe guards                                                                                |
| **Error handling**  | Minimal                               | Full retries, IF-on-fail → alert email                                                                          |
| **Logging**         | None                                  | Supabase/Sheet logging + run IDs                                                                                |
| **Config**          | Hard-coded or env var for sheet only  | `.env` for all keys, variables documented                                                                       |
| **Docs**            | Quick README                          | Full setup guide + Loom + troubleshooting                                                                       |
| **License/support** | MIT, “no support guaranteed”          | Priority email support (30 days) + version updates                                                              |
| **Deliverables**    | `workflow.json` + README              | JSON + complete pack (env.example, screenshots, sample data, quick-start YAML), plus bonus helper nodes/scripts |

### Upgrade path

- Need live IG data, dedupe, and error emails? → **Premium version** ($49–$99): [ADD_PREMIUM_LINK]
- Want help installing? → **Book a 60‑min setup** (€149): [ADD_INSTALL_LINK]
- For updates, join the email list (Gumroad “Follow”).

## Sheet schema (create a Google Sheet)

Create a new sheet with columns in row 1:

```
timestamp | username | caption | likes | message_draft | status
```

Copy the **Sheet ID** from the URL:
`https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit`

Store it as `GOOGLE_SHEETS_ID`.

## Two paths

### A) Zero‑API Lite (fastest)

1. **Manual Trigger** — add a **Function** node after it with this code to define sample items:

```js
// Function node → Code
return [
  {
    json: {
      username: "studio_eva",
      caption: "Sunset vlog gear checklist",
      likes: 142,
    },
  },
  {
    json: {
      username: "chef_rami",
      caption: "Best street food in Rabat",
      likes: 621,
    },
  },
  {
    json: {
      username: "mouna.design",
      caption: "Rebranding a café — moodboards",
      likes: 88,
    },
  },
];
```

2. **Set (Message Template)** — add a new field `message_draft` and toggle **Expression** ON. Paste:

```js
`Hey ${$json.username}, loved your post about "${($json.caption || "").slice(
  0,
  60
)}".
I help creators automate outreach with n8n (FR/EN). Want a quick free audit?`;
```

3. **Google Sheets (Append)** — Auth with your Google account, set **Spreadsheet ID** to `={{$env.GOOGLE_SHEETS_ID}}` and choose the sheet/tab. Map fields:

- `timestamp` → `={{$now}}`
- `username` → `={{$json.username}}`
- `caption` → `={{$json.caption}}`
- `likes` → `={{$json.likes}}`
- `message_draft` → `={{$json.message_draft}}`
- `status` → `drafted`

Run → you should see rows appear.

### B) With OpenAI (nicer copy)

Insert **OpenAI (Chat)** between **Function** and **Google Sheets**:

- **Model**: `gpt-4o-mini` or any chat model available
- **System**:

```
You are a concise copywriter. Draft a friendly, non-spammy Instagram DM in 2 sentences.
Tone: warm, natural, no emojis. Language: follow input field "lang".
```

- **User** (Expression ON):

```js
`username: ${$json.username}
caption: ${$json.caption}
likes: ${$json.likes}
lang: ${$json.lang || "EN"}

Write the DM.`;
```

- **Output**: set **Property** = `message_draft` so it replaces the template field.

> **Environment**: set `OPENAI_API_KEY` in n8n (Credentials) or as an environment variable if self-hosting.

## Error handling (recommended)

Add an **IF** node after Google Sheets:

- If **last node failed** → route to **Email** (SendGrid/Gmail) with subject “Lite flow failed” and include the error.

## Environment variables

Create `.env` for self-hosting or set variables in n8n:

```
GOOGLE_SHEETS_ID=your_sheet_id_here
OPENAI_API_KEY=sk-xxxxx   # optional
```

## What’s next (Premium ideas)

- Replace the Function node with **Apify/PhantomBuster** to fetch real IG data
- Add **dedupe** by username and a **DM sender** via Meta API or mobile workflow
- Add **logging** to Supabase and a simple admin dashboard

## Publish & Release (maintainers)

1. Export your Lite flow from n8n → save as `workflow.json`.
2. Create a GitHub Release `v0.1.0` and upload `workflow.json` as an asset.
3. Create a free Gumroad product with the same file (price = 0). Add the link above.
4. Post on n8n Marketplace/Forum linking to GitHub + Gumroad.

## License

MIT — use it, change it, just keep attribution.

> Support policy (Lite): best effort, no guarantees. Never ship any API keys; bring your own keys.
