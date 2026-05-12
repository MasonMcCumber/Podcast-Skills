---
name: podcast-content
description: >
  Generates long-form written content deliverables for a podcast episode: recap
  articles, newsletter, Substack post, and YouTube description. Use this skill
  whenever the user asks for any of: recap articles, newsletter, Substack post,
  YouTube description, or Phases 4/8/9/10 of the podcast pipeline. Also triggers
  on: "write the newsletter", "generate the YouTube description", "write recap
  articles", "Substack post for the episode", "all content phases",
  "podcast content package", "repurpose this episode".

  Phase 4  — Three recap articles (SEO Arcade, Jeremy Rivera site, podcast blog)
  Phase 8  — SEO Arcade newsletter DOCX
  Phase 9  — Substack post DOCX (~50% length of Phase 1)
  Phase 10 — YouTube description + 3 A/B title variants DOCX

  Source: always derive content from the Phase 1 cleaned transcript. Do not
  invent, paraphrase beyond what's there, or rewrite as a blog article.
---

# Podcast Content Skill — Phases 4, 8, 9, 10

## Step 0 — Gather Inputs

Before starting, confirm:
1. **Source transcript** — Phase 1 cleaned transcript DOCX or original .txt
2. **Which phases** — user may request all or a subset
3. **Guest info**: name, company, website, LinkedIn

Read the full transcript before writing any phase. Content must be transcript-faithful.
Read `/mnt/skills/public/docx/SKILL.md` before building any DOCX.
Font: Georgia body (22pt), Arial headings. US Letter (12240 × 15840 DXA), 1" margins.

---

## Phase 4 — Three Recap Articles (3 separate DOCXs)

Each version has a **unique intro paragraph** written as Jeremy Rivera in first
person. The rest of the content is drawn from the transcript — not rewritten as
a blog article. Use different (but thematically similar) H2 headers across all three.

**Version A — SEO Arcade** (`seoarcade.com`)
- Intro frames the guest through an SEO/keyword-research/agency lens
- Include 2 natural anchor links to seoarcade.com articles where relevant
- File: `[guest-slug]-recap-seoarcade.docx`

**Version B — Jeremy Rivera personal site** (`jeremyriveraseo.com`)
- Intro frames the guest through Jeremy's personal consulting experience
- File: `[guest-slug]-recap-jeremyrivera.docx`

**Version C — Podcast blog** (`unscriptedseo.com/blog`)
- Intro frames the guest as a podcast guest with listen/subscribe CTA
- File: `[guest-slug]-recap-podcast.docx`

Present all three with `present_files`.

---

## Phase 8 — SEO Arcade Newsletter DOCX

Audience: SEO practitioners, agency owners, consultants.
Tone: conversational, practitioner-to-practitioner, not promotional.
Length: 350–550 words.

**Structure:**
1. **Subject line** — bold, top of doc (not a heading)
2. **Preview text** — italic, one line
3. **Intro** — Jeremy's personal hook/angle, 2–4 sentences, first person
4. **Transition** — "This week I sat down with [Guest]..."
5. **3–4 highlight sections** — short bold label + 2–3 sentence summary each
6. **Key quote** — block-styled, set apart visually (left border, shaded)
7. **Listen CTA** — episode link placeholder
8. **Closing** — 2–3 sentences from Jeremy

File: `[guest-slug]-newsletter.docx`
Present with `present_files`.

---

## Phase 9 — Substack Post DOCX

~50% the length of the Phase 1 cleaned transcript. Content is still
transcript-faithful — drawn from what was actually said, not rewritten.
H2 headers must be thematically similar to Phase 1 but freshly worded (not identical).

**Structure:**
- 2–3 sentence intro paragraph framing the episode for Substack readers
- Same section pattern as Phase 1 but compressed — fewer sections, tighter selections
- End with a brief listen/subscribe CTA

File: `[guest-slug]-substack.docx`
Present with `present_files`.

---

## Phase 10 — YouTube DOCX

**3 title variants** (clearly labeled A / B / C):
- Each title distinct in hook, angle, or format
- Target 55–70 characters
- Guest name in at least 2 of the 3

**YouTube description body:**
- First 2 lines hook without being cut off (~125 chars before "Show more")
- Guest bio (1–2 sentences)
- 4–6 chapter markers: `0:00 – Intro` style
- 3–5 key topics covered (brief bullets)
- Guest links: website + LinkedIn
- Podcast links: subscribe URL + website
- 3–5 relevant hashtags

File: `[guest-slug]-youtube.docx`
Present with `present_files`.

---

## Output Summary

| Phase | File | Notes |
|-------|------|-------|
| 4a | recap-seoarcade.docx | — |
| 4b | recap-jeremyrivera.docx | — |
| 4c | recap-podcast.docx | — |
| 8 | newsletter.docx | — |
| 9 | substack.docx | — |
| 10 | youtube.docx | — |
