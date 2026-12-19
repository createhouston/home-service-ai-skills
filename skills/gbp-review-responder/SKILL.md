---
name: gbp-review-responder
description: Write natural, owner-voice replies to Google Business Profile reviews for a local home-service business (roofing, HVAC, plumbing, electrical, remodeling, restoration, windows, solar), covering 5-star reviews and 1–3 star reviews, with local detail worked in naturally and no robotic or defensive tone. Use when someone pastes one or more Google reviews and asks for replies, responses, or review management help.
---

# GBP Review Responder

Review replies are read by the next customer, not just the reviewer. This skill writes replies that sound like the owner, thank happy customers specifically, and handle unhappy customers calmly, while naturally mentioning the service and area when it fits.

## When to use it
- Replying to new Google reviews.
- Catching up on a backlog of unanswered reviews.
- Rewriting replies that sound generic, copied, or defensive.

## What you need
- The review text and star rating.
- The reviewer's display name, if shown.
- Your business name, trade, and main service area or neighborhoods.
- Optional: what actually happened, if the review is negative and you know the job.

## Steps

### 1. Sort the review
- **5 stars / positive:** thank them, mention one specific detail from their review, invite them back.
- **4 stars:** thank them, acknowledge the specific suggestion or small issue.
- **1–3 stars / negative:** thank them for the feedback, acknowledge the specific problem, apologize for their experience without arguing, and move the conversation offline.

### 2. Write like the owner
- Use the reviewer's first name if it looks like a real name.
- Mention one specific thing they said (the technician, the speed, the cleanup, the repair).
- Keep it short: 2 to 4 sentences for positive reviews, 3 to 5 for negative ones.
- Use plain words and contractions.

### 3. Add local detail naturally
If it fits, mention the service and city or neighborhood once, in a natural way: "Glad we could get your AC running again before the Houston heat set in." Never stuff keywords or repeat the city and service.

### 4. Handle negative reviews carefully
- Do not argue, blame the customer, or share private job details.
- Do not admit legal fault. Acknowledge their experience instead.
- Offer a direct contact: a phone number or email the owner approves.
- If the review looks fake or is about a different business, write a calm reply asking them to contact you so you can look into it, and flag it for the owner.

### 5. Check before handing over
- Does it sound like a person?
- Is it specific to this review?
- Any canned phrases? Remove "We value your feedback", "Your satisfaction is our top priority", "We apologize for any inconvenience" unless the owner really talks that way.
- Any hashtags or emojis the owner doesn't use? Remove them.

## Output template

```
Review: [stars] by [name]
Reply:
[reply text]

Owner check: [anything to confirm, such as job facts or the contact details to offer]
```

## Examples

**5-star review:** "Luis was on time, explained everything, and cleaned up after replacing our water heater."
```
Thanks, Megan! Glad Luis got your water heater replaced on time and left everything clean. We appreciate you trusting us with your home, and we're here whenever you need us.
```

**2-star review:** "Took three calls to get someone out and nobody followed up after the estimate."
```
Hi Daniel, thank you for telling us this. Waiting on calls and not hearing back after an estimate isn't the experience we want for anyone. We'd like to learn what happened and make it right. Please call us at [phone] and ask for [owner name].
```

## Rules
- Never invent details about the job, the technician, or what happened.
- Never offer refunds, discounts, or compensation unless the owner says to.
- Do not post replies. Hand them to the owner for approval.
