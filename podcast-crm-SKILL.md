---
name: podcast-crm
description: >
  Adds a new episode record to the Unscripted Podcast CRM immediately after
  the podcast-process skill completes Phase 1 or Phase 2 transcript cleanup.
  This skill triggers ONLY at the conclusion of a podcast-process session —
  when a transcript has just been cleaned and the DOCX has been produced.
  Do NOT trigger after quote-cards, podcast-social, podcast-content, or any
  other downstream skill. Also triggers on explicit requests: "update the CRM",
  "log this episode", "add to the CRM", "add [guest name] to the CRM". Do not
  trigger for any other podcast pipeline phases or content tasks.
---

# Podcast CRM Skill

This skill adds a new episode record to the Unscripted Podcast CRM
immediately after the podcast-process skill completes. It runs ONLY at the
end of a Phase 1 or Phase 2 transcript session — not after quote cards,
social posts, recap articles, or other downstream skills.

---

## Step 0 — Check What Was Just Processed

This skill runs after podcast-process (Phase 1 or Phase 2). At this stage,
most downstream fields (clips, newsletter, substack, recap, blog sites) will
not yet exist — that's expected. Set them to their empty defaults; the user
will fill them in later as production continues.

Extract what IS available from the transcript session:

| Field | Where to find it |
|---|---|
| Guest name | Transcript metadata or Drive folder name just created |
| Show | User stated at session start, or infer from folder naming |
| Recording date | Transcript filename, header timestamps, or Drive folder |
| Published URL | Only if user shared an Apple/Spotify link this session |
| Phase 2 partner links | If Phase 2 just ran, use the links that were inserted |

All other fields (recap URL, blog sites, clips, newsletter, substack) default
to empty/false — do NOT ask about them. The user will update these later via
the CRM directly or when running downstream pipeline skills.

Do NOT ask for fields already visible in the conversation.

---

## Step 1 — Gather Missing Fields

Ask the user ONE brief question covering only what's genuinely unknown after
a transcript session. Typically just:

> "Quick CRM entry for [Guest Name] — recording date and published Apple/Spotify
> URL if you have it? (Everything else can be filled in later.)"

If both are already visible in the conversation, skip this step entirely.
Never ask about clips, newsletter, substack, recap, or blog sites at this stage.

---

## Step 2 — Identify Partner Links (Phase 2 Only)

Only relevant if Phase 2 link insertion just ran. If it did, extract the
partner domains that were inserted and cross-reference against the rate table:

| Partner | Rate |
|---|---|
| spacebarcollective.com | $100 |
| seoteric.com | $75 |
| atlantalegalcare.com | $75 |
| newtoncrouch.com | $75 |
| franchise.yourpie.com | $75 |
| 2414media.com | $80 |
| permacastwalls.com | $115 |
| utah-heatingcooling.com | $50 |
| digistore24.com | $100 |

If only Phase 1 ran, leave `partners` as an empty array `[]`.
State projected revenue if any partners were found.

---

## Step 3 — Render Updated CRM

Produce the full Unscripted Podcast CRM widget with the new episode
pre-populated. The CRM widget must:

1. Include ALL previously entered episodes (loaded from localStorage key
   `unscripted_crm_v3`)
2. Add the new episode at the top of the list
3. Open the new episode's detail modal automatically on load so the user
   can review and confirm before saving

### Show badge color mapping
- Unscripted SEO → purple (`show-seo`)
- Small Business → teal (`show-sb`)
- Home Improvement → amber (`show-hi`)
- SaaS → blue (`show-saas`)
- Non-Profit → pink (`show-np`)

### localStorage key
Always use `unscripted_crm_v3` — this is the live production key.
Do not use a different key or the data will not persist across sessions.

---

## Step 4 — Confirm With User

After rendering, tell the user:
- Which fields were auto-filled from context
- Which fields were left blank (they can click the row to edit)
- Total projected revenue for this episode
- Running total across all episodes in the CRM

---

## Episode Data Schema

```json
{
  "id": 1234567890,
  "guest": "Guest Full Name",
  "show": "Unscripted SEO",
  "date": "YYYY-MM-DD",
  "published": true,
  "pubUrl": "https://podcasts.apple.com/...",
  "recapStatus": "live",
  "recapUrl": "https://...",
  "sites": ["jeremyriveraseo.com", "seoarcade.com"],
  "clips": ["Instagram", "TikTok"],
  "newsletter": false,
  "substack": false,
  "partners": ["seoteric.com", "permacastwalls.com"]
}
```

Valid values:
- `show`: "Unscripted SEO" | "Small Business" | "Home Improvement" | "SaaS" | "Non-Profit"
- `recapStatus`: "none" | "draft" | "live"
- `sites`: any of ["jeremyriveraseo.com","seoarcade.com","unscriptedsmallbusiness.com","unscriptedseo.com"]
- `clips`: any of ["Instagram","Threads","Facebook","TikTok","YouTube","Lemon8"]
- `partners`: any of the partner domain strings from the rate table above

---

## CRM Widget Code Reference

When rendering the CRM, use the full widget implementation. Key
requirements:

- Load existing episodes from `localStorage.getItem('unscripted_crm_v3')`
- If no stored data exists, initialize with an empty array `[]` (do NOT
  pre-populate with demo data — the user has real data in their browser)
- Append the new episode to the front of the array
- Save back to `localStorage.setItem('unscripted_crm_v3', ...)`
- Auto-open the new episode's edit modal on first render so user can
  confirm fields before saving

### Full partner list for the modal
All nine partners must appear as checkboxes in the modal with their rates,
regardless of which are checked for this episode.

### All six clip platforms
Instagram, Threads, Facebook, TikTok, YouTube, Lemon8

### All four blog sites
jeremyriveraseo.com, seoarcade.com, unscriptedsmallbusiness.com, unscriptedseo.com

---

## When This Skill Is Not Needed

- After quote-cards, podcast-social, podcast-content, or any skill other than podcast-process
- When the user is only asking questions about an episode (not processing one)
- When the user explicitly says "don't update the CRM"
- When the same episode was already logged this session and nothing has changed
- When Phase 2 runs on an episode that was already logged after Phase 1 (update instead of add)
