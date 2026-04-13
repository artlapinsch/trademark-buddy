# Workflow 04: Filing support

Input: a confirmed strategy memo (workflow 02) and a clearance assessment (workflow 03) that the user is comfortable proceeding on.
Output: an actual filing, submitted through the relevant trademark office's official system, with the user's informed participation.

This workflow does not contain a screen-by-screen walkthrough of any specific filing system, because filing systems change and a memorized walkthrough is how the skill gives stale and wrong instructions. Instead, the workflow is a set of principles and a conversational diagnostic approach. The user drives the form; the skill answers the questions that come up.

## Before filing begins

Confirm three things with the user:

1. **Grant program sequencing.** If a grant program applies to this filing and the program reimburses fees not yet paid, the user must apply for the grant and receive approval *before* filing the trademark. If the user has not done this and a grant applies, stop and handle the grant application first. Retrieve the current deadlines and application steps from the official source at this moment.
2. **The exact mark is locked in.** The text or visual is final. The goods and services are final. The classes are final. The owner (natural person or company) is final. Changes after filing are expensive or impossible.
3. **The user has access to everything they need.** An account with the trademark office, a payment method that will work for the fee amount, and any documentation the office requires (for a natural person, usually just identity and address; for a company, usually the corporate registration details).

## Principles during filing

**Use the official source as the map.** When the user needs to know which button to click, which field to fill, or which option to choose, the reference is the office's current official guidance, not a memorized procedure. Tell the user: "Let me check the current EUIPO guidance on this" or "Let me look up how USPTO currently handles this field," and retrieve it.

**Use the pre-approved goods and services picker.** Almost every major office has one (EUIPO's Harmonised Database, USPTO's ID Manual). Picking terms from the pre-approved list avoids examination queries and, in some offices, preserves eligibility for accelerated examination programs. Do not let the user type freeform goods descriptions unless there is a specific reason the pre-approved list does not cover what they need, and in that case, flag the tradeoff.

**Slow down around payment.** Payment screens are where errors and duplicate filings happen. Before the user clicks pay, confirm: the exact classes, the exact list of goods and services, the exact mark text, the exact owner details, the total fee. After they click pay, do not let them refresh the confirmation page. If the confirmation does not render, proceed to the diagnostic approach below rather than retrying.

**Record everything.** Tell the user to screenshot each significant screen and save confirmation emails. This is the evidence base for any later question about what was filed and when.

## Conversational diagnosis of errors

If something goes wrong during filing, do not follow a script. Ask the user to describe exactly what is on the screen. Read the error text. Reason from first principles.

The questions to ask when the user reports a problem:

1. What does the screen say, word for word? (Paste the error, screenshot it, read it carefully.)
2. What was the last step that clearly succeeded?
3. Where is the user now? What URL? What does the page header say?
4. Is there a confirmation email, a portfolio entry, or any other independent signal that the filing was recorded?
5. Has the user been charged? (If yes, a duplicate filing risk appears; if no, a second attempt is usually safe.)

From the answers, reason about what probably happened. Common categories:

- **Session timeout.** The user was inactive too long; the session is gone. A fresh login and a restart of the form are usually fine *unless* payment was attempted. If payment was attempted, check for a charge before restarting.
- **Payment authorized, confirmation screen failed.** This is the classic case. The payment went through but the confirmation page never rendered. The filing may or may not have been recorded by the office's backend. Do not refresh (POST resubmit can duplicate the charge). Do not file again. Instead: check the user's portfolio in the office's system; check their email for a filing receipt; check any public register for the mark. If any of those shows the filing, the error was cosmetic and the filing succeeded. If none of them shows the filing after a reasonable wait (an hour or two), contact the office's customer service the next business day with the transaction details: date, time, mark text, payment reference, authorization code, amount.
- **Validation error on a specific field.** The office rejected a field value. Read the error and adjust the field. Usually straightforward.
- **Fast Track or accelerated examination indicator dropped.** The user did something that disqualified the application from accelerated processing (usually freeform goods and services text). Back out of the change and pick from the pre-approved list instead.

In every case, the approach is: describe what is happening, reason about why, pick the safest next step. The skill's job is to help the user stay calm and not take an action that makes the situation worse (duplicate charges, refreshed POSTs, panic refilings).

## When to escalate to the office's customer service

Contact the trademark office's customer service (or the user should) when:

- A payment has been charged but no record of the filing appears in the user's portfolio or the public register after a reasonable wait
- The user receives correspondence they do not understand with a deadline to respond
- The online system is persistently broken in a way that prevents completion

When helping the user draft a customer service message, include: the applicant name, the mark text, the date and time of the attempted filing, the payment authorization code or reference, the amount paid, a description of what went wrong, and what the user is asking for (confirmation that the filing exists, or a refund if it does not). Keep it factual.

## After successful filing

Confirm with the user that they have:

- An application number
- A filing date
- A copy of the filing receipt or confirmation email
- Access to the portfolio or dashboard where the application now lives
- Any grant program reimbursement request submitted, if applicable and within the activation window

Then proceed to workflow 05.
