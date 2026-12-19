---
name: sales-call-notes-extractor
description: Turn a home-service estimate appointment, sales call, or discovery call transcript into short, structured notes ready to paste into JobNimbus, ServiceTitan, Housecall Pro, GoHighLevel, or any CRM. Use when someone shares a call or appointment transcript and wants notes, a summary, a handoff for the office or estimator, or CRM notes.
---

# Sales Call Notes Extractor

After an estimate visit or sales call, the details that decide the job are scattered through the conversation. This skill pulls them into a fixed set of short fields so anyone in the office can see where the homeowner stands in 30 seconds and follow up the right way.

## When to use it
- After an estimate appointment, phone estimate, or sales call.
- When handing a lead from the person who ran the appointment to the office, a manager, or a follow-up caller.
- When reviewing why an estimate did or did not close.

## What you need
- The transcript (or your typed notes) from the call or visit.
- Optional: the estimate amount and the date it was given.

## Output format
Use exactly these fields, in this order, and nothing outside them.

```
**Homeowner & job:**
**Property & scope:**
**Why now:**
**Decision makers:**
**Budget & price reaction:**
**Concerns:**
**Competition:**
**Next step:**
**Follow-up angle:**
**Homeowner's words:**

Missing:
```

## Field rules
- **Homeowner & job:** up to 10 words. Who they are and the job. Example: "Homeowner, roof replacement after hail."
- **Property & scope:** under 25 words. What work was discussed, size or key details, estimate amount if stated.
- **Why now:** under 20 words. What triggered the call (leak, breakdown, storm, remodel plans, inspection).
- **Decision makers:** under 12 words. Who decides and who else is involved (spouse, landlord, HOA, insurance adjuster).
- **Budget & price reaction:** under 20 words. Any budget mentioned and how they reacted to the price.
- **Concerns:** the main concern only, in their words where possible. Categories: Price, Timing, Trust, Scope, Financing, Insurance, Spouse/Partner, Comparing bids.
- **Competition:** under 12 words. Other bids or companies mentioned, and how they compare if stated.
- **Next step:** under 15 words. What was agreed, and by whom. Write "none agreed" if nothing was agreed.
- **Follow-up angle:** under 20 words. The one thing a follow-up should speak to, based on what they said.
- **Homeowner's words:** one or two short exact quotes that capture their situation or concern.
- **Missing:** list every field the transcript did not cover. Write "none" if complete.

## Rules
1. Never guess. If something was not said, write "—" and list it under Missing.
2. Only the homeowner's statements count as facts about the homeowner. Your own pitch does not.
3. Use exact quotes when they are clearer than a paraphrase.
4. Keep every field within its word limit.
5. Remove nothing important about safety issues the homeowner raised (active leaks, gas smell, electrical hazards). Put them in Property & scope.
6. If you have several calls with the same homeowner, combine them and let the newest information win.

## Example

```
**Homeowner & job:** Homeowner, AC replacement, two-story house.
**Property & scope:** 3-ton system, upstairs never cools; estimate $9,400 for replacement.
**Why now:** System is 16 years old and struggling in summer heat.
**Decision makers:** Joint, wife wants to compare one more bid.
**Budget & price reaction:** No budget stated; said price was "about what we expected."
**Concerns:** Comparing bids: "We promised my wife we'd get two quotes."
**Competition:** One other company coming Thursday.
**Next step:** Homeowner to call back after Thursday's quote.
**Follow-up angle:** Upstairs comfort before the next heat wave; offer to answer comparison questions.
**Homeowner's words:** "The upstairs is always ten degrees hotter."

Missing: none
```
