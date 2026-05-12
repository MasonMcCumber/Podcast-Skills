---
name: podcast-social
description: >
  Generates show notes and all social media posts for a podcast episode. Use this
  skill whenever the user asks for show notes, social posts, LinkedIn posts, Reddit
  posts, Twitter/X posts, or Phases 6 and 7 of the podcast pipeline. Also triggers
  on: "write the show notes", "create social posts for the episode", "write me a
  LinkedIn post for this episode", "Reddit post for the podcast", "tweet for this
  episode", "social media content for the guest".

  Phase 6 — Show notes DOCX with natural anchor links woven in
  Phase 7 — Social posts DOCX (LinkedIn guest post, LinkedIn host ×2, Reddit, Twitter/X)

  Source: derive all content from the Phase 1 cleaned transcript. Do not invent
  content beyond what the guest actually said.
---

# Podcast Social Skill — Phases 6 & 7

## Step 0 — Gather Inputs

1. **Source** — Phase 1 cleaned transcript DOCX or original .txt upload
2. **Which phases** — Phase 6 only, Phase 7 only, or both
3. **Guest info**: name, company, website, LinkedIn, other social handles

Read the full transcript before writing anything. All content must be transcript-faithful.
Read `/mnt/skills/public/docx/SKILL.md` before building any DOCX.
Font: Georgia body (22pt), Arial headings. US Letter (12240 × 15840 DXA), 1" margins.

---

## Phase 6 — Show Notes DOCX

Integrate key links as natural anchor text throughout — **not** as a "References"
or "Links" section at the bottom.

**Structure:**

1. **Episode title** (H1)

2. **Guest bio** — drawn from guest's self-intro in transcript. Do not invent.

3. **What we cover** — 3–5 bullet points from episode topics

4. **Episode highlights** — 3–4 short paragraphs pulling key moments, with
   anchor links woven in naturally (guest site, LinkedIn, relevant topic pages)

5. **Connect with [Guest Name]**
   - Website (linked)
   - LinkedIn (linked)
   - Other social (if provided)

6. **About the show** (boilerplate — use verbatim):
   > The Unscripted SEO Podcast is hosted by Jeremy Rivera and features candid,
   > unscripted conversations with SEO practitioners, agency owners, and marketing
   > leaders. New episodes drop weekly at unscriptedseo.com.

7. **Subscribe / Listen** — placeholder text for episode URL

**File:** `[guest-slug]-show-notes.docx`
Present with `present_files`.

---

## Phase 7 — Social Posts DOCX

All posts in one document. Label each section clearly by platform and account.
Each post stands alone — do not assume the reader has read the others.

---

### LinkedIn — Guest Post
*Written as if posted by the guest themselves.*

- 150–250 words, first person
- Thanks Jeremy and Unscripted SEO Podcast for having them
- Highlights 2–3 specific points they shared on the episode
- Ends with a listen CTA
- Professional but warm tone
- Link to episode (placeholder)

---

### LinkedIn — Host Post A *(Jeremy Rivera — thought-leadership angle)*

- 150–250 words
- Frames the guest's insight as a lesson or observation for the SEO/marketing community
- References 1–2 specific quotes or ideas from the episode
- Different hook from Post B
- CTA to listen

---

### LinkedIn — Host Post B *(Jeremy Rivera — conversational/personal angle)*

- 100–180 words
- More personal, reflective tone
- Different hook, different quote than Post A
- Can be behind-the-scenes, what surprised Jeremy, or a question it raised

---

### Reddit *(for the podcast subreddit)*

- **Title** (required, separate line, bold in doc)
- **Body**
- Informative tone, not promotional — write as a community member sharing value
- 2–3 genuinely useful takeaways from the episode
- Episode link at end
- Do not use marketing language or "check out"

---

### Twitter/X *(from @jeremyriveraseo)*

- Max 280 characters — hard limit
- Punchy — lead with a strong quote, hot take, or surprising stat from the episode
- Mention both @jeremyriveraseo and @unscriptedseo
- Include episode link placeholder

---

**File:** `[guest-slug]-social-posts.docx`
Present with `present_files`.

---

## Output Summary

| Phase | File | Notes |
|-------|------|-------|
| 6 | [guest-slug]-show-notes.docx | — |
| 7 | [guest-slug]-social-posts.docx | 5 posts |
