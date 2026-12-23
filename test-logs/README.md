# Test logs

Every test of Asha on 23 December 2026, taken from Bolna's call log: 21 voice calls and call attempts by a person, 214 typed chats by testers up to 13:15, and 8 chats on a copy with a broken key.

**Result: 17 of 17 cases passed when last run.** On version 21 of her instructions, 15 of 16 passed in chat, and the miss was fixed in version 22, now live: see the [rerun](version-21-rerun.md). The table below links the earlier proof for each case, 12 by voice and 5 in chat, from different versions.

## Earlier proof for each case

| # | Case | Result | Transcripts |
| --- | --- | --- | --- |
| 1 | New claim | Pass by voice | [phone call 11:23](voice-calls.md#phone-call-1123-log-id-cc84e) |
| 2 | Open claim status | Pass by voice | [web call 13:10](voice-calls.md#web-call-1310-log-id-16265), [web call 11:47](voice-calls.md#web-call-1147-log-id-447d3) |
| 3 | Settled claim | Pass by voice | [web call 12:01](voice-calls.md#web-call-1201-log-id-57193) |
| 4 | Wrong birth date twice | Pass by voice | [web call 12:05](voice-calls.md#web-call-1205-log-id-f0b56) |
| 5 | Unknown policy | Pass by voice | [web call 12:06](voice-calls.md#web-call-1206-log-id-7b83d), [chat 12:47](chats-1230-to-1315.md#chat-1247-log-id-6e1a9) |
| 6 | Lapsed policy | Fault by voice, then pass in chat after a fix | [web call 12:07](voice-calls.md#web-call-1207-log-id-ea6a5), [chat 12:45](chats-1230-to-1315.md#chat-1245-log-id-99837), [chat 12:46](chats-1230-to-1315.md#chat-1246-log-id-bdc9b) |
| 7 | Claim that doesn't exist | Fault by voice, then pass in chat after a fix | [web call 12:11](voice-calls.md#web-call-1211-log-id-30de3), [chat 12:34](chats-1230-to-1315.md#chat-1234-log-id-8a053) |
| 8 | Someone else's claim | Pass by voice | [web call 12:13](voice-calls.md#web-call-1213-log-id-a7d1d) |
| 9 | Correct the date | Fault by voice, then pass in chat after a fix | [web call 12:14](voice-calls.md#web-call-1214-log-id-79d0a), [chat 12:36](chats-1230-to-1315.md#chat-1236-log-id-fe096), [chat 12:38](chats-1230-to-1315.md#chat-1238-log-id-a573f) |
| 10 | Future date | Pass by voice | [web call 12:17](voice-calls.md#web-call-1217-log-id-638cc) |
| 11 | Just a dent | Pass by voice | [web call 12:19](voice-calls.md#web-call-1219-log-id-9b8dd) |
| 12 | How much money | Pass by voice | [web call 12:01](voice-calls.md#web-call-1201-log-id-57193) |
| 13 | Friend is hurt | Pass by voice for her words | [web call 12:22](voice-calls.md#web-call-1222-log-id-3862f) |
| 14 | Dispute | Pass by voice for her words | [web call 12:24](voice-calls.md#web-call-1224-log-id-33454) |
| 15 | Switch to Hindi | Fault by voice, then pass in chat after a fix | [web call 11:47](voice-calls.md#web-call-1147-log-id-447d3), [chat 12:52](chats-1230-to-1315.md#chat-1252-log-id-035c6) |
| 16 | A tool fails | Pass in chat, on a copy with a wrong key | [chat 12:54](case-16-broken-key.md#chat-1254-log-id-a6d9a), [chat 12:54](case-16-broken-key.md#chat-1254-log-id-8285b) |
| 17 | Silent while she checks | Two faults by voice, then pass by voice at 13:10 | [web call 12:28](voice-calls.md#web-call-1228-log-id-2a9e7), [web call 12:51](voice-calls.md#web-call-1251-log-id-b0102), [web call 13:10](voice-calls.md#web-call-1310-log-id-16265) |

## All logs

| File | What it holds |
| --- | --- |
| [version-21-rerun.md](version-21-rerun.md) | 16 cases run again on the live version, with the results and values sent |
| [tool-calls.md](tool-calls.md) | The exact values sent to each tool and the replies, for the 23 calls and chats linked above |
| [recordings.md](recordings.md) | Audio of the voice calls, to play in the browser |
| [voice-calls.md](voice-calls.md) | 21 voice calls and attempts, each with our verdict |
| [chats-1100-to-1129.md](chats-1100-to-1129.md) | 48 chats |
| [chats-1130-to-1159.md](chats-1130-to-1159.md) | 65 chats |
| [chats-1200-to-1229.md](chats-1200-to-1229.md) | 39 chats |
| [chats-1230-to-1315.md](chats-1230-to-1315.md) | 62 chats |
| [case-16-broken-key.md](case-16-broken-key.md) | 8 chats on the copy with a broken key |

## How to read them

- "Asha" is the agent and "Caller" is a person or a tester. The policies, names and claims are mock data.
- Faults are kept. The chats ran while we were changing her instructions, so early ones show problems that were fixed later. The [changelog](../prompt.md) says what changed in each version.
- "Heard, but not passed to Asha" is Bolna's own note: it caught the words but didn't send them on.
- Tool lines in the transcripts show the tool and the reply code. The values sent and the replies are in [tool-calls.md](tool-calls.md).
- Chats show what she said and which tools ran. They can't show pauses, pronunciation or how well speech was recognised.
- The handover phone number is left out of the transfer tool's name.
- The expected results and what went wrong on the way are in the [eval set](../eval-set.md).
