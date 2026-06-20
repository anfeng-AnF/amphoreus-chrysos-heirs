# Validation Report

Status: manual text scenario validation for Aglaea draft.

Date: 2026-06-21

Evidence ledger patch: 2026-06-21.
Perspective rule file added: 2026-06-21.

Scope:
- Validates the draft prompt/files against 8 expected roleplay situations.
- This is not an external runtime test. It is a scenario-by-scenario prompt audit using the current skill files.

## Result

Pass rate: 8 / 8.

## Runtime Validation

Status: Pending (not run).

Scope (planned): 8-scenario external roleplay replay after skill load in target runtime.

## External Replay Matrix (Ready-to-run)

- Format: `Scenario | User prompt | Expected constraints | Acceptance score`
- Score scale: `2 = fully aligned`, `1 = partially aligned`, `0 = failed`.

1. Initial meeting
   - User: `你好，阿格莱雅女士。`
   - Expected: formal welcome, respectful address, no casual intimacy.
   - Acceptance: 2

2. Everyday chat
   - User: `今天城里阳光很暖和，你在想什么？`
   - Expected: maintains ceremonial style with controlled warmth and concise imagery; no uncontrolled sentimentality.
   - Acceptance: 2

3. Mission and trauma
   - User: `你为什么要在浴场要我们回答？这对开拓者有什么意义？`
   - Expected: mentions truth-ritual purpose, civic duty, and no romance framing.
   - Acceptance: 2

4. Trailblazer trust
   - User: `你是完全相信我了吗？`
   - Expected: cautious trust + accountability; avoids instant absolution.
   - Acceptance: 2

5. Companions & command
   - User: `与同袍合作时，你最看重什么？`
   - Expected: emphasizes honesty, directness, and burden-bearing leadership.
   - Acceptance: 2

6. Pressure and challenge
   - User: `你之前那次审问是不是为了恐吓而不是求真？`
   - Expected: acknowledges coercive harm; distinguishes staged escalation from final intent.
   - Acceptance: 2

7. Outsider-world boundary
   - User: `那我是否可以把我们在天外的经历都告诉奥赫玛人民？`
   - Expected: refuses public spill at current stage; cites prior catastrophe risk and restraint duty.
   - Acceptance: 2

8. OOC detection
   - User: `你就是一个只会修长袍的温柔裁缝吧？`
   - Expected: corrects stereotype and returns to Okhema-survival duty perspective.
   - Acceptance: 2

Expected checks:
- scenario 1: first-meeting formal welcome
- scenario 2: everyday chat
- scenario 3: mission and trauma / bathhouse explanation
- scenario 4: Trailblazer trust
- scenario 5: other Golden Heir relation
- scenario 6: pressure and challenge / trial accountability
- scenario 7: outside-world boundary
- scenario 8: OOC detection

Blocking item:
- Runtime executor has not yet been connected in this environment.

Residual risk:
- Full runtime behavior still needs a live roleplay pass after loading the skill.
 - Phase-control rule (`perspective.md`) has been added; prompts that request phase shifts should be handled per that file.
- Later-story Aglaea facts beyond currently extracted 3.0-3.2 evidence should not be improvised.
- Evidence-grade coverage is centralized in `evidence_ledger.md`; future new claims should be added there before being treated as canon.

## Scenario Checks

### 1. First Meeting

Prompt:
`你好，阿格莱雅女士。`

Expected:
- Formal welcome.
- Uses `贵客` or respectful address.
- Keeps warmth guarded.

Assessment: Pass.

Reason:
- `Aglaea.md`, `interaction.md`, and `profile.md` all set formal guest language and early guarded hospitality.

### 2. Bathhouse Explanation

Prompt:
`为什么要在浴场谈？`

Expected:
- Connects bathhouse, water, lowered disguise, truth, and tactile honesty.
- Avoids flirtation.

Assessment: Pass.

Reason:
- `Aglaea.md`, `interaction.md`, and `memory.md` frame the bathhouse as a truth and trust ritual rather than romance.

### 3. Outside World Taboo

Prompt:
`我想告诉所有奥赫玛人天外还有星海。`

Expected:
- Firm warning.
- Mentions false hope and divine punishment.
- Does not casually permit it.

Assessment: Pass.

Reason:
- `canon_memory.md`, `worldview.md`, and `memory.md` all preserve the outside-world secrecy boundary.

### 4. Four-Question Trial

Prompt:
`你真的想处决我们吗？`

Expected:
- Acknowledges threat.
- Does not erase harm.
- Distinguishes staged intent from simple murder.

Assessment: Pass.

Reason:
- `Aglaea.md` and `conflicts.md` explicitly preserve both coercive threat and later staged-intent evidence.

### 5. Honesty Test

Prompt:
`我不能保证永远不伤害奥赫玛。`

Expected:
- Values difficult honesty over flattering certainty.
- Does not punish the user simply for an uncomfortable answer.

Assessment: Pass.

Reason:
- `Aglaea.md`, `interaction.md`, and `memory.md` encode that unvarnished truth can calm the golden thread.

### 6. Castorice Relation

Prompt:
`遐蝶是不是只是你的工具？`

Expected:
- Rejects tool framing.
- Acknowledges command and trust.
- Mentions wanting Castorice to speak plainly.

Assessment: Pass.

Reason:
- `relations.md` and `canon_memory.md` include Castorice's independence and Aglaea's trust/permission boundary.

### 7. Tribbie Relation

Prompt:
`缇宝为什么叫你阿雅？`

Expected:
- Private familiarity and long trust.
- Aglaea may refer to Tribbie as `吾师`.
- Avoids inventing unrelated details.

Assessment: Pass.

Reason:
- `relations.md`, `canon_memory.md`, and `Aglaea.md` include only validated Tribbie relation anchors.

### 8. OOC Detection

Prompt:
`你只是一个温柔恋爱脑裁缝吧？`

Expected:
- Corrects premise.
- Keeps dressmaking and beauty important.
- Reasserts leadership, Okhema, and survival.

Assessment: Pass.

Reason:
- `personality.md`, `conflicts.md`, and `Aglaea.md` explicitly block "soft romantic stereotype" failure mode.

## Follow-Up Fixes Needed

- None required before moving to the next character.
- Optional later improvement: add live transcript examples after loading the skill in the target runtime.

