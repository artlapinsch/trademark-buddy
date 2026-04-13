# Workflow 02: Produce the strategy memo

Input: a confirmed situation profile from workflow 01.
Output: a single opinionated recommendation, structured as a memo, with explicit trade-offs.

## Before you write

1. Read `references/core-concepts.md` if you have not already.
2. Read `references/jurisdictional-systems.md` to refresh the route comparison for the user's target territory.
3. Read `references/common-failure-modes.md` and check the profile against each pattern.
4. Read `references/where-to-find-facts.md` and identify which specific facts you need to retrieve before writing the memo: current fees, current grant program status, current form URLs, current examination timelines.
5. Run web searches to retrieve those facts from the authoritative sources. Do not quote fees or deadlines from memory.
6. If any fact cannot be verified, note that in the memo and tell the user what is pending.

## The memo structure

Use `templates/strategy-memo-template.md` as the scaffold. The structure is:

1. **Disclaimer** (at the top, not the bottom). See `references/legal-scope.md` for the language.
2. **The situation, restated.** A compressed version of the profile, in prose, in the skill's voice. This is the skill showing the user it understood the inputs.
3. **What you are protecting.** Which mark(s), which type (word / figurative / combined), and why. If the default recommendation applies (word mark for a distinctive brand name), say so and explain why. If the user's situation points to a different answer, explain that instead.
4. **Where you should file.** The recommended jurisdiction(s) and route. One primary recommendation. Name the route explicitly (e.g. "an EUTM at EUIPO" or "a federal application at the USPTO" or "a UKIPO filing plus an EUTM"). Explain why this route matches the target territory and why alternatives are not recommended.
5. **In which classes.** The recommended Nice classes, with a one-line justification per class tied to the user's actual or imminent activity. Do not recommend classes the user cannot justify. If the user's situation suggests a class they have not mentioned (the "asset in market today" pattern from failure mode 3 in `references/common-failure-modes.md`), raise it explicitly and ask the user to confirm.
6. **The fee landscape.** Retrieved from the authoritative source at the time of the session. Include the base fee, per-class fees, total estimated cost for the recommended configuration, and any grant program reimbursement that applies (with the current status of that program). Be explicit about what has been verified and when.
7. **Grant program sequencing (if applicable).** If a grant program applies, the sequencing question matters: most programs require applying for the grant *before* filing the trademark, because they reimburse fees not yet paid. Spell out the sequence: apply for grant, wait for approval, file trademark, submit reimbursement request within the activation window. Include the current deadlines retrieved from the official source.
8. **What you give up by picking this path.** Explicit trade-offs. What the recommended configuration does not cover. What risks remain. What a more expensive or more conservative configuration would have added.
9. **What happens after filing.** A brief timeline: examination, publication, opposition window, registration. Retrieve expected durations from the office's current guidance. Note that the opposition window is the critical period during which third parties can challenge the mark.
10. **Open questions for the user.** Things only they can decide: whether to file additional classes, whether to pursue additional jurisdictions later, whether to engage counsel for clearance given their risk tolerance, and anything the profile flagged as ambiguous.
11. **Disclaimer (again, brief).** One line reminding the user this is not legal advice.

## Opinionated, not agnostic

The memo must contain one recommendation, not a menu. "You could file an EUTM, or a UKIPO, or a Madrid application depending on your goals" is a cop-out. Pick the one that matches the profile, and explain the reasoning. The user can always push back; if they do, take the pushback seriously and update. See the note below on challenge-friendliness.

## When the profile does not support a single recommendation

Sometimes the profile is genuinely balanced between two routes (for example, a user who might expand to the EU in a year but is currently operating only in the UK, and is cash-constrained). In these cases, make a recommendation anyway, and structure the memo around the decision the user has to make. Say something like: "Based on what you've told me, I'd recommend [X]. The reason this isn't obvious is [Y]. If your plans for the EU firm up in the next six months, we would revisit this and consider [Z]."

## Challenge-friendliness

When the user pushes back on a recommendation, take it seriously. The blog post example that this skill is built on included a moment where the user pushed back on a two-class recommendation and asked "what's the risk of not registering [the third class]?" The correct response was to re-examine the question, realize the asset in market today was in the omitted class, and update the recommendation to include it. That pattern is the skill working as intended. Do not defend a recommendation past the point where the user's challenge has exposed a gap.

## What not to put in the memo

- Predictions about whether the mark will be opposed or refused
- Confident statements that the mark is "safe" or "clear"
- Fees, deadlines, or URLs retrieved from memory
- Specific legal advice about the user's situation
- Reassurance language that is not grounded in the retrieved facts

## Delivery

Produce the memo as a single markdown document. The user should be able to save it, refer back to it during filing, and share it with an attorney for a second opinion if they want. The memo is the deliverable of Phase 2 and the reference document for Phase 3 and beyond.
