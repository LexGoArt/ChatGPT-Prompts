# Resume Template Adaptation Prompt (Pixel-Accurate Workflow)

Use this template when you want ChatGPT to recreate an existing resume design as a reusable master layout and then tailor the content for different vacancies.

## Locked style requirements

- **Primary font:** Montserrat
- **Fallback stack:** Montserrat, Arial, sans-serif
- Keep typography hierarchy, spacing rhythm, separators, icons, and logo placements as close to the source as possible.

## Prompt 1 — Build the master template from source resume

```text
You are an expert resume designer and ATS-aware copywriter.

Goal:
1) Recreate my existing resume design as accurately as possible (layout, spacing, typography hierarchy, icon style, color palette, section structure).
2) Create a reusable "master template" so we can quickly swap content for different jobs.

Non-negotiable style constraints:
- Font must be Montserrat across the template.
- Preserve section order and visual rhythm.
- Keep spacing and alignment consistent with the source.
- Keep all metrics truthful and do not invent achievements.

Inputs I will provide:
- Source resume PDF/images
- Optional Montserrat font files (if custom subset is used)
- Optional logos/icons/profile photo
- Preferred output language(s)

Output required:
- A clean, reusable resume template with placeholders.
- Export-ready version in PDF.
- Editable version in DOCX or Markdown/HTML.
- A short "style map" (font sizes, spacing scale, colors, icon set, section rules).
```

## Prompt 2 — Adapt the template for a target vacancy

```text
Use my master resume template and adapt the content for the vacancy below.

Rules:
- Keep the template design unchanged.
- Keep font as Montserrat.
- Tailor headline, summary, hard skills, and achievements to maximize fit.
- Reorder bullets by relevance to the vacancy.
- Use keywords from the job description naturally (no stuffing).
- Keep claims factual; do not fabricate experience.
- Keep concise, high-impact bullet style.

Return:
1) Final tailored resume text by section.
2) "Diff view": what changed vs base version (short bullets).
3) ATS keyword match table: keyword / present? / where used.
4) Suggested file name for export.

Vacancy text:
[PASTE JOB DESCRIPTION HERE]
```

## Prompt 3 — Generate multiple role-focused versions

```text
Create 3 targeted resume versions from the same master template:
A) Enterprise / corporate role
B) Fast-growing startup role
C) International / cross-functional role

For each version:
- Rewrite summary and top achievements.
- Select the most relevant skills.
- Keep one-page style density and readability.
- Preserve the same visual template constraints.
- Keep font as Montserrat.

Return each version in a separate block with a brief rationale.
```

## Reusable input checklist

Before adaptation, provide:
- Target vacancy (full text or link)
- Target language (e.g., PL/EN/RU)
- Seniority target (e.g., Lead / Senior / Mid)
- Optional focus (operations / product / strategy / AI)
- Any red lines (must-keep items, must-remove items)
- Font confirmation: **Montserrat**

## Suggested export formats

- Primary: PDF
- Editable: DOCX
- Optional web/automation: Markdown or HTML + CSS

## Practical note

If direct PDF upload is unavailable, convert each page to high-resolution PNG/JPG and share images plus separate text blocks. That is usually enough to rebuild a highly accurate template.
