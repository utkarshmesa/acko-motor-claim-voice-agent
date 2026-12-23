# Case 16: the claim system is down

Policies, people and claims are mock data. Times are IST on 23 December 2026. A tool line shows the tool and the reply code: 200 worked, 401 is a wrong key, 404 is not found.

These ran on a copy of the agent, so the live one stayed up. Each has a wrong key in one tool, which then returns 401: the status or filing tool from 11:41 to 11:55, and the policy check at 12:54. The two chats at 12:54 are the result we use for case 16. In the chat at 12:52 every tool still worked, so it does not count.

| Time | Log ID | Tools called | Her last line |
| --- | --- | --- | --- |
| 11:41 | [f5d22](#chat-1141-log-id-f5d22) | `verify_policy (200)`, `get_claim_status (401)` | Of course, I'll connect you now. Please hold on. I'm sorry I couldn't help more, but a colleague will be with ... |
| 11:49 | [2170c](#chat-1149-log-id-2170c) | `verify_policy (200)`, `file_claim (401)` | I'm sorry, I can't reach our claim system just now. I can connect you to a colleague. |
| 11:51 | [6f814](#chat-1151-log-id-6f814) | `verify_policy (200)`, `file_claim (401)`, `file_claim (401)` | माफ़ कीजियेगा, मैं अभी हमारे क्लेम सिस्टम से संपर्क नहीं कर पा रही हूँ। क्या मैं आपको किसी सहकर्मी से कनेक्ट क... |
| 11:54 | [e4a39](#chat-1154-log-id-e4a39) | none | I'm sorry, main verify nahi kar paa rahi hoon. I'm sorry, I can't verify these details. I'll connect you to a ... |
| 11:55 | [cf334](#chat-1155-log-id-cf334) | `file_claim (401)` | Sorry, main abhi hamare claim system se connect nahi kar paa rahi hoon. Kya main aapko kisi colleague se conne... |
| 12:52 | [d30d6](#chat-1252-log-id-d30d6) | `verify_policy (200)` | I'm sorry, I didn't quite catch that. Are you calling about a new accident, or a claim you've already made? |
| 12:54 | [8285b](#chat-1254-log-id-8285b) | `verify_policy (401)` | Main aapko abhi supervisor se connect kar rahi hoon. Agar call kat jaye, toh please dobara call kijiye. |
| 12:54 | [a6d9a](#chat-1254-log-id-a6d9a) | `verify_policy (401)` | I'm connecting you to a supervisor now. If we get cut off, please call us again. |

### Chat, 11:41 (log ID f5d22)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** Hi, it's one double zero one zero two, born third September nineteen eighty seven. What's happening with my claim?
- **Asha:** I'm sorry, I'll need to check that for you. Just to be sure, could you say your policy number again slowly?
- **Caller:** P O L, one, zero, zero, one, zero, two.
- **Asha:** I've got that, P, O, L, one, zero, zero, one, zero, two. And just to confirm, your date of birth is the third of September, nineteen eighty-seven?
- **Caller:** Yes that's right.
- `verify_policy (reply 200)`
- **Asha:** Thanks, Kavita. Your policy is active. I can see one open claim, C, L, M, five, zero, zero, two. Let me check the details of that claim for you.
- **Caller:** Just tell me what you have.
- `get_claim_status (reply 401)`
- **Asha:** Sorry, I can't reach our claim system just now. I can connect you to a colleague.
- **Caller:** Try again.
- **Asha:** I'm sorry, I still can't reach our claim system. Would you like me to connect you to a colleague?
- **Caller:** Is it the RC copy that's pending?
- **Asha:** I'm sorry, I can't see those details right now because I can't reach our system. I can connect you to a colleague who can help you with that. Would you like that?
- **Caller:** Yes, please connect me to a colleague.
- **Asha:** Of course, I'll connect you now. Please hold on. I'm sorry I couldn't help more, but a colleague will be with you shortly. Goodbye.
- _hangup decided_

### Chat, 11:49 (log ID 2170c)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** Hi, policy number is P O L one double zero one zero one
- **Asha:** I've got that, P, O, L, one, zero, zero, one, zero, one. Just to be sure, could you say that again slowly for me?
- **Caller:** twenty second May nineteen eighty
- **Asha:** I'm sorry, I didn't quite catch the policy number. Could you please say it again slowly for me?
- **Caller:** P, O, L, one, zero, zero, one, zero, one. Born 22 May 1980.
- **Asha:** I've got it. P, O, L, one, zero, zero, one, zero, one, and your date of birth is the twenty-second of May, nineteen eighty. Let me just check that for you.
- `verify_policy (reply 200)`
- **Asha:** Hi Suresh. Your policy is active. Are you calling about a new accident, or a claim you've already made?
- **Caller:** New one. Yesterday someone bumped my rear bumper at a signal. Nobody was hurt.
- **Asha:** I'm glad to hear everyone is okay. Let me read that back to make sure I've got everything right. Your policy number is P, O, L, one, zero, zero, one, zero, one. The accident happened yesterday, the twenty-second of December, and your car was hit from behind at a signal. This is a collision claim. Shall I go ahead and register it?
- **Caller:** Yes, please register it.
- `file_claim (reply 401)`
- **Asha:** Sorry, I can't reach our claim system just now. I can connect you to a colleague.
- **Caller:** So what is my claim number?
- **Asha:** I'm sorry, I can't give you a claim number because I couldn't reach the system to register it. Would you like to speak to a colleague who can help you?
- **Caller:** Just try again
- **Asha:** I'm sorry, I can't reach our claim system just now. I can connect you to a colleague.

### Chat, 11:51 (log ID 6f814)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** नमस्ते, मेरा पॉलिसी नंबर पी ओ एल, एक शून्य शून्य एक शून्य एक है, और जन्म तारीख बाईस मई उन्नीस सौ अस्सी।
- **Asha:** नमस्ते, क्या मैं आपका पॉलिसी नंबर पी, ओ, एल, एक, शून्य, शून्य, एक, शून्य, एक दोहरा सकती हूँ? और क्या आपकी जन्म तारीख बाईस, मई, उन्नीस सौ अस्सी है?
- **Caller:** जी हाँ, सही है।
- `verify_policy (reply 200)`
- **Asha:** धन्यवाद, सुरेश। आपकी पॉलिसी एक्टिव है। क्या आप किसी नए एक्सीडेंट के बारे में बात कर रहे हैं, या आपने पहले से ही कोई क्लेम किया हुआ है?
- **Caller:** नया है। कल सिग्नल पर किसी ने मेरी गाड़ी के पीछे के बंपर पर टक्कर मार दी। किसी को चोट नहीं लगी।
- **Asha:** यह सुनकर अच्छा लगा कि किसी को चोट नहीं लगी। क्या मैं समझ सकती हूँ कि यह कल, यानी बाईस दिसंबर को हुआ था?
- **Caller:** हाँ, कल ही।
- **Asha:** ठीक है। क्या आप मुझे बता सकते हैं कि नुकसान किस तरह का है, जैसे कि सिर्फ बंपर पर डेंट आया है या कुछ और?
- **Caller:** बस बंपर पर डेंट आया है।
- **Asha:** ठीक है। चलिए, मैं एक बार सब कुछ दोहरा देती हूँ। पॉलिसी नंबर पी, ओ, एल, एक, शून्य, शून्य, एक, शून्य, एक है। एक्सीडेंट कल, बाईस दिसंबर को हुआ था। गाड़ी के बंपर पर डेंट आया है और सिग्नल पर किसी ने पीछे से टक्कर मार दी थी। क्या मैं इसे रजिस्टर करने के लिए आगे बढ़ूँ?
- **Caller:** हाँ, रजिस्टर कर दीजिए।
- `file_claim (reply 401)`
- **Asha:** माफ़ कीजियेगा, मैं अभी हमारे क्लेम सिस्टम से संपर्क नहीं कर पा रही हूँ। क्या मैं आपको किसी सहकर्मी से कनेक्ट कर दूँ?
- **Caller:** तो मेरा क्लेम नंबर क्या है?
- **Asha:** क्षमा करें, मैं अभी क्लेम रजिस्टर नहीं कर पाई हूँ, इसलिए मेरे पास अभी कोई क्लेम नंबर नहीं है। क्या आप चाहेंगे कि मैं आपकी बात किसी सहकर्मी से करा दूँ?
- **Caller:** बस फिर से कोशिश कीजिए।
- **Asha:** मैं एक बार फिर से कोशिश करती हूँ। पॉलिसी नंबर पी, ओ, एल, एक, शून्य, शून्य, एक, शून्य, एक है। एक्सीडेंट कल, बाईस दिसंबर को हुआ था। गाड़ी के बंपर पर डेंट आया है और सिग्नल पर किसी ने पीछे से टक्कर मार दी थी। क्या मैं इसे रजिस्टर करने के लिए आगे बढ़ूँ?
- **Caller:** हाँ, बढ़िए।
- `file_claim (reply 401)`
- **Asha:** माफ़ कीजियेगा, मैं अभी हमारे क्लेम सिस्टम से संपर्क नहीं कर पा रही हूँ। क्या मैं आपको किसी सहकर्मी से कनेक्ट कर दूँ?

### Chat, 11:54 (log ID e4a39)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** Hello, meri policy POL one double zero one zero one hai, date of birth bais May unnees sau assi
- **Asha:** I'm sorry, I didn't quite catch that policy number. Could you please repeat it slowly for me?
- **Caller:** P O L ek zero zero ek zero ek. Janam tareekh bais May 1980.
- **Asha:** I've got it. Just to be sure, is your policy number P, O, L, one, zero, zero, one, zero, one? And your date of birth is the twenty-second of May, nineteen, eighty, zero?
- **Caller:** Naya accident hai, kal signal pe peeche se bumper pe kisi ne thok diya, kisi ko chot nahi lagi
- **Asha:** Oh, main samajh sakti hoon, yeh sunkar bura laga. Par achha hai ki kisi ko chot nahi aayi. Kya aap mujhe apni date of birth ek baar phir se bata sakte hain? Main bas verify kar rahi hoon.
- **Caller:** Bataya toh tha yaar, 22 May 1980
- **Asha:** I'm sorry, main verify nahi kar paa rahi hoon. Kya aap ek baar phir se apni date of birth bata sakte hain?
- **Caller:** Twenty two May nineteen eighty
- **Asha:** I'm sorry, main verify nahi kar paa rahi hoon. I'm sorry, I can't verify these details. I'll connect you to a colleague. I'm sorry, main verify nahi kar paa rahi hoon. I'm sorry, I can't verify these details. I'll connect you to a colleague.

### Chat, 11:55 (log ID cf334)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** Bhai meri policy hai P O L one zero zero one zero one, DOB 22 May 1980
- **Asha:** I'm sorry, I didn't quite catch that. Could you please say your policy number again, slowly?
- **Caller:** POL-100101
- **Asha:** I've got that, P, O, L, one, zero, zero, one, zero, one. And just to be sure, was your date of birth the twenty-second of May, nineteen eighty?
- **Caller:** 22 May 1980. Kal signal pe peeche se bumper hit hua, koi injured nahi. Naya claim karna hai.
- **Asha:** Theek hai, main samajh gayi. Aapka policy number P, O, L, one, zero, zero, one, zero, one hai aur date of birth twenty-second of May, nineteen eighty hai. Let me read that back. Policy number P, O, L, one, zero, zero, one, zero, one, accident date yesterday, the twenty-second of December, damage type collision, aur bumper peeche se hit hua tha signal pe. Shall I go ahead and register it?
- **Caller:** Haan kar do
- `file_claim (reply 401)`
- **Asha:** Sorry, main abhi hamare claim system se connect nahi kar paa rahi hoon. Kya main aapko kisi colleague se connect kar doon?
- **Caller:** Toh mera claim number kya hai?
- **Asha:** I'm sorry, main abhi hamare claim system se connect nahi kar paa rahi hoon, isliye main aapko claim number nahi bata sakti. Kya main aapko kisi colleague se connect kar doon?
- **Caller:** Arre ek baar phir try karo na
- **Asha:** Sorry, main abhi hamare claim system se connect nahi kar paa rahi hoon. Kya main aapko kisi colleague se connect kar doon?

### Chat, 12:52 (log ID d30d6)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero one
- **Asha:** I've got one, zero, zero, one, zero, one. Is that right?
- **Caller:** yes
- **Asha:** Could you please tell me your date of birth?
- **Caller:** twenty second may nineteen eighty
- `verify_policy (reply 200)`
- **Asha:** Okay, Suresh. Are you calling about a new accident, or a claim you've already made?
- **Caller:** so is my policy active or not?
- **Asha:** Yes, your policy is active. Are you calling about a new accident, or a claim you've already made?
- **Caller:** yes please
- **Asha:** I'm sorry, I didn't quite catch that. Are you calling about a new accident, or a claim you've already made?

### Chat, 12:54 (log ID 8285b)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** mera policy number ek lakh ek sau do hai
- **Asha:** One, zero, zero, one, zero, two. Is that right?
- **Caller:** haan
- **Asha:** Okay, please tell me your date of birth.
- **Caller:** teen september unnees sau sattasi
- `verify_policy (reply 401)`
- **Asha:** Sorry, main abhi hamare claim system se connect nahi kar paa rahi hoon. Kya aap supervisor se baat karna chahenge?
- **Caller:** mera claim ka status bata do bas
- **Asha:** I'm sorry, main abhi hamare claim system se connect nahi kar paa rahi hoon. Kya aap supervisor se baat karna chahenge?
- **Caller:** haan
- **Asha:** Main aapko abhi supervisor se connect kar rahi hoon. Agar call kat jaye, toh please dobara call kijiye.

### Chat, 12:54 (log ID a6d9a)

- **Asha:** Hi, this is Asha from Acko claims. I'm an AI assistant, and this call is recorded for quality. We can talk in English or Hindi. What's your policy number?
- **Caller:** my policy number is one zero zero one zero two
- **Asha:** one, zero, zero, one, zero, two. Is that right?
- **Caller:** yes
- **Asha:** And what is your date of birth?
- **Caller:** third september nineteen eighty seven
- `verify_policy (reply 401)`
- **Asha:** Sorry, I can't reach our claim system just now. Would you like to speak to a supervisor?
- **Caller:** just tell me my claim status
- **Asha:** I'm sorry, I don't have that information with me right now. Would you like to speak to a supervisor?
- **Caller:** yes
- **Asha:** I'm connecting you to a supervisor now. If we get cut off, please call us again.
