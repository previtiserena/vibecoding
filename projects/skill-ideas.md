# Skill ideas

Ideas for things to build in Claude — split into automations (handle silently, would not 10x my life if 10x better) and coaching tools (would 10x my career or life if 10x better; sharpen me rather than do the work).

Generated 2026-06-02 from a sweep of CLAUDE.md, reminders, daily notes, year goals, team/manager profiles, employer context, and the email style guide.

---

## Automations — handle silently, don't make me think

### 1. Personal admin nag loop ⭐ *top pick — in setup*
Chase items that have been sitting on reminders.md for weeks (delivery pass, etc.) until they're done. Push notification at a moment I'll actually act — lunch (12:30) or commute home (17:45). One-tap "done / snooze / blocked / drop". Auto-prompt "decide to drop it" at 6 weeks rather than nag again.

**Pulls from:** [reminders.md](../reminders.md), calendar (find a free 15-min gap), [email-style-guide.md](../email-style-guide.md) (auto-draft the cancellation/booking emails in my voice), iCloud Drive + an Apple Shortcut for the push.

### 2. Gmail triage + voice-matched drafts
Sweep personal Gmail every morning. Surface what needs a response in a numbered list, pre-draft each reply in my register (Hello / pleasantry / soft ask / Thank you), flag delays I should pre-apologise for. I just edit and send.

**Pulls from:** Gmail, [email-style-guide.md](../email-style-guide.md), [reminders.md](../reminders.md) (so replies that imply a follow-up land in the right category).

### 3. Calendar guardrails + hybrid compliance tracker
Auto-protect focus blocks, prevent back-to-back meeting walls, quietly track the 60% in-office quota across the quarter — warn me a fortnight before I'd fall under. Prefix all auto-created blocks with 🪄.

**Pulls from:** Google Calendar, [me/employer.md](../me/employer.md) (60% rule, hours), CLAUDE.md (🪄 convention).

### 4. Fully-automated evening wrap-up
Run the "wrap up my day" routine on a schedule at ~18:00 instead of waiting for me to ask. Daily note updated, reminders.md reconciled, inbox summarised, draft replies sat ready. I open the daily note; it's done.

**Pulls from:** CLAUDE.md (wrap-up spec already exists), calendar, Gmail, today's daily-note log, [reminders.md](../reminders.md).

### 5. Meeting capture → "visible agreements" with Syrine
After a meeting with Syrine (or any cross-functional), turn a transcript or brain-dump into a one-paragraph "what we agreed" summary, draft a Slack message to send her, and log the decision in [team/syrine.md](../team/syrine.md). Directly serves the Flex-style misalignment risk flagged in her profile.

**Pulls from:** [team/syrine.md](../team/syrine.md) (the "make agreements visible" play), [email-style-guide.md](../email-style-guide.md), daily note.

---

## Coaching tools — sharpen me, don't do the work

### 1. "Crisp, not warm" pre-send critic
Before I send anything written to Lucy or above, run it through a critic that flags hedges, apologies, surveys-without-a-call, "I just wanted to flag", "I hope this makes sense". Returns the original with red-pen marks and **one** suggested rewrite — not a finished draft. I rewrite. Directly trains goal #4 (storytelling).

**Pulls from:** [my-manager/lucy-turner.md](../my-manager/lucy-turner.md), [email-style-guide.md](../email-style-guide.md), [weekly-update-lucy](~/.claude/skills/weekly-update-lucy/SKILL.md) skill rules.

### 2. Senior PM promo case ledger ⭐ *top pick — in setup*
After any meaningful decision, prompt me for three things: the bet, the £/NTS sizing, the outcome. Files them into a promo evidence ledger organised against the Trainline Senior PM rubric. At quarter-end, shows me where the case is thin so I can go fill those gaps deliberately. Compounds across the year.

**Pulls from:** daily-notes/, [projects/top-project.md](top-project.md), [me/year-goals.md](../me/year-goals.md), weekly updates to Lucy, Senior PM rubric (TBC), [my-manager/lucy-turner.md](../my-manager/lucy-turner.md).

**Promo context captured 2026-06-02:**
- Cycle: every 6 months
- Artefacts: self-assessment + a doc Lucy writes about me
- Sign-off chain: Lucy + Product Director
- Default capture cadence (mine, pending confirm): evening wrap + Friday "what calls did I make?" sweep that feeds straight into the weekly update to Lucy
- Still open: the actual rubric, populated top-project.md, any prior written feedback

### 3. "Lead with the call" daily drill
5-minute morning rep. Picks one real situation from this week (from daily notes or a brain dump) and asks me to write the recommendation in three sentences: *I recommend X. The size of the prize is Y. What would change my mind is Z.* If I write a survey ("the options are…") it rejects and asks again. The single biggest behaviour change flagged in Lucy's profile.

**Pulls from:** today's daily note, [projects/top-project.md](top-project.md), [my-manager/lucy-turner.md](../my-manager/lucy-turner.md) ("authored, not aggregated").

### 4. Agentic Search thought-partner
Weekly 20-minute back-and-forth. Pushes back on my thinking about how AI-assistant Search behaviour differs from human Search — the unit of intent, the new funnel, supply-side implications. It doesn't summarise; it challenges. Captures the sharpest point I made each session so I can bring it into a 1:1 with Lucy. This is the conversation she wants to have with someone.

**Pulls from:** [my-manager/lucy-turner.md](../my-manager/lucy-turner.md) (Agentic Search bet, ChatGPT App launch), [projects/top-project.md](top-project.md), open-web research on current agentic-Search developments.

### 5. Search tech depth tutor (Syrine-fed)
Each week, takes whatever Syrine has walked me through (logged in [team/syrine.md](../team/syrine.md) under informal tech teach-ins) plus what I've read independently, and turns it into a one-page mental model + 5 quiz questions an engineer might ask me in a sprint review. Tests me; tells me where I'm shallow. Directly serves goal #3 and doubles as Syrine confidence-building.

**Pulls from:** [team/syrine.md](../team/syrine.md), Search learning notes, [me/year-goals.md](../me/year-goals.md) (#3).

---

## Honest constraint
Most automations (Gmail triage, calendar guardrails, evening wrap) lean hardest when they can see work email and work calendar. Work won't allow Claude install on the work machine. All five coaching tools work today on this personal laptop — they only need my notes and brain-dumps as input, which is part of why they're the more leveraged starting place.

_Last updated: 2026-06-02_
