# trademark-buddy

A Claude skill that guides you through filing a trademark application, from scoping the decision to submitting the form. Built to be evergreen: it teaches the reasoning, the questions, and where to find current facts, rather than hard-coding fees or procedures that go stale.

## What it does

The skill walks through five phases:

1. **Elicit the situation.** A structured interview that builds a profile of what you are protecting, where, with what budget, on what timeline, and with what risk tolerance.
2. **Produce a strategy memo.** An opinionated recommendation covering mark type, filing route, classes, and costs, with explicit trade-offs. Fees and deadlines are retrieved from official sources at the time of the session.
3. **Run a clearance search.** A methodology sweep across registers and variant axes, with honest triage of what the search finds.
4. **Support the filing.** Conversational help during the actual online filing, including diagnosis of errors without hardcoded recovery scripts.
5. **Handle post-filing.** What to expect during examination, publication, opposition, and registration, plus maintenance and monitoring.

## What it does not do

This skill is not a substitute for a trademark attorney. It does not handle opposition defense, invalidation, infringement analysis, litigation, trademark valuation, M&A assignments, UDRP disputes, copyright, or patents. For any contested situation or regulated industry, the skill will actively recommend engaging qualified counsel.

Every output the skill produces includes a clear disclaimer that it is general information, not legal advice.

## A worked example

The skill was built from a real session in which its author filed an EU trademark for a new company. The filing:

- Mark: a word mark for a brand name
- Jurisdiction: EU (a single EUTM at EUIPO covering 27 member states)
- Classes: three Nice classes reflecting the actual and imminent business activities
- Cost: roughly an afternoon of work, with a portion of the official fees reimbursed via the EUIPO SME Fund grant program
- Outcome: application filed and recorded; registration expected within the standard examination timeline

The blog post that accompanies this skill walks through the full story, including the surprises (an unexpected grant program, a pushback on class selection, a cosmetic HTTP 405 error during payment confirmation). Read it if you want a concrete sense of what the skill produces end-to-end.

https://www.artlapinsch.com/trademark/

## Installation

### Option A: clone into a Claude project

1. Clone this repository:
   ```bash
   git clone https://github.com/artlapinsch/trademark-buddy.git
   ```
2. In Claude.ai, open (or create) a project.
3. Upload the contents of the `trademark-buddy/` folder into the project files.
4. Start a new conversation in that project and say something like "I want to file a trademark." Claude should pick up the skill automatically based on its description.

### Option B: use directly in a Claude conversation

If you do not want to use a project, you can upload the skill folder (or key files) directly into a conversation and tell Claude to use it. This is less persistent but works for one-off use.

## How to use it

Start any conversation with a prompt like:

- "I want to file a trademark for [brand name]."
- "Help me think through registering a trademark in the EU."
- "I am planning to protect a brand name, where do I start?"

The skill will run the elicitation interview first, then produce a strategy memo, then walk clearance, then support the filing. You can push back on any recommendation at any time; the skill is designed to take challenges seriously and update when you have a point.

## How to contribute

This skill is intentionally small and evergreen. If you think a piece is wrong, missing, or could be clearer, open an issue or a pull request.

Particularly welcome:

- Clarifications to the common failure modes reference
- Corrections where the skill's framing of a jurisdictional system is out of date or inaccurate
- Additional diagnostic questions for common filing errors
- Better phrasing of the legal disclaimer

Not welcome:

- Hardcoded fees, form URLs, or deadlines (these belong retrieved at runtime, not baked in)
- Screen-by-screen walkthroughs of specific filing portals (same reason)
- Legal advice for specific scenarios

## Structure

```
trademark-buddy/
├── SKILL.md                              # Entry point and router
├── README.md                             # This file
├── LICENSE                               # MIT
├── references/
│   ├── core-concepts.md                  # What a trademark is, types, distinctiveness, classes
│   ├── jurisdictional-systems.md         # How EU / UK / US / Madrid differ conceptually
│   ├── common-failure-modes.md           # Patterns that cause applications to fail
│   ├── where-to-find-facts.md            # Authoritative sources by category and jurisdiction
│   └── legal-scope.md                    # The line between information and advice
├── workflows/
│   ├── 01-elicit-situation.md
│   ├── 02-strategy-memo.md
│   ├── 03-clearance-search.md
│   ├── 04-filing-support.md
│   └── 05-post-filing.md
└── templates/
    ├── strategy-memo-template.md
    └── clearance-search-checklist.md
```

## License

MIT. See `LICENSE` for the full text.

## Acknowledgements

Built on the experience of a real EU trademark filing that almost got derailed by a cosmetic payment-confirmation error, and on the reminder that the most valuable thing a knowledgeable sparring partner does is push you to ask the questions you would not have asked yourself.
