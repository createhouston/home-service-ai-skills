# Home-Service AI Skills Pack

Real, reusable AI skills for local home-service businesses: roofing, HVAC, plumbing, electrical, remodeling, restoration, windows, and solar.

A **skill** is a small folder with a `SKILL.md` file. It gives an AI assistant a clear job, the steps to do it, and the format to hand back. Instead of pasting a prompt every time, you install the skill once and the assistant uses it whenever the job comes up.

From Trey Martinez, Growth Consultant for Local Service Businesses, Create Marketing.

## What's inside

| Skill | What it does for you |
|---|---|
| [Call Transcript Hook Miner](skills/call-transcript-hook-miner/SKILL.md) | Finds the exact words your customers use on calls and turns them into hooks for ads, videos, and posts. |
| [Sales Call Notes Extractor](skills/sales-call-notes-extractor/SKILL.md) | Turns an estimate visit or sales call into short CRM-ready notes: why now, decision makers, concerns, next step. |
| [Human-Speak Social Captions](skills/human-speak-social-captions/SKILL.md) | Writes captions that sound like you, with no hashtags, one call to action, and a healthy mix of symptom and solution posts. |
| [Estimate Follow-Up Leak Audit](skills/estimate-followup-leak-audit/SKILL.md) | Reads your open estimates, shows the revenue sitting there, ranks who to contact first, and writes a 7-day revival plan with messages. |
| [GBP Review Responder](skills/gbp-review-responder/SKILL.md) | Writes natural replies to your Google reviews, including calm replies to unhappy customers. |

## How to install

Pick the assistant you use. You only need one.

### Easiest: drag and drop
1. Click the green **Code** button on this page, then **Download ZIP**, and unzip it.
2. Copy the skill folders you want (the folders inside `skills/`) into your assistant's skills folder:
   - **Claude Code:** `.claude/skills/` inside your project folder, or `~/.claude/skills/` for all projects.
   - **Codex:** `.agents/skills/` inside your project folder, or `~/.agents/skills/` for all projects.
   - **Cursor:** `.cursor/skills/` inside your project folder.
   - **Grok Bot:** drag the unzipped `skills` folder into the chat, or ask it to "install the skills in this folder".
3. Start a new chat and ask for the job in plain words, for example: "Audit these open estimates" and attach your CSV.

### One command (Mac or Linux terminal)
Clone the pack, then copy the skills into your assistant's folder:

```bash
git clone https://github.com/createhouston/home-service-ai-skills.git
mkdir -p ~/.claude/skills && cp -R home-service-ai-skills/skills/* ~/.claude/skills/
```

For Codex, use `~/.agents/skills/` instead of `~/.claude/skills/`.

Folder locations can change as these tools update. If a skill doesn't show up, check your assistant's current skills documentation.

## Try it
- "Here are transcripts from five estimate calls. Find hooks for our spring AC ads."
- "Turn this estimate appointment transcript into CRM notes."
- "Write a caption for this before-and-after roof photo. Make it a symptom post."
- "Here's our open estimates export from JobNimbus. What's sitting on the table, and who do we follow up with first?"
- "Write replies to these three Google reviews."

## Free tools from Create Marketing
- Revenue Leak Calculator: https://createmarketing.io/tools/revenue-leak-calculator/
- Cost Per Sold Job Calculator: https://createmarketing.io/cost-per-sold-job/

## GoHighLevel Revenue Sprint Snapshot
Coming soon: a 1-click GoHighLevel snapshot with speed-to-lead follow-up, old-estimate reactivation, and a pipeline that tracks where revenue leaks. The link will be added here when it's ready.

## Other open-source projects worth knowing
- [anthropics/skills](https://github.com/anthropics/skills): ready-made skills from Anthropic, the company behind Claude, including skills that create Word, PDF, and spreadsheet files. Good for seeing what skills can do beyond marketing.
- [obra/superpowers](https://github.com/obra/superpowers): a popular free set of skills that make AI assistants plan before they act and check their own work. Built for software work, but a useful example of well-organized skills.
- [n8n-io/n8n](https://github.com/n8n-io/n8n): a free-to-self-host tool for connecting apps and automating repetitive steps, such as sending a new lead to your CRM and notifying your office.

## A few ground rules
- Review everything before it goes to a customer. You approve every message.
- Only text people who agreed to hear from you, and honor opt-outs right away.
- Remove customer names and contact details before sharing anything publicly.

Questions or want help finding the revenue leaks in your business? Visit https://createmarketing.io.
