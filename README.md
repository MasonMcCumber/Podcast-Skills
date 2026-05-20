# Podcast Skills

Claude AI skill definitions for the Unscripted Podcast post-production pipeline. Each file teaches Claude a specialized task — drop a skill file into your Claude project and trigger it by name or phrase.

## What are skills?

A skill is a Markdown file with a YAML front-matter block (`name`, `description`) and detailed instructions Claude follows when that skill is triggered. The `description` field lists the exact phrases that activate it. Skills live in `/mnt/skills/` on the Claude container and are loaded automatically at session start.

## The pipeline

One episode moves through up to 10 phases across 6 skills:

```
Raw .txt transcript (Riverside.fm)
        │
        ▼
[podcast-process]  Phase 1 → Cleaned interview DOCX
                   Phase 2 → Hyperlinked DOCX
        │
        ├──▶ [podcast-crm]     Log episode to CRM
        │
        ├──▶ [quote-cards]     Phase 3  → 9 branded quote card JPGs
        │
        ├──▶ [podcast-content] Phase 4  → 3 recap article DOCXs
        │                      Phase 8  → Newsletter DOCX
        │                      Phase 9  → Substack post DOCX
        │                      Phase 10 → YouTube description DOCX
        │
        ├──▶ [podcast-social]  Phase 6  → Show notes DOCX
        │                      Phase 7  → Social posts DOCX (LinkedIn ×3, Reddit, Twitter/X)
        │
        └──▶ [drive-upload]    Upload any output files to Google Drive
```

All content skills derive from the Phase 1 cleaned transcript. Nothing is invented — content is transcript-faithful.

---

## Skills

### `podcast-process-SKILL.md` — Phases 1 & 2

Converts a raw Riverside.fm `.txt` transcript into a formatted, publication-ready interview document.

**Trigger phrases:** "clean this transcript", "process this episode", "Phase 1", "Phase 2", "run the podcast pipeline", "format this interview"

**Phase 1 — Cleaned interview DOCX**

- Removes filler words, duplicate caption lines, and technical artifacts
- Preserves all substantive content; never paraphrases or reorders
- Word count gate: flags if cleaned output drops below 70% of original
- Produces a formatted DOCX with title block, best quotes, topical sections (one H2 per topic shift), and key takeaways
- Output: `[guest-slug]-unscripted-seo-transcript.docx`

**Phase 2 — Hyperlinked DOCX**

- Takes Phase 1 output and inserts hyperlinks only — zero new content
- Adds 2 SEO Arcade articles, 6 guest domain pages, and standard links (guest name, company, podcast, host, LinkedIn)
- Max 2 links per section; skips any URL returning a 404
- Output: `[guest-slug]-unscripted-seo-transcript-linked.docx`

---

### `quote-cards-SKILL.md` — Phase 3

Generates branded quote card images from the 3 strongest guest quotes.

**Trigger phrases:** "make quote cards", "generate quote images", "create social graphics from the transcript", "podcast quote images", "Instagram quote cards", "TikTok quote cards"

**Output:** 9 JPG files per episode (3 quotes × 3 formats)

| Format | Size | Use |
|--------|------|-----|
| 16:9 | 1200×628px | Blog, show notes, podcast platforms |
| 1:1 | 1080×1080px | Instagram feed |
| 9:16 | 1080×1920px | TikTok, Instagram Reels, Stories |

Images are generated with Python + Pillow. Dark gradient background (`#0E060C` → `#160C08`), pink quote mark (`#FF2D78`), white body text (`#F5F0F8`), gold attribution (`#FFB830`), 50%-opacity logo watermark bottom-right.

File naming: `[quote-slug]_[format].jpg` — e.g. `compound-effect-marketing_1x1.jpg`

---

### `podcast-content-SKILL.md` — Phases 4, 8, 9, 10

Generates all long-form written content deliverables from the cleaned transcript.

**Trigger phrases:** "write the newsletter", "generate the YouTube description", "write recap articles", "Substack post for the episode", "all content phases", "podcast content package", "repurpose this episode"

| Phase | Output | Notes |
|-------|--------|-------|
| 4 | 3 recap article DOCXs | One each for SEO Arcade, jeremyriveraseo.com, and the podcast blog — same content, unique first-person intro per site |
| 8 | Newsletter DOCX | 350–550 words for the SEO Arcade email list |
| 9 | Substack post DOCX | ~50% the length of Phase 1; compressed but still transcript-faithful |
| 10 | YouTube DOCX | 3 A/B/C title variants (55–70 chars), full description with chapters, guest links, hashtags |

---

### `podcast-social-SKILL.md` — Phases 6 & 7

Generates show notes and all social media posts.

**Trigger phrases:** "write the show notes", "create social posts for the episode", "write me a LinkedIn post for this episode", "Reddit post for the podcast", "tweet for this episode"

| Phase | Output | Contents |
|-------|--------|----------|
| 6 | Show notes DOCX | Episode title, guest bio, what's covered, highlights with woven anchor links, guest connect section, podcast boilerplate |
| 7 | Social posts DOCX | LinkedIn guest post, LinkedIn host post A (thought-leadership), LinkedIn host post B (personal), Reddit, Twitter/X (≤280 chars) |

---

### `podcast-crm-SKILL.md`

Logs a new episode record to the Unscripted Podcast CRM immediately after `podcast-process` completes Phase 1 or Phase 2.

**Trigger:** Runs automatically at the end of a `podcast-process` session, or on explicit request: "update the CRM", "log this episode", "add to the CRM", "add [guest name] to the CRM"

**Does not trigger** after quote-cards, podcast-social, podcast-content, or other downstream skills.

The CRM widget renders as interactive HTML using `localStorage` key `unscripted_crm_v3`. It tracks guest, show, recording date, published URL, recap status, blog sites, clip platforms, newsletter/Substack flags, and partner link revenue.

**Shows:** Unscripted SEO, Small Business, Home Improvement, SaaS, Non-Profit

**Partner rates:**

| Partner | Rate |
|---------|------|
| permacastwalls.com | $115 |
| spacebarcollective.com | $100 |
| digistore24.com | $100 |
| 2414media.com | $80 |
| seoteric.com | $75 |
| atlantalegalcare.com | $75 |
| newtoncrouch.com | $75 |
| franchise.yourpie.com | $75 |
| utah-heatingcooling.com | $50 |

---

### `drive-upload-SKILL.md`

Uploads generated files from the container filesystem to Google Drive quickly and without timeout.

**Trigger phrases:** "upload to Drive", "save to Drive", "put this in Drive", "upload the DOCX to the folder", "add to the podcast folder"

Handles `.docx`, `.xlsx`, `.pptx`, `.pdf`, `.jpg`, `.png`, `.txt`, `.mp3`, `.mp4`. Always sets `disableConversionToGoogleType = true` so binary files are not silently converted to Google Docs format.

Root folder ID: `1Xdu-rNkDW3Zke7aTn-R0QMimkDH7JRVj` (Unscripted Podcasts). Guest subfolders are found by name search, not hardcoded.

---

## Document formatting standard

All DOCX output follows the same spec (defined in `/mnt/skills/public/docx/SKILL.md`):

- **Body font:** Georgia 22pt
- **Headings:** Arial
- **Page size:** US Letter (12240 × 15840 DXA)
- **Margins:** 1" all sides
- **Accent color:** `#8B2000` (dark red)
- **Quote background:** `#F5F0E8` (beige)

---

## File naming conventions

All output files use kebab-case guest slugs:

```
tom-malesic-unscripted-seo-transcript.docx
tom-malesic-unscripted-seo-transcript-linked.docx
tom-malesic-show-notes.docx
tom-malesic-social-posts.docx
tom-malesic-recap-seoarcade.docx
tom-malesic-recap-jeremyrivera.docx
tom-malesic-recap-podcast.docx
tom-malesic-newsletter.docx
tom-malesic-substack.docx
tom-malesic-youtube.docx
compound-effect-marketing_1x1.jpg   ← quote cards use quote slug, not guest slug
```
