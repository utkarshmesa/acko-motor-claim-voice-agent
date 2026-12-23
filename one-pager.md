# One-pager: Asha, a voice agent for Acko's motor claim line

A one-page summary of the project. Start at [README.md](README.md) for how to try her and what each file holds.

Mesa School, MRS #4 (a course assignment), Section B. Utkarsh Bijraniya, 23 December 2026. A student project on a mock claim system with made-up customers, not affiliated with Acko, an Indian insurer.

**What she does.** A policy holder calls after an accident. Asha checks the policy number and date of birth, then registers a claim or gives a claim's status, in English, Hindi or Hinglish (the two mixed). Injury, a dispute or two failed checks go straight to a supervisor.

**Try her:** https://utkarshmesa.github.io/acko-motor-claim-voice-agent/ (17 test cases are listed beside the call button)

**Hear a real test call:** [1 min 13 s, claim status](https://utkarshmesa.github.io/acko-motor-claim-voice-agent/recordings/claim-status-call-1310.mp3)

| Item | Where |
| --- | --- |
| Agent ID | `8ceaf357-342f-4c25-98aa-8891d0f5244b` |
| Her instructions (the prompt), version 21 | [prompt.md](prompt.md) |
| The three tools she uses | [tools/](tools/README.md) |
| Test cases and results | [eval-set.md](eval-set.md) |
| Full test logs, calls and chats | [test-logs/](test-logs/README.md) |
| Proof, risks and pilot plan | [proof-risks-pilot.md](proof-risks-pilot.md) |
| Pitch deck | https://claude.ai/artifact/Vy4SvZm6bAdo8Q1WeZJMHS |

## Results

| Measure | Result, 23 December 2026 |
| --- | --- |
| Test cases | 16 of 17 passed when last run. On the live version, 21: 15 of 16, in chat. The miss: asked how much money, she gave no amount but didn't say that a surveyor decides it. See the [test logs](test-logs/README.md) |
| Start of a reply | Median 0.26 s, worst 0.49 s, over 79 turns without a lookup |
| Answer that needs a lookup | Median 4.3 s, worst 5.2 s, over 20 turns. She says "just a moment" at 0.23 s |
| Cost of a call | Median $0.070, lowest $0.035, highest $0.222 |
| Length of a call | Median 1 min 36 s |

The delays are from Bolna's logs, from the AI request to the first voice. They leave out speech recognition and playback, so callers wait longer than this. Two calls went silent for 15 to 16 seconds, both after a handover failed because a web call has no phone line.

## What broke, and what we changed

| What happened | Why | Fix |
| --- | --- | --- |
| She made up a claim's status in 4 of 4 chats | She answered without looking it up | She must call the status tool before saying anything |
| She gave a caller another customer's claim number as their new one, in at least three chats | That number was an example in our own prompt | No claim number anywhere in the prompt or tools |
| A caller hung up angry after hearing their policy number three times | Our read-back rule demanded it every time | Confirm it once, then never say it again |
| "One lakh one hundred one" (policy number 100101; a lakh is 100,000) was refused | She was counting six digits, and miscounting | She reads back what she heard, and the caller confirms |
| She said the RC copy (the car's registration certificate) could go to the surveyor (who inspects the damage), which no record says | She was guessing | A closed list of what she knows. For the rest: "I don't have that information" |

## Business case

Acko had 170,367 motor claims in FY26 (April 2025 to March 2026), about 467 a day ([filing](https://acko-cms.ackoassets.com/Public_Disclosure_Q4_2025_26_d11ebbad81.pdf), p.45). A call with Asha cost a median of $0.07 today (14 voice calls, about $0.05 a minute; Bolna may still adjust the charges). How many of those claims start with a phone call isn't public, so the pilot should measure that first.

## Pilot

Four weeks on one claim queue. Go if 50% or more of calls finish correctly with no person, and callers are at least as satisfied as today. Stop if another customer's claim is shared, or any amount or approval is promised. Before it starts, test the handover on a real phone line. The full plan is in [proof-risks-pilot.md](proof-risks-pilot.md).

## Not proven yet

- A handover that rings a real phone. A web call has no phone line, so there she says the line and the call ends.
- The mock API saves nothing, so a claim filed in a call can't be looked up later.
- Only the prompt stops her sharing another customer's claim. In production the API should block it.
