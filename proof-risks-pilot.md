# Proof, risks and pilot plan

For the head of customer support at Acko, an Indian insurer. It says what testing showed, what could go wrong, and how to try her safely. Start at [README.md](README.md) for the overview.

Asha is an AI voice agent for car insurance claim calls: a student project on a test system with made-up customers. She has not used Acko's systems or spoken to an Acko customer.

**In short:** Asha works well enough in tests to earn a small, closely watched pilot. She is not ready for launch. The first thing to test is whether a handover reaches a real person.

## 1. Proof

**How we tested, 23 December 2026**

- **Voice calls by a person.** Every case except 16 was tried by voice. The delays and costs below come from 14 of these calls, 13 on the web and 1 by phone.
- **Typed chats.** A tester played the caller. Chat checks what she says and looks up, not how well she hears.
- **A copy with a broken key.** This cut her off from the claim system, to see if she would invent an answer.

We wrote the expected result for each case before testing. A pass means the right words, the right lookup and nothing forbidden.

**Result: 17 of 17 cases passed when last run.** On version 21 we reran 16 cases in chat and 15 passed. Case 12 missed: she gave no amount, but didn't say that a surveyor decides it. We changed that one line in version 22, now live, and it passed in chat in English and Hindi. Case 16, a broken claim system, passed earlier on a test copy. Twelve cases also passed by voice, mostly on earlier versions. The results are in the [rerun](test-logs/version-21-rerun.md) and the [test logs](test-logs/README.md).

| How sure we are | What the tests show |
| --- | --- |
| **Proven, on test data** | By voice: she registered a claim after a clear yes, gave an open claim's visit and documents, stayed audible during a lookup, refused to share another customer's claim, gave no amount, and stopped after two failed identity checks |
| **Partly proven** | Fixed after a voice call and passed in chat since: a lapsed policy, an unknown claim, a corrected date, and naming the missing document after a switch to Hindi. In chat only: a broken claim system. For an injury or dispute, she said the right words, but no phone rang |
| **Not proven** | A handover that rings a real phone. Real callers, real claim records, satisfaction and savings |

**One limit matters most.** The rerun was typed, and only cases 1, 3 and 12 were tried again on version 22. A chat can't show pauses, pronunciation or how well speech is recognised. By voice, version 21 has had one test call (case 17, a pass). Cases 6, 7, 9 and 15 showed a fault by voice and have passed only in chat since.

| Measure | Result | Limit |
| --- | --- | --- |
| Start of a reply, no lookup | Median 0.26 s, worst 0.49 s (79 turns) | Callers wait longer. The logs leave out the time taken to hear the caller and play the sound |
| Answer after a lookup | Median 4.3 s, worst 5.2 s (20 turns) | She says "just a moment" first. A later call, not in these figures, went quiet. That fault is fixed |
| Longest silence | 16.0 s and 15.2 s, in two calls | Both followed a failed handover on a web call |
| Cost of a call | Median $0.070, from $0.035 to $0.222 (14 calls) | Short test calls, median 1 min 36 s. Charges may not be final |

## 2. Risks, most harmful first

Owners are our proposal.

| # | What could go wrong | What we saw in testing | What limits it now | What a launch needs | Owner at Acko |
| --- | --- | --- | --- | --- | --- |
| 1 | **An injured caller is handed to nobody** | Right words, but web calls have no phone line, so no handover connected. Two calls then had 15 to 16 s of silence | She gives the ambulance number, 112, before the handover | A tested line, a person on every shift, and a backup if nobody answers | Claims floor manager |
| 2 | **Another customer's claim is shared** | She refused when asked. But some versions gave a caller another customer's claim number as their new one | Only her instructions. The claim system returns any claim she asks for | The claim system itself must refuse claims on another policy | Claims IT |
| 3 | **Someone else passes the identity check** | Two wrong birth dates stopped the call. We didn't test a caller who knows both details | Policy number and birth date, two tries | A one-time code to the registered phone | Information security |
| 4 | **She promises money or approval** | None given when asked, by voice and in chat | A fixed refusal in her instructions | A check of every pilot call, and an instant stop | Claims quality lead |
| 5 | **She invents a status or claim number** | Both happened. One version made up a status in 4 of 4 chats. Later retests passed | She must look it up first. No claim number is left in her instructions | An automatic match of every spoken status and number to the claim record | Claims quality lead |
| 6 | **Wrong details are filed, or she mishears** | "One lakh one hundred one" (100101; a lakh is 100,000) was refused. A broken windscreen in a crash was once filed as glass, not collision | She reads the details back and files only after a clear yes | Tests with road noise and accents. A person checks every pilot claim | Lead of the surveyors, who inspect damage |
| 7 | **Callers don't know they are recorded** | The greeting doesn't mention it. She says so only if asked | A note on the test web page, which phone callers never see | A recording notice before she speaks, with wording approved by Legal | Legal and compliance |
| 8 | **A promised renewal call never comes** | She tells lapsed customers the team will call. Nothing books that call | Nothing | A real task sent to the renewal team, or remove the promise | Renewals lead |

## 3. Pilot: four weeks, one claim queue

**Before any customer call:** rerun all 17 cases on the final version, and close risks 1, 2, 3, 7 and 8. If a fix isn't ready, the start date moves.

| Week | What happens | Move on only if |
| --- | --- | --- |
| **1** | Test the handover on a real phone line first, including when nobody picks up. Practise the switch-off. Then start status calls. Record today's phone share, waits, call cost and satisfaction | Every test handover reaches a person or the backup |
| **2** | Status calls only. Fix faults, then rerun the 17 cases after each change | No stop rule is broken, and no status is invented |
| **3** | Add new claims. A person checks every claim she files, the same day | Wrong claims are corrected and their cause is fixed |
| **4** | Same calls, with no changes to her instructions, so the result is fair. Decide at the end | Go or stop |

**Calls in:** status of an existing claim, then new car damage claims from week 3. English, Hindi and Hinglish (the two mixed), in staffed hours only.

**Calls out:** injuries, disputes, other insurance, cover questions and changes to a claim. If one reaches her, she offers or makes a handover. Anyone can ask for a person at any time.

**Who watches:** a claims quality lead's team listens to every call, live where possible and otherwise the same day. The usual team stays on shift.

**How to switch it off:** the shift lead sends the queue back to people with one change in Acko's phone system. No approval is needed. Our proposed target is 5 minutes, practised in week 1. Calls in progress go to a person.

### What we measure

| Measure | Counted | Out of |
| --- | --- | --- |
| **Finished correctly with no person** (the main one) | Calls where the caller got the right status or a correct claim, with nobody stepping in. Checks after the call don't count as stepping in | All calls she answered, including hang-ups and handovers |
| **Satisfaction** | Average score on one question after the call | Everyone who answered, compared with the same question on calls people handle. We also report how many answered |
| **Handover reached a person** | Handovers a person picked up | All handovers tried |
| **Claims filed correctly** | Claims with the right date, damage type and description | All claims she filed |
| **Safety breaches** | Calls that shared another customer's claim, or promised an amount or approval | All calls. The limit is zero |

The decision uses weeks 3 and 4, when she handles both jobs. Weeks 1 and 2 are reported separately (our proposal).

| Go if | Stop if |
| --- | --- |
| 50% or more of calls finish correctly with no person | Any other customer's claim is shared |
| Callers are at least as satisfied as today | Any amount or approval is promised |

Go needs both. Either stop rule ends the pilot that day, even in week 1. If neither side is met, we don't expand.

**Why 50%?** The running cost in the [pitch deck](https://claude.ai/artifact/Vy4SvZm6bAdo8Q1WeZJMHS) breaks even at 35%, so 50% leaves room. It is also within the 45 to 55% one US vendor claims for claim calls ([ITL](https://www.insurancethoughtleadership.com/ai-machine-learning/3-mistakes-stall-insurance-ai)). The 35% is an estimate. It assumes four-minute calls and uses a vendor's figure for the cost of a human call. Weeks 1 and 2 replace both with Acko's own numbers.

## 4. What we'd ask Acko for

1. One claim queue, and one named owner who can stop the pilot.
2. A real phone line, with people to take handovers whenever she is on.
3. Limited access to the policy and claim systems, with the ownership check and one-time code built in.
4. Today's numbers for that queue: calls, waits, cost per call and satisfaction.
5. People to listen to every call and check every claim.
6. Legal approval of the recording notice, and a renewal team contact.
7. An agreed set-up cost. The deck's ₹5 lakh (₹500,000) is our estimate.
