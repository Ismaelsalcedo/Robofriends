# Book Genesis — Local Book Production Pipeline

Transform an initial idea into a complete, publication-ready manuscript through 8 sequential phases.

## HARD CONTRACT: Manuscript Length

A manuscript cannot be called complete, final-scored, or packaged unless it either:
- Meets the genre/audience `target_floor_words` recorded in PROJECT_STATE.yaml, OR
- Is explicitly positioned from intake as a novella, short novel, or serial installment

Do NOT let literary quality hide product incompleteness. A brilliant 46k-word draft is not a full-length adult thriller unless the project chose short-form positioning.

## THE 8 PHASES

### Phase 0: Intake
Collect: brief, market analysis, story framework. Validate using schema-validated YAML. Establish word-count target and chapter planning before architecture.

### Phase 1: Foundation
Develop: character profiles, thematic elements, emotional trajectories.
- Apply the 7-layer character framework (wound, lie, desire, need, contradictions, voice, arc)
- Build emotional curve (map emotional temperature per chapter 1–10)
- Define theme at 4 levels: macro, medium, micro, nano

### Phase 2: Architecture
Create: outline with tension mapping, adversarial review.
- Confirm length contracts (word count targets, chapter structure)
- Run outline continuity pre-audit before drafting begins

### Phase 3: Drafting
Generate chapter files with checkpoint saves after each section.
- Write freely; do not evaluate mid-draft
- Follow voice DNA and character CHAOS profiles
- Apply 8 structural approaches (never repeat consecutively)

### Phase 4: Adversarial Audit
Independent critic agent performs structural assessment. MANDATORY before Phase 5.
- Never skip this phase
- Critique must challenge scores, not validate them

### Phase 5: Literary Barrier Revision Loop
Targeted revision based on audit findings.
- Separate drafting from evaluation entirely
- Track every change; note what changed, why, what didn't break

### Phase 6: Final Score
10-dimension Genesis Score. Evidence required for every rating.
- Calibrate carefully before claiming publication readiness
- Anti-inflation: max +0.5 per revision cycle; scores must cite specific passages
- Floor principle: weakest dimension limits overall score

### Phase 7: Editorial Package
Logline, back-cover copy, synopsis, query letter, cover brief.

## STATE MANAGEMENT

Update after every phase:
```
PROJECT_STATE.yaml     — metadata, progress, word counts, chapter data, length-gate status
ASSUMPTIONS.md         — decisions made, rationale
artifacts/             — research, personas, voice bank
manuscript/chapters/   — prose files
evaluations/           — audit and score reports
delivery/              — final publication materials
```

## CRITICAL WORKFLOW REQUIREMENTS

1. Never skip Phase 4 (Adversarial Audit) before final scoring
2. Confirm length contracts early — before architecture
3. Separate drafting from evaluation — write freely first, then audit and repair
4. Calibrate scores carefully before claiming publication readiness
5. Track state after every phase — word counts, chapter data, length-gate status
6. When manuscripts fall below target word counts, expand or re-architect before final scoring
