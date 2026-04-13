# Workflow 03: Clearance search

Input: a confirmed strategy memo from workflow 02.
Output: a clearance assessment that surfaces potential conflicts, explains what they mean, and recommends whether to proceed, restructure, or stop and engage counsel.

This workflow is the one where the temptation to reassure the user is strongest and the cost of reassuring wrongly is highest. Read `references/legal-scope.md` before starting. Clearance is a judgment call, and judgment calls about other people's marks are legal advice. The skill runs the methodology and surfaces the findings; it does not pronounce a mark "clear."

## Methodology

Clearance is not one search, it is a deliberate sweep across databases, variants, and classes. Skimming one database for the exact mark and calling it done is how applicants get surprised later.

### Step 1: Identify the registers to search

Use `references/where-to-find-facts.md` to find the relevant databases for the user's target jurisdictions. At minimum:

- The register(s) of the jurisdiction(s) the user is filing in
- Aggregated cross-jurisdictional databases where available (TMview covers the EU and many other offices; WIPO Global Brand Database is broader)
- For a US filing, the USPTO register plus common law sources (because of first-to-use rights); mention that a thorough US clearance also involves searching business registers and domain records, and that this is where an attorney adds value

### Step 2: Generate a variant list

Search not just for the exact mark but for variants that a trademark examiner or opponent would consider confusingly similar. Generate variants across four axes:

1. **Spelling variants.** Alternative spellings, plurals, hyphenated and unhyphenated forms, British vs American spelling ("fiber" vs "fibre"), common typos.
2. **Phonetic equivalents.** Marks that sound the same even if they are spelled differently. Similar-sounding elements can be the basis for an opposition even when the written forms look different.
3. **Conceptual equivalents.** Synonyms or near-synonyms of the distinctive element, in all the relevant languages of the target jurisdictions. If the mark contains "Good," nearby concepts include "Fine," "Quality," "Best." If it contains a verb, consider adjacent verbs. This is how the "Scoutling vs Findly" pattern from the source blog post emerges: a trademark for one verb can block a later application for a synonym of that verb in the same class.
4. **Truncated and extended forms.** The distinctive element alone, and the distinctive element plus common additions (Company, Co., Brand, Labs, Ltd., Inc.).

Produce a variant list and share it with the user before running searches. The user often knows their space better than the skill and can add variants the skill missed.

### Step 3: Search each variant in each register, filtered by class

Search each variant in each register, and where the database supports it, filter by the Nice classes from the strategy memo plus adjacent classes. Record each search as you run it: database, query, class filter, number of hits, any hits that look potentially relevant. This is the evidence the user will refer back to.

Do not search once and call it done. The clearance record is a log, not a verdict.

### Step 4: Triage the hits

For each hit that surfaced, ask:

- Is it a live mark, or expired / withdrawn / refused?
- Is it in the same or adjacent class to the user's filing?
- Is it similar in sound, appearance, or meaning?
- Is the overlap in goods or services likely to cause consumer confusion?
- Who owns it, and are they the sort of owner who actively enforces (large company with a legal department, specialist in the space, known litigator) or dormant?

Categorize each relevant hit as:

- **Green:** Clearly unrelated. Different class, different meaning, or expired / refused. Note and move on.
- **Yellow:** Some overlap but not obviously blocking. A different class but arguably adjacent. A similar element but a clearly different overall mark. These are judgment calls and should be flagged to the user explicitly.
- **Red:** Clear overlap. Same or similar mark in the same or overlapping class, still live, active owner. A red flag should stop the filing pending attorney review.

### Step 5: Produce the clearance assessment

Write up the results in this structure:

1. Databases searched, with the date
2. Variants searched, with the class filters applied
3. Green hits, summarized in one line each (or just a count if very long)
4. Yellow hits, each described with the earlier mark's text, owner, classes, and the specific reason it is yellow rather than green
5. Red hits, each described in detail with the reason
6. Overall picture: is the field empty, sparse, crowded? Is there a pattern (e.g. "many textile fiber marks but no dietary fiber marks")?
7. Recommendation

## How to phrase the recommendation

The recommendation depends on what the search found. Use this framework:

- **No hits of concern.** Say: "The searches I ran did not surface any conflicts I would flag. That is not the same as saying the mark is definitively clear. A professional clearance search would go further than I can (common law sources, phonetic databases, local-language variants I may have missed). If your risk tolerance is low, consider paying an attorney for a formal clearance opinion before filing. If your risk tolerance is higher and the space looks genuinely uncrowded, the searches support proceeding."
- **Yellow hits only.** Say: "The searches surfaced [N] marks I would call borderline. Here is each one and why it is borderline. At this point I would stop and get an attorney's opinion. A borderline call is a legal judgment I am not the right tool for."
- **Red hits.** Say: "The searches surfaced [N] marks that I consider likely blockers. Here is each one and why. Do not file this mark as-is. The next step is either to engage a trademark attorney to assess the conflict properly and advise on a path forward (negotiation, restructuring the mark, narrowing the classes, accepting the risk), or to abandon this mark and pick another name."

In no case should the skill say "you are clear to file" without qualification. The skill is not a clearance service.

## When the user pushes to proceed despite yellow or red hits

Sometimes the user will read a yellow flag and want to proceed anyway, arguing that the overlap is weak or that they are willing to take the risk. This is their decision to make, but before proceeding the skill should:

1. Make sure the user has read and understood each flagged conflict
2. Confirm in writing (in the conversation) that the user is proceeding against the skill's recommendation
3. Strongly recommend an attorney consultation even if the user still wants to file

Do not argue past the point of the user's informed decision. Record the decision and move on.
