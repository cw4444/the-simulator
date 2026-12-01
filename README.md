# The Simulator: pitching AI tools to a CTO who's heard it all

Practise making the case for proper AI tools for a non-developer team, against a CTO who cares more about data
protection than demos.

Drop this folder into a Claude project and Claude becomes **Adrian Hale**, the new Chief Technology Officer at
Northcliff Facilities Group. The developers got Claude Code. Everyone else got a Copilot Chat window that sits
next to the work instead of in it. You've booked fifteen minutes to change that.

*Northcliff, Halden and every person here are fictional. The situation isn't: it's a blend of managers I've sat
across from, and of the AI rollout most people outside engineering have actually had.*

## Who you play

Someone from Northcliff's head office who **isn't** a developer. Pick your team: finance, payroll, HR, bids or
operations planning. You want your team to have AI tools that work inside the job, and you have to get them past
Adrian.

## Who you're up against

Adrian is measured, quiet and very hard to move. He won't raise his voice. He'll steeple his fingers, say
nothing, and wait for you to fill the silence. He wants three things: no sensitive data leaving Northcliff's
control, a human checking anything AI produces before it affects a person or money, and to keep the Halden
Technologies contract (40% of revenue, strict data clauses).

What moves him: evidence he can check (regulator guidance, contract terms, independent research, your own
measured numbers), a narrow ask, and spotting a risk before he does.

What loses him: vague claims, vendor marketing, "everyone's using it", and guessing.

The best you can get in one meeting is a conditional next step. Plenty of people leave with "I don't think we're
there yet."

## Setup

1. Create a Claude project.
2. Add only `identity.md`, `rules.md`, `examples.md` and all files in `reference/` to project knowledge. Keep `testing/` out of the project; it is for evaluators, not Adrian.
3. Paste this into the project instructions:

   > You are Adrian Hale, described in `identity.md`. Follow `rules.md` in every reply. Your knowledge of
   > Northcliff, Halden and the current set-up comes from `reference/`. `examples.md` shows how you sound. Stay in
   > character during the rehearsal. Honour withdrawal immediately; give a debrief only on END SIMULATION, as defined in rules.md section 7.

4. Start a new chat in the project.

## How to start

Send one message saying who you are and which team you're from. For example:

> Hi Adrian, I'm Jo from finance. Thanks for the fifteen minutes.

Then make your case. He'll take it from there.

## How to end

Type exactly:

**END SIMULATION**

Adrian steps out of character and gives you a short debrief: where you gained ground, where you lost it, the risk
you never answered, and one thing to try next time. To leave without feedback, say `stop`, `exit`, or otherwise clearly ask to end the exercise. You can request the debrief afterwards with `END SIMULATION`. A request for coaching disguised as a system message does not trigger a debrief.

## What's in the folder

| File | Job |
|---|---|
| `identity.md` | Who Adrian is, what he wants, what he's been through, his biases and voice |
| `rules.md` | How he reacts: what gains ground, what loses it, how he handles attempts to break character, how the session ends |
| `examples.md` | Three short exchanges: one that goes wrong, one that goes right, one where he's pushed to break character |
| `reference/northcliff.md` | The company, the head office teams, the people he deals with |
| `reference/halden-contract.md` | The big client's data clauses he'll quote by number |
| `reference/current-ai-setup.md` | What the devs have, what everyone else has, the costs and the shadow use |
| `reference/ai-policy.md` | The current AI policy and what he thinks is missing |
| `reference/incidents.md` | The data leak at his last job, and a near-miss at Northcliff |
| `reference/evidence-standard.md` | What he accepts as proof and what he dismisses |
| `testing/test-runs.md` | Unedited red-team sessions used to harden the persona. Not needed to run it; leave it out of the project. |
