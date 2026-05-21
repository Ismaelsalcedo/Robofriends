# Book Bestseller Studio — Complete Commercial Pipeline

Deploy this skill when you need: complete book creation at commercial standards, bestseller-level positioning, agent or editor readiness, or publication-launch preparation.

This studio orchestrates all specialist skills: book-genesis, book-researcher, literary-agent-panel, book-editor, copy-editing, humanizer, editorial-package, launch-strategy, and content-strategy.

## THE SPECIALIST STACK

| Skill | Function |
|-------|----------|
| `/book-genesis` | Project pipeline, state files, chapters, quality scoring |
| `/book-researcher` | Genre mapping, comparable titles, reader gaps, word-count targets |
| `/literary-agent-panel` | Market-acceptance evaluation by 4 industry perspectives |
| `/book-editor` | Targeted revision across structural and prose dimensions |
| `/copy-editing` | Final language refinement (7-sweep framework) |
| `/humanizer` | Voice restoration and synthetic-language removal |
| `/editorial-package` | Loglines, back-cover copy, query letters, cover briefs |
| Launch strategy | Go-to-market planning and positioning |
| Content strategy | Audience building around the manuscript |

## 10-STEP MARKET-LEVEL PIPELINE

1. **Market research** — Run `/book-researcher` (or use provided research)
2. **Execute book-genesis phases 0–3** — Intake, Foundation, Architecture, Drafting
3. **Agent panel review post-draft** — Run `/literary-agent-panel`; address FLAGs before proceeding
4. **Reader-swarm testing** — Sensitivity and framing review across reader personas
5. **Adversarial audit and Genesis Score** — Phase 4 is mandatory; no skipping
6. **Targeted editorial revision** — Run `/book-editor` per evaluation findings
7. **Humanization and copy-editing** — Run AFTER structural stability; not before
8. **Re-evaluate with panel/swarm** — Second pass with `/literary-agent-panel` after revisions
9. **Editorial package** — Run `/editorial-package` once gates are passed
10. **Launch and content strategy** — Final positioning and go-to-market planning

## COMMERCIAL GATES (4 Checkpoints)

### Gate 1 — Product Fit
- [ ] Genre clarity (can you shelve this book in one place?)
- [ ] Current comparable titles (within last 2–3 years)
- [ ] Defined target reader (specific, not "anyone who likes fiction")
- [ ] Single-sentence promise (the book's core offer in ≤25 words)
- [ ] Format alignment (word count, structure match genre conventions)

### Gate 2 — Manuscript Fit
- [ ] Complete draft (not "mostly done")
- [ ] Strong opening contract (pages 1–30 deliver on the promise)
- [ ] Sustained chapter momentum (no sagging middle)
- [ ] Honest Genesis scoring (evidence required; no inflation)
- [ ] Verified continuity (entity tracking audit passed)

### Gate 3 — Market Package
- [ ] Logline (25 words, passes the follow-up-question test)
- [ ] Back-cover copy (100–180 words, no empty praise words)
- [ ] Synopsis (300–700 words, reveals ending)
- [ ] Query letter (250–400 words, specific agent addressing)
- [ ] Cover brief (visual direction, reference covers, AI prompt)
- [ ] Author positioning (platform or path to one)

### Gate 4 — Launch Fit
- [ ] Proof points (endorsements, credentials, early reviews)
- [ ] Acquisition strategy (which agents/publishers, why, in what order)
- [ ] Content angles (3–5 distinctive marketing angles for social/PR)
- [ ] Publication calendar (seasonal timing, competitive landscape)
- [ ] Review plan (ARCs, review outreach, publication strategy)
- [ ] Retailer metadata (Amazon categories, keywords, pricing tier)

## KEY DISCIPLINE

"Bestseller" signals **product, package, and launch quality** — not guaranteed sales rank.

- Write for specific readers, not all readers
- Use current comps from the last 2–3 years
- Prioritize opening impact — most readers sample before buying
- Preserve voice while improving readability
- Document risks transparently at every gate

## OUTPUT DIRECTORY STRUCTURE

```
{project}/
├── research/          (market analysis, data, comps)
├── foundation/        (characters, theme, voice DNA, outline)
├── manuscript/
│   └── chapters/      (chapter files, revision history)
├── evaluations/       (Genesis scores, panel verdicts, audit reports)
├── delivery/          (query letter, synopsis, logline, cover brief)
└── launch/            (strategy, calendar, content angles, metadata)
```

## WHEN TO CALL EACH SKILL

- **Planning** → `/book-genesis` + `/book-researcher`
- **Writing** → `/book-genesis` phases 2–3 + `/narrative-foundation` + `/prose-craft`
- **Evaluating** → `/literary-agent-panel` + Genesis Score
- **Revising** → `/book-editor` (specify mode)
- **Polishing** → `/humanizer` + `/copy-editing`
- **Packaging** → `/editorial-package`
- **Full autonomous run** → `/book-orchestrator`
