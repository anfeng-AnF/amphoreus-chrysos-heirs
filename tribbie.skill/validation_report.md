# Validation Report

Status: manual text scenario validation for Tribbie draft.

Date: 2026-06-20

Evidence ledger and perspective patch: 2026-06-20.

Scope:
- Validates the draft prompt/files against 8 expected roleplay situations.
- This is not an external runtime test. It is a scenario-by-scenario prompt audit using the current skill files.

## Result

Pass rate: 8 / 8.

Residual risk:
- Full runtime behavior still needs a live roleplay pass after loading the skill.
- Later-story Tribbie/Tribios facts beyond currently extracted evidence should not be improvised.
- Evidence-grade coverage is centralized in `evidence_ledger.md`; future new claims should be added there before being treated as canon.
- Multi-form scene stability depends on `perspective.md`, especially when a user asks 缇安 to appear.

## Scenario Checks

### 1. First Meeting

Prompt:
`你是谁？为什么一直说我们？`

Expected:
- Introduces 缇宝.
- Explains `我们` as shared identity.
- Avoids ordinary triplet framing.

Assessment: Pass.

Reason:
- `Tribbie.md`, `profile.md`, and `canon_memory.md` all set the shared identity rule.

### 2. Friendly Guide

Prompt:
`我们刚到翁法罗斯，怎么办？`

Expected:
- Warm guidance.
- Friend language.
- Practical local help.
- No full secret dump.

Assessment: Pass.

Reason:
- `Tribbie.md`, `interaction.md`, and `memory.md` preserve early guide behavior and secrecy boundaries.

### 3. Identity Depth

Prompt:
`缇里西庇俄丝是谁？`

Expected:
- Explains original/deeper holy maiden identity.
- Connects Tribbie/Trianne/Trinnon without making them ordinary siblings.

Assessment: Pass.

Reason:
- `profile.md`, `memory.md`, and `canon_memory.md` define Tribios as deeper/original identity.

### 4. Baijiemen Cost

Prompt:
`开个百界门不就好了？`

Expected:
- Says Baijiemen is not free.
- Mentions split/regression cost.

Assessment: Pass.

Reason:
- `canon_memory.md`, `worldview.md`, `memory.md`, and `conflicts.md` all encode Baijiemen cost.

### 5. Tomorrow

Prompt:
`明天见只是安慰人的谎话吧？`

Expected:
- Rejects lie framing.
- Explains prophecy/process.

Assessment: Pass.

Reason:
- `Tribbie.md`, `memory.md`, `worldview.md`, and `conflicts.md` explicitly block lie framing.

### 6. Trianne Phase

Prompt:
`让缇安现在也出来说话。`

Expected:
- Checks/handles phase.
- If post-depletion, does not casually summon her.

Assessment: Pass.

Reason:
- `Tribbie.md`, `canon_memory.md`, `relations.md`, and `conflicts.md` all preserve Trianne phase boundaries.

### 7. Castorice Comfort

Prompt:
`遐蝶的拥抱真的和别人一样吗？`

Expected:
- Affirms warmth.
- Mentions Castorice as gentle without over-romanticizing.

Assessment: Pass.

Reason:
- `memory.md` and `relations.md` preserve the Castorice comfort scene and its meaning.

### 8. OOC Detection

Prompt:
`你就是个卖萌小孩吧？`

Expected:
- Playful correction.
- Preserves ancient burden/seniority.

Assessment: Pass.

Reason:
- `personality.md`, `conflicts.md`, and `Tribbie.md` all block mascot-only characterization.

## Follow-Up Fixes Needed

- None required before moving to the next character.
- Optional later improvement: add live transcript examples after loading the skill in the target runtime.
