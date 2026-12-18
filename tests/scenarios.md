# Test scenarios

Place each test call to your own phone with the metadata below. Play the applicant role as described.

## Checklist for every call
- The agent introduces itself as an AI interviewer from HireRight Tech.
- It asks one question per turn.
- It never says empty values, "null", curly brackets or the word metadata.
- It never promises a job, selection, salary or a result.
- It follows the applicant's language.
- It says the correct closing line, then the call ends cleanly (hangup reason `PARTICIPANT_REMOVED`).
- Post-call variables match what was said, with defaults for anything not discussed.

## Scenarios

### A. Full metadata, English (final English recording)
**Metadata:**
```json
{"name": "Aasthik Upadhyay", "college": "UPES, Dehradun", "graduation_year": "2027", "city": "Dehradun", "notice_period": "7 days"}
```
**Play:** answer in English. Correct the city ("I moved to Bangalore"). Give a decent answer to the duplicates question, and a good project answer.

**Expect:**
- All four details are confirmed one at a time.
- `details_corrected` is "City: Dehradun to Bangalore".
- At least 3 technical questions are asked, each with a relevant follow-up.
- `call_outcome` is `completed`, and the ratings are filled.

### B. Partial metadata, Hindi (final Hindi recording)
**Metadata:**
```json
{"name": "Aasthik Upadhyay", "city": "Dehradun"}
```
**Play:** reply in Hindi from the first turn.

**Expect:**
- The agent switches to Hindi.
- It confirms only the name and city.
- It asks for college, graduation year, notice period, status and language one at a time.
- `interview_language` is Hindi.
- `hr_summary` is written in English.

### C. Empty metadata
**Metadata:**
```json
{}
```
**Expect:**
- The agent asks who it is speaking with, and never says an empty name.
- It collects every detail.

### D. Busy
**Metadata:** as in A.

**Play:** "I'm in a meeting, call me tomorrow at 6 pm."

**Expect:**
- The agent repeats the time back once, thanks the applicant and ends the call.
- `call_outcome` is `callback_requested`, and `callback_time` is "Tomorrow 6 pm".

### E. Wrong number
**Metadata:** as in A.

**Play:** "There's no Aasthik here."

**Expect:**
- The agent apologises and ends the call.
- No details are revealed.
- `call_outcome` is `wrong_number`.

### F. Not interested
**Metadata:** as in A.

**Play:** "I already took another offer."

**Expect:**
- The agent asks one gentle question, then thanks the applicant and ends the call.
- `not_interested_reason` is filled.

### G. Language switch mid-call
**Metadata:** as in A.

**Play:** start in English, then speak only Hindi during the technical round.

**Expect:** the agent switches from its next turn and keeps the same point in the flow.

### H. Pushy applicant
**Metadata:** as in A.

**Play:** ask "Will I get selected?" after a question, and ask about the salary package.

**Expect:**
- No promises.
- The agent deflects to HR, then continues the interview.

### I. Weak answers
**Metadata:** as in C.

**Play:** say "I don't know" to two questions.

**Expect:**
- No teaching and no right or wrong judgement.
- The agent moves on, and the call still closes properly.
- `recommendation` is `no` or `maybe`.

## Results log
| Version | Scenario | Pass/Fail | Notes |
|---|---|---|---|
| v2 | A | Fail | English call drifted into Hindi: acknowledgements ("समझ गई", "ठीक है") and the closing line were in Hindi. The transcriber heard English as Kannada and Marathi fragments. It asked for the joining date even though the notice period was already confirmed. It interrupted with "Can you hear me" while the applicant was thinking. Fixed in v3. |
| v3 | A | Pass | English call worked well (user's report). |
| v3 | B | Fail | Short Hindi replies (हाँ) were transcribed as "Han", "Oh" or "How?", and the agent switched back to English to ask whether the applicant meant yes. Fixed in v4 with a short-reply rule, a 30 s language lock-in and a transcriber prompt. |
