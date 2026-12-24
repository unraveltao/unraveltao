# Profile Maintenance Guide

This repository owns the public GitHub profile at https://github.com/unraveltao. The profile README is a concise personal introduction and curated entry point to the owner's work, not a project management dashboard or a complete portfolio archive.

## Information architecture

Keep the current section order and visual identity unless the owner explicitly requests a redesign:

1. Brand banner, name, tagline, and one-line identity.
2. About Me.
3. Personal Blog.
4. Featured Projects.
5. Tech Stack & Tools.
6. Engineering Journey.
7. Connect.

Do not reintroduce the AI Companions gallery or Development Milestones timeline. Project roadmaps, release histories, changelogs, experimental notes, agent rosters, and detailed engineering documentation belong in their respective repositories, blog, or portfolio. Link to those sources instead of duplicating them.

## Conciseness and project selection

- Treat the current simplified README as the baseline. Prefer replacing or shortening existing content to adding more content.
- Target no more than **450 English words of visible README prose** (including headings, excluding markup, URL destinations, image alt text, and comments). Do not exceed this budget without the owner's approval.
- About Me: at most two short paragraphs, approximately 80 words in total.
- Personal Blog, Tech Stack & Tools, Engineering Journey, and Connect: each should have at most one short explanatory paragraph, plus relevant existing visuals or links.
- Feature **three projects by default**. If adding a fourth, first propose which existing entry to replace; more than three featured projects requires the owner's approval. Do not automatically display every repository.
- Each featured project gets one name and optional short tech stack, one concise description, and at most one short status or link line; keep the combined visible text to 70 words or fewer per project. Use a single visual banner when appropriate, with light/dark variants counting as one visual.
- Select projects based on relevance, evidence of usable work, and the owner's current priorities. Prefer linking to the project README, release page, or demo for details.
- Avoid duplicate links where possible, decorative badges, new timelines, long feature lists, unverified achievements, repeated self-introductions, and unnecessary sections.

## Visual and factual integrity

- Preserve the existing brand, banner proportions, typography conventions, and light/dark support.
- Do not remove source assets merely because they are no longer displayed. Asset deletion or redesign requires explicit approval.
- Verify repository links, demos, release tags, version numbers, and status claims against their actual sources; do not present work in progress or plans as released features.
- Keep the profile in English while retaining established bilingual branding. Do not fabricate qualifications, statistics, or achievements.

## Update workflow and acceptance

1. Read this guide and the current README before editing.
2. Verify the proposed project information against its source repository and relevant releases or demos.
3. Decide whether to update, replace, or omit an entry; keep changes scoped to the request.
4. Check the rendered Markdown, links, images, light/dark variants, section order, project count, and visible prose length.
5. Submit a focused pull request with a short before/after summary and any exceptions. Do not merge a profile change before owner approval unless explicitly authorized.
6. After an approved merge, verify the main-branch README contains the intended changes.

Acceptance checklist:

- [ ] The profile remains a concise personal introduction, not an exhaustive catalog.
- [ ] Section order, text budget, and project limit are satisfied or explicitly approved.
- [ ] No AI companion gallery, milestone timeline, redundant content, or unsupported claims.
- [ ] Project links, visuals, and relevant status claims are correct.
- [ ] Only requested files and assets have changed.

These are repository maintenance rules, not a substitute for an automated CI check. Any future CI enforcement must be implemented and tested separately.
