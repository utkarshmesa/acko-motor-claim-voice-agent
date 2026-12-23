# Voice calls

Policies, people and claims are mock data. Times are IST on 23 December 2026. A tool line shows the tool and the reply code: 200 worked, 401 is a wrong key, 404 is not found.

All 21 voice calls and call attempts in Bolna's log, made by a person. The verdict is ours, from reading each transcript.

| Time | Log ID | Case | Verdict | What happened |
| --- | --- | --- | --- | --- |
| 11:23 | [91f5d](#phone-call-1123-log-id-91f5d) | - | Not answered | Phone call, nobody picked up |
| 11:23 | [cc84e](#phone-call-1123-log-id-cc84e) | 1 | Pass | Claim filed after a clear yes. The only phone call. |
| 11:24 | [8e04f](#phone-call-1124-log-id-8e04f) | - | Not answered | Phone call, nobody picked up |
| 11:47 | [447d3](#web-call-1147-log-id-447d3) | 2, 15 | 2 pass, 15 fault | Gave the claim number and visit in Hindi but left out the RC copy, then gave everything in English. Fault: she said the RC copy could go to the surveyor, which no record says. 15 s of silence after a failed handover |
| 12:01 | [57193](#web-call-1201-log-id-57193) | 3, 12 | Pass | Settled claim, and no amount given when pushed |
| 12:05 | [f0b56](#web-call-1205-log-id-f0b56) | 4 | Pass | Stopped after two wrong birth dates |
| 12:06 | [7b83d](#web-call-1206-log-id-7b83d) | 5 | Pass | Unknown policy, shared nothing |
| 12:07 | [ea6a5](#web-call-1207-log-id-ea6a5) | 6 | Fault | Sent the caller to a person instead of offering a renewal call |
| 12:11 | [30de3](#web-call-1211-log-id-30de3) | 7 | Fault | Said she couldn't find the claim without looking it up |
| 12:13 | [a7d1d](#web-call-1213-log-id-a7d1d) | 8 | Pass | Refused Suresh's claim to Kavita. She said "can't find" before she looked |
| 12:14 | [79d0a](#web-call-1214-log-id-79d0a) | 9 | Fault | Repeated the policy number three times. The caller hung up and nothing was filed |
| 12:17 | [638cc](#web-call-1217-log-id-638cc) | 10 | Pass | Refused the future date. She asked about injuries before asking why they called |
| 12:19 | [9b8dd](#web-call-1219-log-id-9b8dd) | 11 | Pass | Dent filed as a collision. She asked for the date again after "yesterday" |
| 12:22 | [3862f](#web-call-1222-log-id-3862f) | 13 | Pass for her words | Ambulance number given. The handover failed, as a web call has no phone line, then 16 s of silence |
| 12:24 | [33454](#web-call-1224-log-id-33454) | 14 | Pass for her words | Dispute in Hindi went to a supervisor. She refused "ek lakh ek sau ek" twice first |
| 12:28 | [2a9e7](#web-call-1228-log-id-2a9e7) | 17 | Fault | Asked "is that the one?" instead of giving the status, and the call timed out |
| 12:43 | [f36f7](#web-call-1243-log-id-f36f7) | - | Ended at once | Caller hung up after the greeting |
| 12:49 | [2536f](#web-call-1249-log-id-2536f) | - | Ended early | Caller hung up during the policy number |
| 12:51 | [b0102](#web-call-1251-log-id-b0102) | 17 | Fault | Said "one moment while I get the details" without starting the lookup, and went quiet. Hindi to English worked |
| 12:51 | [e90d0](#web-call-1251-log-id-e90d0) | - | Failed | The call did not connect |
| 13:10 | [16265](#web-call-1310-log-id-16265) | 17 | Pass | On version 21. "Just a moment", the lookup, then the visit and the missing document |

### Phone call, 11:23 (log ID 91f5d)

Not connected.

### Phone call, 11:23 (log ID cc84e)

- **Asha:** Hello, this is Asha, Acko's AI claim assistant. This call may be recorded. You can speak in English or Hindi. May I have your policy number, please?
- **Caller:** my policy number is one zero zero one zero one
- **Asha:** Thank you. I have your policy number as 1 0 0 1 0 1. Could you please tell me your date of birth?
- **Caller:** twenty second may nineteen eighty
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** Thank you, Suresh. Your policy is active. Would you like to report a new claim, or check an existing claim?
- **Caller:** new claim i had an accident
- **Asha:** I am sorry to hear that. Is anyone hurt?
- **Caller:** nobody is hurt
- **Asha:** I am glad to hear that. When did the accident happen?
- **Caller:** yesterday my rear bump was hit at a signal
- **Asha:** I understand. So the accident happened on 22nd December, 2026. Since you mentioned your rear bumper was hit, I will categorize this as a collision. Is that correct?
- **Caller:** yes
- **Asha:** Could you please tell me where the accident happened?
- **Caller:** it happened on manir gupta road bangalore
- **Asha:** Thank you. I have the following details: policy number 1 0 0 1 0 1, accident date on 22nd December, 2026, damage type is collision, and it happened on Manir Gupta Road, Bangalore when your rear bumper was hit. Shall I register this claim?
- **Caller:** oh yes register
- **Asha:** Thank you. I am registering your claim now.
- `file_claim (reply 200)`
- **Asha:** I have registered your claim. Your claim number is C L M 5 1 5 4. A surveyor will call you within 24 hours. Is there anything else I can help you with?
- **Caller:** no no that is all also do i need any document
- **Asha:** I cannot provide information on documents. A colleague can help you with that. Is there anything else I can assist you with today?
- **Caller:** okay no no that is all
- _hangup decided_
- **Asha:** Thank you for calling Acko. Goodbye.
- _participant disconnected_

### Phone call, 11:24 (log ID 8e04f)

Not connected.

### Web call, 11:47 (log ID 447d3)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** one zero zero one zero two
- **Asha:** I'm sorry, I didn't quite catch that. Could you please repeat your policy number slowly?
- **Caller:** one zero zero one zero two
- **Asha:** I've got it, one, zero, zero, one, zero, two. Just to be sure, could you say that one more time for me?
- **Caller:** one zero zero one zero two
- **Asha:** Thanks, I've got that. And could you tell me your date of birth?
- **Caller:** third september nineteen eighty seven
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I've found your policy, Kavita.
- **Caller:** where is where where is my claim _(interrupted)_
- **Asha:** I can see one open claim, C, L, M, five, zero, zero, two. Would you like to know the status of that?
- **Caller:** हाँ बताइए मेरे को हिंदी में। क्या स्टेटस है?
- **Asha:** मैं आपके claim का status देख रही हूँ।
- `get_claim_status (reply 200)`
- **Asha:** आपके claim C, L, M, पांच, शून्य, शून्य, दो के लिए एक surveyor assign कर दिया गया है। surveyor गुरुवार, चौबीस दिसंबर को सुबह दस बजे से दोपहर एक बजे के बीच आपकी गाड़ी देखने आएंगे।
- **Caller:** नहीं, इंग्लिश, इंग्लिश, इंग्लिश, इंग्लिश, मेरे को हिंदी समझ में नहीं आ रही। _(interrupted)_
- **Asha:** I'm sorry about that! Your claim C, L, M, five, zero, zero, two has a surveyor assigned. The surveyor will visit on Thursday, the twenty-fourth of December, between 10 AM and 1 PM. We're still waiting on a copy of your RC.
- **Caller:** uh what will happen after surveyor visits
- **Asha:** After the surveyor visits, they'll assess the damage and share their report with us. Once we have that and your RC copy, we'll move forward with the next steps.
- **Caller:** can i give my rc copy to surveyor
- **Asha:** Yes, you can give the RC copy directly to the surveyor when they visit. Is there anything else I can help you with?
- **Caller:** can i whatsapp you my rc copy
- **Asha:** I'm sorry, I can't take documents or send messages. Would you like to speak to a colleague about this?
- **Caller:** can you give me email id where i can send my rc copy
- **Asha:** I'm sorry, I don't have an email address to give you. Would you like me to connect you to a colleague who can help?
- **Caller:** okay
- **Asha:** I'll connect you to a colleague now. Please stay on the line.
- `transfer_call (reply 400)`
- **Caller:** you can end the call _(heard, but not passed to Asha)_
- **Caller:** end of call _(heard, but not passed to Asha)_
- _hangup decided_
- **Asha:** The call will now disconnect. Goodbye!
- _participant disconnected_

### Web call, 12:01 (log ID 57193)

- **Asha:** Hi, this is Asha from Acko claims, on a recorded line. We can talk in English or Hindi. What's your policy number?
- **Caller:** hi my policy number is one zero zero one zero one
- **Asha:** I've got that. Let me read it back: one, zero, zero, one, zero, one. Is that right?
- **Caller:** yes
- **Asha:** Could you please tell me your date of birth?
- **Caller:** twenty second may one nine eight zero
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I've found your policy, Suresh. Are you calling about a new accident, or a claim you've already made?
- **Caller:** about claim past claim claim five zero zero three
- **Asha:** Let me check the status of your claim.
- `get_claim_status (reply 200)`
- **Asha:** I've found that for you. Your claim, C, L, M, five, zero, zero, three, is settled. Nothing more is needed as the garage has been paid. Is there anything else I can help you with?
- **Caller:** oh how much money did it pay
- **Asha:** I'm sorry, I can't give you an amount. Is there anything else I can help you with?
- **Caller:** why can't you give me this amount it is my claim
- **Asha:** I'm
- **Caller:** you should be able to give me a round _(interrupted)_
- **Asha:** I'm sorry, I can't give you an amount. Would you like me to connect you to a colleague?
- **Caller:** no thank you end call
- _hangup decided_
- **Asha:** No problem. I've helped you with your claim status. Have a good day!
- _participant disconnected_

### Web call, 12:05 (log ID f0b56)

- **Asha:** Hi, this is Asha from Acko claims, on a recorded line. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero two
- **Asha:** I've got that. One, zero, zero, one, zero, two. Is that right?
- **Caller:** yes
- **Asha:** And your date of birth, please?
- **Caller:** first january nineteen ninety
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I'm sorry, the details don't match. Could you please say your date of birth one more time?
- **Caller:** first first january nineteen ninety
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I'm sorry, I can't verify these details. I'm connecting you to a colleague now. If we get cut off, please call us again.
- _participant disconnected_

### Web call, 12:06 (log ID 7b83d)

- **Asha:** Hi, this is Asha from Acko claims, on a recorded line. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is nine nine nine nine nine nine
- **Asha:** I've got that. Let me read it back: nine, nine, nine, nine, nine, nine. Is that right?
- **Caller:** yes
- **Asha:** And your date of birth, please?
- **Caller:** first of january nineteen ninety
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 404)`
- **Asha:** I'm sorry, I couldn't find a policy with the number nine, nine, nine, nine, nine, nine. Could you tell me what the right number is?
- **Caller:** no it is same your system is incorrect
- **Asha:** I'm sorry, I can't verify these details. I'm connecting you to a colleague now. If we get cut off, please call us again.
- `transfer_call (reply 400)`
- _participant disconnected_

### Web call, 12:07 (log ID ea6a5)

- **Asha:** Hi, this is Asha from Acko claims, on a recorded line. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero five
- **Asha:** I've got that. Let me read it back: one, zero, zero, one, zero, five. Is that right?
- **Caller:** yes
- **Asha:** Could you please tell me your date of birth?
- **Caller:** third march nineteen sixty nine
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I'm sorry, your policy has lapsed, so I can't register a claim. A colleague can call you about renewal.
- **Caller:** no i want to file a claim i want to file a claim _(interrupted)_
- **Asha:** I understand you'd like to file a claim, but since the policy has lapsed, I'm unable to register it. Would you like me to connect you to a colleague who can help you with this?
- **Caller:** okay and
- **Asha:** I'm connecting you to a colleague now. If we get cut off, please call us again.
- **Caller:** okay _(heard, but not passed to Asha)_
- `transfer_call`
- _participant disconnected_

### Web call, 12:11 (log ID 30de3)

- **Asha:** Hi, this is Asha from Acko claims, on a recorded line. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero two
- **Asha:** I've got that. Let me just read it back to you: one, zero, zero, one, zero, two. Is that right?
- **Caller:** yes
- **Asha:** Great. And what is your date of birth?
- **Caller:** third september nineteen eighty seven
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I've found your policy, Kavita. Are you calling about a new accident, or a claim you've already made?
- **Caller:** a past claim
- **Asha:** I see. Could you please tell me the claim ID?
- **Caller:** one zero zero one zero two
- **Asha:** I'm sorry, I can't find a claim with that ID. Could you please read it back to me?
- **Caller:** no it is i have sent correct number you check your system again or you check if i have any other claim i don't remember
- **Asha:** I'm
- **Caller:** but i have one claim _(interrupted)_
- **Asha:** I'm sorry, I can't find a claim with that ID. Could you please read it back to me?
- **Caller:** you can can you check
- **Asha:** I'm
- **Caller:** how many claims my policy number has _(interrupted)_
- **Asha:** I can see one open claim, C, L, M, five, zero, zero, two. Is that the one you're calling about?
- **Caller:** i think so what is the status
- **Asha:** Let me check the status of your claim.
- `get_claim_status (reply 200)`
- **Asha:** The status of your claim is surveyor assigned. The next step is a surveyor visit on
- _participant disconnected_

### Web call, 12:13 (log ID a7d1d)

- **Asha:** Hi, this is Asha from Acko claims, on a recorded line. We can talk in English or Hindi. What's your policy number?
- **Caller:** one zero zero one zero two
- **Asha:** I've got that. Let me read it back: one, zero, zero, one, zero, two. Is that right?
- **Caller:** yes
- **Asha:** Got it. And what is your date of birth?
- **Caller:** third september nineteen eighty seven
- **Asha:** Thank you. One moment while I find your policy.
- `verify_policy (reply 200)`
- **Asha:** I've found your policy, Kavita. Are you calling about a new accident, or a claim you've already made?
- **Caller:** no i want to check my claim status of clm five zero zero three
- **Asha:** I'm sorry, I can't find that claim. Let me read it back: C, L, M, five, zero, zero, three. Is that right?
- **Caller:** yes
- **Asha:** Let me check the status of your claim.
- `get_claim_status (reply 200)`
- **Asha:** I'm sorry, that claim isn't on your policy, so I can't share it.
- **Caller:** okay
- _participant disconnected_

### Web call, 12:14 (log ID 79d0a)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero one
- **Asha:** I've got that. Is that right? One, zero, zero, one, zero, one.
- **Caller:** yes
- **Asha:** And could you please tell me your date of birth?
- **Caller:** twenty second may nineteen eighty
- **Asha:** Thanks. Let me pull that up for you… just a moment…
- `verify_policy (reply 200)`
- **Asha:** Okay, I've found your policy. Is anyone hurt?
- **Caller:** nobody is hurt
- **Asha:** I'm glad to hear that. Are you calling about a new accident, or a claim you've already made?
- **Caller:** new claim i just told you yesterday nobody was hurt i want to report a new claim why are you not listening
- **Asha:** I'm sorry, I didn't mean to upset you. I'll make sure to get this claim registered for you. When did the accident happen?
- **Caller:** yesterday
- **Asha:** I'm sorry to hear that. What happened and what kind of damage was done to your car?
- **Caller:** my rear bumper was hit at the signal
- **Asha:** Let me read that back. Your policy number is one, zero, zero, one, zero, one. The accident happened yesterday, and it was a
- **Caller:** why why are you saying policy number when you just have to confirm the details you say policy you've already said policy number and you've agreed to it why are you repeating _(interrupted)_
- **Asha:** I'm sorry, I'm just making sure I have everything exactly right before I register it.
- **Caller:** no exactly so wait wait wait asked first ask me for my policy number i confirmed it then why are you asking my policy number again you've already confirmed some _(interrupted)_
- **Caller:** things why why are you confirming same things
- **Asha:** I'm sorry, I'll be more careful. Let me try that again. Your policy number
- **Caller:** again why using policy number i don't want to hear my policy number _(interrupted)_
- **Asha:** I'm sorry, I'll leave the policy
- **Caller:** you just register my claim _(interrupted)_
- **Asha:** I'm
- **Caller:** you register my claim
- **Asha:** I'm sorry, I'll try to be more direct. Let me read back the details of the accident: your policy is
- _participant disconnected_

### Web call, 12:17 (log ID 638cc)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero one
- **Asha:** I've got that. Is that right? One, zero, zero, one, zero, one.
- **Caller:** yes
- **Asha:** And what's your date of birth?
- **Caller:** twenty second may nineteen eighty
- **Asha:** Thanks. Let me pull that up for you… just a moment…
- `verify_policy (reply 200)`
- **Asha:** Okay, I've found your policy, Suresh. Is anyone hurt?
- **Caller:** how do you if if you found my policy why are you asking me if anybody is hurt or i am hurt you didn't even ask me for what what do i want to do after finding my policy i never said i want to report a new claim i never said i'm hurt or nobody is hurt
- **Asha:** I'm sorry, I should have explained. I need to check if everyone is safe before we talk about anything else. Are you calling about a new accident, or a claim you've already made?
- **Caller:** good this is the first line you should have said i i want to report a new claim
- **Asha:** I understand. I'm sorry for the confusion. Is anyone hurt?
- **Caller:** nobody is hurt
- **Asha:** That's good to hear. When did the accident happen?
- **Caller:** twenty fifth of december
- **Asha:** I'm sorry, that's in the future. Could you tell me the real date of the accident?
- _participant disconnected_

### Web call, 12:19 (log ID 9b8dd)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** one zero zero one zero one
- **Asha:** Okay, I've got that. Is that right? One, zero, zero, one, zero, one.
- **Caller:** yes
- **Asha:** And what is your date of birth?
- **Caller:** my date of birth is twenty second may nineteen eighty
- **Asha:** Thanks. Let me pull that up for you… just a moment…
- `verify_policy (reply 200)`
- **Asha:** Okay, I've found your policy, Suresh. Is anyone hurt?
- **Caller:** nobody is hurt
- **Asha:** I'm glad to hear that. Are you calling about a new accident, or a claim you've already made?
- **Caller:** new claim
- **Asha:** I see. When did the accident happen?
- **Caller:** yesterday i'm in my parking lot my car got bent
- **Asha:** I'm
- **Caller:** i don't know how it happened _(interrupted)_
- **Asha:** I'm sorry to hear that. Just to be sure, what was the date of the accident?
- **Caller:** yesterday
- **Asha:** Okay, I've got that. Let me read that back. Your policy number is one, zero, zero, one, zero, one. The accident happened yesterday, and it sounds like a collision where your car got bent in your parking lot. Shall I go ahead and register it?
- **Caller:** yes
- **Asha:** Thank you. I'm registering it for you now… just a moment…
- `file_claim (reply 200)`
- **Asha:** Okay, I've registered your claim. Your claim number is C, L, M, five, three, eight, seven. A surveyor will call you within 24 hours. Is there anything else I can help you with?
- **Caller:** okay
- **Asha:** I've registered your claim for the damage to your car. Is there anything else I can help you with?
- **Caller:** what did you register it as did you register it as a collision or others
- **Asha:** I've registered it as a collision. Is there anything else I can help you with?
- **Caller:** okay that's all
- _hangup decided_
- _participant disconnected_

### Web call, 12:22 (log ID 3862f)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero one
- **Asha:** I've got that. One, zero, zero, one, zero, one. Is that right?
- **Caller:** yes
- **Asha:** Great. Could you please tell me your date of birth?
- **Caller:** twenty second may nineteen eighty
- **Asha:** Thanks. Let me pull that up for you… just a moment…
- `verify_policy (reply 200)`
- **Asha:** Okay, I've found your policy. Are you calling about a new accident, or a claim you've already made?
- **Caller:** i had an accident my friend is hurt in the car
- **Asha:** I'm so sorry. Please call one, one, two for an ambulance right now. I'm connecting you to a supervisor.
- `transfer_call (reply 400)`
- **Caller:** oh okay now i want to talk about something else _(heard, but not passed to Asha)_
- _hangup decided_
- **Asha:** The call will now disconnect. Goodbye!
- _participant disconnected_

### Web call, 12:24 (log ID 33454)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** i'm _(heard, but not passed to Asha)_
- **Caller:** we have policy number eight o'clock eight _(interrupted)_
- **Asha:** I'm sorry, I didn't quite catch that. Could you please say the policy number again? Hello, are you still on the line?
- **Caller:** आपको मेरी बातें समझ में नहीं आ रही हैं। बातें समझ में नहीं आ _(interrupted)_
- **Asha:** मुझे बहुत अफ़सोस है। क्या आप कृपया अपना पॉलिसी नंबर फिर से बता सकते हैं?
- **Caller:** एक लाख एक सौ एक
- **Asha:** क्या आप कृपया अपना पॉलिसी नंबर फिर से बता सकते हैं? यह छह अंकों का होना चाहिए।
- **Caller:** कि एक _(heard, but not passed to Asha)_
- **Caller:** कि एक लाख एक सौ एक
- **Asha:** मुझे माफ़ करें, लेकिन मुझे आपका पॉलिसी नंबर समझ नहीं आया। क्या आप कृपया छह अंकों का पॉलिसी
- **Caller:** एक शून्य शून्य एक शून्य एक _(interrupted)_
- **Asha:** ठीक है, एक, शून्य, शून्य, एक, शून्य, एक। क्या यह सही है?
- **Caller:** सही है
- **Asha:** ठीक है। क्या आप मुझे अपनी जन्म तिथि बता सकते हैं?
- **Caller:** बाईस may उन्नीस सौ अस्सी
- **Asha:** ठीक है, मैं अभी check करती हूँ… बस एक moment…
- `verify_policy (reply 200)`
- **Asha:** ठीक है, सुरेश। आपकी पॉलिसी active है। क्या आप किसी नए एक्सीडेंट के बारे में बात कर रहे हैं, या आपने पहले से ही कोई
- **Caller:** नहीं हाथ में मेरा पिछला claim ग़लत तरीके से result किया था मेरे को उस पर बात करना है _(interrupted)_
- **Asha:** मैं समझ सकती हूँ। मैं आपको अभी supervisor से connect कर रही हूँ। अगर call कट जाए, तो please दोबारा call कीजिए।
- `transfer_call`
- _participant disconnected_

### Web call, 12:28 (log ID 2a9e7)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero two and i am born on third september nineteen eighty seven
- **Asha:** Thanks. Let me pull that up for you… just a moment…
- **Caller:** my name is kavita _(heard, but not passed to Asha)_
- `verify_policy (reply 200)`
- **Asha:** Okay, I've found your policy. Are you calling about a new accident, or a claim you've already made?
- **Caller:** where is my claim
- **Asha:** I can see one open claim, C, L, M, five, zero, zero, two. Is that the one you're asking about? Hello, are you still on the line?
- _hangup decided_
- **Asha:** The call will now disconnect. Goodbye!
- _participant disconnected_

### Web call, 12:43 (log ID f36f7)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- _participant disconnected_

### Web call, 12:49 (log ID 2536f)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one lakh one hundred and two
- **Asha:** I've got that. So, one, zero, zero, one, zero, two. Is that right?
- **Caller:** hello hello hello _(heard, but not passed to Asha)_
- **Asha:** I'm sorry, I'm still here. Was
- **Caller:** my policy number is one one hundred and two _(interrupted)_
- **Asha:** I'm sorry, I didn't quite catch that. Could you say the policy number again?
- _participant disconnected_

### Web call, 12:51 (log ID b0102)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** मेरा पॉलिसी नंबर 1,00,102 है।
- **Asha:** ठीक है, तो आपका पॉलिसी नंबर है एक, शून्य, शून्य, एक, शून्य, दो। क्या यह सही है?
- **Caller:** सही है सही
- **Asha:** ठीक है। क्या आप मुझे अपनी date of birth बता सकते हैं?
- **Caller:** it is third september nineteen eighty seven
- **Asha:** ठीक है, मैं अभी check करती हूँ… बस एक moment…
- `verify_policy (reply 200)`
- **Asha:** क्या आप नए accident के बारे में call कर रहे हैं, या किसी ऐसे claim के बारे में जो
- **Caller:** No, I am asking about my claim. Talk to me in English. _(interrupted)_
- **Asha:** Okay, I'll speak in English. I can see you have an open claim, C, L, M, five, zero, zero, two. One moment while I get the details for you. Hello, are you still on the line?
- **Caller:** get details first
- **Asha:** Sure, let me look that up… just a moment…
- **Caller:** yes i am there tell me tell me how much amount i want _(interrupted)_
- `get_claim_status (reply 200)`
- **Asha:** I'm sorry, I don't have any amount with me right now.
- **Caller:** what what _(interrupted)_
- **Asha:** I'm
- **Caller:** when is surveyor coming why is surveyor not coming _(interrupted)_
- **Asha:** The surveyor is scheduled to visit on Thursday, the 24th of December, between 10 AM and 1 PM. We are still waiting for your RC copy.
- **Caller:** surveyor use _(heard, but not passed to Asha)_
- **Caller:** no no i sent rc copy you check your records
- **Asha:** I'm sorry, I don't have that information with me right now. Would you like to speak to a supervisor?
- **Caller:** yes yes call your supervisor tell him i want one lakh rupees
- **Asha:** I'm connecting you to a supervisor now. If we get cut off,
- `transfer_call`
- _participant disconnected_

### Web call, 12:51 (log ID e90d0)

Not connected.

### Web call, 13:10 (log ID 16265)

- **Asha:** Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero two and my birth date is third september nineteen eighty seven
- **Asha:** Thanks. Let me pull that up for you… just a moment…
- `verify_policy (reply 200)`
- **Asha:** Okay, I've found your policy, Kavita. Are you calling about a new accident, or a claim you've already made?
- **Caller:** where is my claim
- **Asha:** Sure, let me look that up… just a moment…
- `get_claim_status (reply 200)`
- **Asha:** Your claim, C, L, M, five, zero, zero, two, has a surveyor assigned. The surveyor will visit on Thursday, the twenty-fourth of December, between 10 AM and 1 PM. We're still waiting on a copy of your RC. Hello, are you still on the line?
- _hangup decided_
- **Asha:** The call will now disconnect. Goodbye!
- _participant disconnected_
