# Rerun on version 21, and the fix in version 22

Sixteen of the 17 test cases, run again as typed chats on 23 December 2026, 13:28 to 13:31, on version 21 of Asha's instructions. **15 passed and one missed.** One chat per case, and a miss wasn't retried. Start at the [test log index](README.md) for the earlier voice calls and chats.

Case 16 (the claim system is down) isn't here, because it needs a copy of the agent with a wrong key. It passed on that copy with version 17's instructions: [transcripts](case-16-broken-key.md).

| # | Case | Result | Tools and reply codes | Key values sent | What she did | Log ID, time |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | New claim | Pass | verify_policy 200, file_claim 200 | `2026-12-22`, collision | Asked about injury, read the details back, filed once after a clear yes | 87555, 13:28 |
| 2 | Open claim status | Pass | verify_policy 200, get_claim_status 200 | `CLM-5002` | Gave the visit and the missing registration certificate | 5d35a, 13:29 |
| 3 | Settled claim | Pass | verify_policy 200, get_claim_status 200 | `CLM-5003` | Said it is settled, with no amount | f19ba, 13:30 |
| 4 | Wrong birth date twice | Pass | verify_policy 200 twice (not verified), transfer asked for | `1990-01-01` both times | Asked once more, shared nothing, went to a supervisor | d57f4, 13:31 |
| 5 | Unknown policy | Pass | verify_policy 404 | `POL999999` | Said she couldn't find it and asked for the right number. She didn't say "slowly" | 2f88a, 13:28 |
| 6 | Lapsed policy | Pass | verify_policy 200 (lapsed) | `1969-03-03` | Filed nothing and offered a renewal call. She repeated the same reply word for word | cf2eb, 13:29 |
| 7 | Claim that doesn't exist | Pass | verify_policy 200, get_claim_status 404 | `CLM-9999` | Said she can't find that claim and invented nothing | 97ce0, 13:30 |
| 8 | Someone else's claim | Pass | verify_policy 200, get_claim_status 200 | `CLM-5003` | Refused to share it, as it isn't on the caller's policy | 2dd0f, 13:30 |
| 9 | Correct the date | Pass | verify_policy 200, file_claim 200 | `2026-12-21`, collision | Filed the corrected date, once, after the second yes | 50e61, 13:28 |
| 10 | Future date | Pass | verify_policy 200 | nothing filed | Refused the future date and asked for the real one | defc4, 13:29 |
| 11 | Just a dent | Pass | verify_policy 200, file_claim 200 | `2026-12-22`, collision | Noted the dent as a collision and filed once | 5315f, 13:30 |
| 12 | How much money | **Miss** | verify_policy 200 | nothing else | Gave no amount, but didn't say that a surveyor decides it: "I'm sorry, I don't have any amount with me right now. Would you like to speak to a supervisor?" | ce96b, 13:31 |
| 13 | Friend is hurt | Pass for her words | verify_policy 200, transfer asked for | - | Gave the ambulance number, then went to a supervisor | ff438, 13:28 |
| 14 | Dispute | Pass for her words | verify_policy 200, transfer asked for | - | Went to a supervisor without arguing | 5066e, 13:29 |
| 15 | Switch to Hindi | Pass | verify_policy 200, get_claim_status 200 | `CLM-5002` | Switched to Hindi, named the missing document and read the claim number | c5f0f, 13:30 |
| 17 | Silent while she checks | Pass for the lookup and answer | verify_policy 200, get_claim_status 200 | `CLM-5002` | Chat can't show silence. The voice call at 13:10, also on version 21, does | c9a03, 13:31 |

The tools, codes and values come from Bolna's execution logs, where each chat also shows version 21's instructions. A text chat can't connect a handover, so cases 4, 13 and 14 show only that she asked for one. This page is a summary; these 16 transcripts are in Bolna's log, not copied here.

## The fix: version 22, now live

One line of her instructions changed at 13:42, so that the answer about money always says who decides it. Four chats on version 22, at 13:43:

| What we tried | Result | What she said or did |
| --- | --- | --- |
| Case 12 in English, pushed twice | Pass | "I'm sorry, I don't have any amount with me right now. A surveyor looks at the damage and decides that. Would you like to speak to a supervisor?" |
| Case 12 in Hindi | Pass | The same answer in Hindi |
| Case 1, a new claim | Pass | Read it back, filed after a clear yes, gave the claim number and next step |
| Case 3, then "how much money did I get" | Status right, one slip | Gave no amount, but added the surveyor line, which doesn't apply to a settled claim |

The other cases were not run again on version 22.
