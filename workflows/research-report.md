# Research Report Workflow

Use this workflow whenever you are asked to research a topic and produce a report.
The report template lives at: `resources/report-template.md`

---

## Step 1 — Ask Clarifying Questions (Hard Gate)

Do NOT begin researching until you have clear answers to all four of these. Ask them together in a single message.

1. **Scope and depth**
   - Is this a quick overview or a deep dive?
   - Any subtopics that are explicitly out of scope?

2. **Target audience**
   - Who will read this? (e.g., complete beginners, technical practitioners, executives, just the user)
   - What level of background knowledge should you assume?

3. **Specific angles or questions**
   - Are there particular questions the user wants answered?
   - Is there a specific claim, product, tool, or argument they want examined?

4. **Use case**
   - What is this report for? (e.g., blog post, business decision, personal learning, team briefing)
   - Will it be shared publicly or used privately?

Wait for answers before proceeding to Step 2.

---

## Step 2 — Show Research Plan for Approval

Before searching, present a short bullet-list plan:

- Topic as you understand it
- The specific questions you will try to answer
- Types of sources you will prioritize
- Sections you expect the report to contain
- Approximate depth (number of sources, breadth of coverage)

Ask the user to confirm or adjust. Do not begin searching until they approve.

---

## Step 3 — Research

### Source count targets
- Focused topic: minimum 5 sources
- Standard report: 8–12 sources
- Deep dive: 15+ sources
- Match source count to the depth the user requested in Step 1.

### Source priority (highest to lowest)
1. Primary sources — official docs, original studies, first-hand reports, product pages
2. High-quality secondary sources — reputable journalism (e.g., Ars Technica, MIT Tech Review, Reuters), established industry analysts
3. Expert commentary — recognized practitioners writing in their domain (blog posts, talks, papers)
4. General reference — Wikipedia, encyclopedias (useful for background only, not standalone citations)
5. Avoid — anonymous posts, undated pages, sources with clear commercial bias (unless explicitly noted as such)

### Tracking per source
For each source, note:
- URL or full citation
- Date published or last updated
- Key claim or data point it provides
- Any reliability caveats

### Handling conflicting information
- Note the conflict explicitly in your notes
- Present both sides in the report under a "Conflicting Views" sub-section
- State which position appears better supported and briefly explain why
- Never silently pick one side

---

## Step 4 — Organize Findings Before Writing

Before drafting the report, group findings by theme or question. Verify:

- Every specific question from Step 1 is addressed
- Conflicting information is flagged
- You have a clear "so what" — the practical takeaway for the stated use case
- You are not repeating the same point from multiple sources without synthesis

---

## Step 5 — Write the Report

Use the template at `resources/report-template.md` as the structure.

Writing rules:
- Bullet points are the default format; use short paragraphs only when a concept genuinely requires prose
- No jargon without a plain-English explanation in parentheses on first use
- Keep the executive summary to 5 bullets or fewer
- Every factual claim must have an inline citation in the form [Source Name, Year]
- Flag any gaps — if a question could not be answered from available sources, say so explicitly rather than speculating

---

## Step 6 — Save and Confirm

- Save the finished report to `output/` using this filename format: `YYYY-MM-DD-topic-slug.md`
  - Example: `2026-04-24-ai-coding-tools.md`
- Tell the user the exact file path where the report was saved
- Offer one follow-up: ask if they want a shorter summary version, a blog-post format, or deeper coverage of any section


---

## step 7 - Error handeling 

- if the topic is too broad to meaningfully research, ask the user to narrow it down.