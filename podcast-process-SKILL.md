---
name: podcast-process
description: >
  Cleans a raw Riverside.fm podcast transcript and produces a formatted interview
  DOCX (Phase 1), then optionally adds hyperlinks throughout (Phase 2). Use this
  skill whenever the user uploads a transcript .txt file and asks for podcast
  post-production, transcript cleanup, episode processing, or a cleaned interview
  document. Also triggers on: "clean this transcript", "process this episode",
  "Phase 1", "Phase 2", "run the podcast pipeline", "format this interview".

  Phase 1 — Cleaned interview DOCX: the master document all other podcast skills derive from.
  Phase 2 — Same DOCX with hyperlinks inserted (requires guest URLs from user).
---

# Podcast Process Skill — Phase 1 & 2

## Step 0 — Gather Inputs

Confirm before starting:
1. **Transcript file** — uploaded `.txt` in Riverside.fm format:
   `Speaker Name (MM:SS.mmm)\ntext`
2. **Which phases** — Phase 1 only, or Phase 1 + Phase 2
3. **Guest info** (Phase 2 only): guest website, LinkedIn, other social

If Phase 2 is requested and URLs are missing, complete Phase 1 first, then ask.

---

## Step 1 — Read Transcript & Extract Metadata

Read the **entire** transcript before writing anything. Note:
- Total word count (for Phase 1 validation gate)
- Guest full name and company (second speaker; host is always Jeremy Rivera)
- All major topic shifts (these become H2 section headers)
- Any mid-recording technical artifacts to remove

---

## Phase 1 — Cleaned Interview DOCX

Read `/mnt/skills/public/docx/SKILL.md` before building the file.

### Cleaning rules

**Remove only:**
- Standalone filler responses with no meaning: *yeah, you, right, mm-hmm,
  alright, okay* — only when the entire turn is that single word
- Duplicate auto-caption echo lines (both mic feeds captured same sentence verbatim)
- Mid-recording technical exchanges (audio setup, echo) with zero content
- Single-word crosstalk interruptions and cut-off trailing fragments

**Never remove:**
- Any complete thought, story, analogy, or example
- Short genuine replies — even one sentence counts, keep it
- Named references to people, companies, tools, or prior guests
- Anything where you find yourself reframing content to justify removal

**Never change:**
- Do not paraphrase, summarize, or rewrite any portion
- Do not restructure order
- Correct grammar only where a sentence is genuinely unclear

**⚠ Word count gate:**
After cleaning, count words. If below 70% of original — STOP, flag what may
have been dropped, and ask user before finalizing.

### DOCX structure

Font: Georgia body (22pt), Arial headings. US Letter (12240 × 15840 DXA), 1" margins.

**1. Title block** (centered)
- Guest name as H1
- Subtitle: "on [2–5 word topic summary]" italic
- Byline: `Guest Name, Company · Host: Jeremy Rivera · Unscripted SEO Podcast`
- Horizontal rule (paragraph bottom border)

**2. Best Quotes block** (after intro section, before first topical section)
- Label: "BEST QUOTES" — small caps, accent color (#8B2000)
- 1–3 pull quotes from the guest, italic, left-bordered, shaded background (#F5F0E8)
- Gold attribution (#FFB830) beneath each quote

**3. Introduction** (H2)
- Jeremy's opening + guest self-introduction, cleaned verbatim

**4. Topical sections** (H2 each)
- One section per major topic shift — heading should name the topic discussed
- Speaker label above each block: small caps, accent color, spacing before
- Speech text: indented 360 DXA, body font
- Bold key claims; italicize emphasis words
- Generous spacing between exchanges (spacing after: 120)

**5. Key Takeaways** (H2, at end)
- 4–6 bullet points, 1–4 sentences each, arrow (→) bullets
- Drawn from the conversation — no invented content

**6. Word count note** (small italic paragraph, shaded)
- `Original: X words. Cleaned: Y words. Ratio: Z% — [✓ above 70% / ⚠ below 70%]`

### File naming
`[guest-slug]-unscripted-seo-transcript.docx`
Example: `tom-malesic-unscripted-seo-transcript.docx`

Present to user with `present_files`.

---

## Phase 2 — Hyperlinked DOCX

**Link-insertion only. Zero new content.**

Take Phase 1 DOCX as source. Wrap existing anchor text in hyperlinks only —
no new sentences, paragraphs, or sections.

### Research (web search before inserting)
Find and verify these links exist before using them:
- 2 SEO Arcade articles (`seoarcade.com`) matching transcript topics
- 6 internal pages on the guest's domain spread across the doc
- 4 blog articles on the guest's domain blog

### Standard links always included
| Anchor text | URL |
|-------------|-----|
| Guest name | Guest profile page |
| Company name | Guest homepage |
| "Unscripted SEO Podcast" | https://unscriptedseo.com/ |
| "Jeremy Rivera" | https://jeremyriveraseo.com/about/ |
| Guest LinkedIn | Guest LinkedIn URL |

### Distribution rule
No more than 2 links clustered in any single section.
Skip any URL that returns a 404 — note it in the output summary.

### File naming
`[guest-slug]-unscripted-seo-transcript-linked.docx`

Present to user with `present_files`.

---

## Output Summary

Print after completing:

| Phase | File | Notes |
|-------|------|-------|
| 1 | filename.docx | X words, Y% of original |
| 2 | filename-linked.docx | N links inserted |
