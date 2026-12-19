---
name: estimate-followup-leak-audit
description: Audit a list or CSV export of unclosed estimates from JobNimbus, ServiceTitan, Housecall Pro, GoHighLevel, or a spreadsheet for a home-service business. Calculates the revenue sitting in open estimates, sorts them by priority, and builds a 7-day revival action list using a handraiser first message, one-question replies, and light bumps. Use when someone shares open estimates, unsold quotes, or a "sent estimates" report and asks what is on the table or who to follow up with.
---

# Estimate Follow-Up Leak Audit

Most home-service businesses have a pile of estimates that were sent and never answered. This skill reads that list, shows how much revenue is sitting there, decides who to contact first, and writes the follow-up plan and messages for the next 7 days.

## When to use it
- You exported open, sent, or unsold estimates from your CRM.
- You want to know how much money is sitting in unclosed estimates.
- You want a prioritized follow-up list and ready-to-send messages.

## What you need
- A CSV or pasted list of estimates. Helpful columns: customer first name, phone or email, job type, estimate date, estimate amount, status, last contact date, salesperson.
- Your trade and company name.
- Optional: your average close rate on estimates, if you know it.

### Where to export from
- **JobNimbus:** open your estimates or jobs list, filter to estimates that are sent and not approved or sold, and export to CSV.
- **ServiceTitan:** run an estimates report filtered to open or unsold estimates in your date range, then export.
- **Housecall Pro:** open estimates, filter by status (for example sent or open), and export.
- **GoHighLevel:** export opportunities in your estimate or proposal stage from the pipeline, or export contacts with the estimate details.
- **Spreadsheet:** any list with the columns above works.
Menu names change over time. If you cannot find the export, paste the list instead.

## Steps

### 1. Clean the list
- Remove estimates marked sold, won, approved, declined for good, or duplicates.
- Remove anyone who asked not to be contacted.
- Flag rows missing a name, phone, job type, date, or amount. Do not guess missing values.

### 2. Calculate what is on the table
- Count open estimates.
- Add up the estimate amounts: total open estimate value.
- If the owner gives an average close rate, estimate recoverable revenue as open value times close rate, and label it an estimate.
- Break totals down by age: 0–30 days, 31–90 days, 91–365 days, over 1 year.

### 3. Prioritize
Score each estimate and sort highest first:
- **Recency:** newer estimates rank higher. Under 90 days is best.
- **Value:** larger estimates rank higher.
- **Timing:** jobs tied to the current season, a recent storm, or a known problem rank higher.
- **Engagement:** anyone who replied or asked a question before ranks higher.
Put the result into three groups: **Contact first** (this week), **Contact next** (next batch), **Later or low fit**.

### 4. Build the 7-day plan
- Day 1: export, clean, and sort.
- Day 2: send the handraiser to the first batch of "Contact first". Keep batches small enough to answer every reply the same day.
- Days 2–4: answer replies one question at a time and book calls or visits.
- Days 4–6: send light bumps to people who did not reply.
- Day 7: send the polite close to remaining non-responders, start the next batch, and count replies, bookings, and jobs won.

### 5. Write the messages (handraiser method)
**Handraiser (first message):** one short text, one easy question, no price, no offer, no link.
```
Hi [First Name], it's [Your Name] with [Company]. Is this the same [First Name] we put together a [job type] estimate for back in [Month]?
```
**If they reply yes:**
```
Great to hear from you! I meant to follow up sooner but didn't want to bother you. Is the [project] still something you're thinking about?
```
**If still interested:**
```
Good to know. What's the main thing you're weighing right now: timing, budget, or picking the right company?
```
**Bumps for no reply:**
```
Day 2–3:  Hi [First Name], just bringing this back up in case it got buried.
Day 5–6:  Hi [First Name], are you still thinking about the [project], or did you put it on hold for now?
Day 9–10: Hi [First Name], I'll stop reaching out after this one. If the [project] comes back up, just reply here and we'll pick it up.
```
**If they went with someone else, or say no:**
```
Thanks for letting me know. I'll take you off our follow-up list. Have a good day!
```
Personalize the job type for each row. Keep every message to one or two lines.

## Output template

```
ESTIMATE FOLLOW-UP LEAK AUDIT
Estimates reviewed: [N]    Removed: [N] (reason)

WHAT'S ON THE TABLE
Open estimates: [N]
Total open estimate value: $[amount]
By age: 0–30 days $[..] | 31–90 days $[..] | 91–365 days $[..] | over 1 year $[..]
Estimated recoverable (only if close rate given): $[amount] at [rate]%

PRIORITY LIST
| Rank | First name | Job type | Estimate date | Amount | Group | Why |
|---|---|---|---|---|---|---|

7-DAY ACTION LIST
| Day | Action | Who | Message to use |
|---|---|---|---|

MESSAGES READY TO SEND (Contact first group)
| First name | Handraiser message |
|---|---|

Flags: [missing data, opt-outs, duplicates]
```

## Rules
- Never invent amounts, dates, or close rates. Use only what is in the list or what the owner provides.
- Only text people who agreed to be contacted, and honor every opt-out immediately. Texting rules vary by state and carrier; remind the owner to confirm theirs.
- Do not send any messages. Prepare them for the owner or office to review and send.
- Keep customer contact details private. Do not repeat phone numbers or emails in summaries unless asked.
