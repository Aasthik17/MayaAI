# Agent settings

**Agent name (exact):** `MayaAI`

**Deployed:** agent `6b23d5d8f0790784f834f136`. Live version: v4 `6b24dacc7650ef61fc5e7ed0` (published 2026-12-18; Hindi calls stay in Hindi on short replies). Earlier versions: v3 `6b2411273c11d860bd0bc7fe` (fixes Hindi words in English calls), v2 `6b23d6ca0467f639b2e8c198` (introduces itself as MayaAI) and v1 `6b23d5d8f0790784f834f138`.

**Mode:** Advanced. Each box is filled from `agent/prompt/`:

| Box | File |
|---|---|
| Role | role.md |
| Goal | goal.md |
| Instructions | instructions.md |
| Call Flow | call_flow.md |
| Guardrails | guardrails.md |
| Rebuttals | rebuttals.md |

## Pre-call metadata (all optional)
- `name`
- `college`
- `graduation_year`
- `city`
- `notice_period`

The prompt references each one as `{{<key>}}`, the CallKaro runtime-variable syntax.

## Models
| Setting | Value | Why |
|---|---|---|
| Primary LLM | `callkaro/arjuna-2.5` | Docs recommend it for real-time voice |
| Temperature | 0.4 | Natural follow-ups without drifting off the flow |
| Secondary LLM | `gpt-4.1` | Failover |
| Post-call model | `callkaro/krishna-2.5` | Docs recommend it for post-call analysis |

## Voice
- **Provider:** ElevenLabs. The docs recommend it for Hindi and English, and it supports Breaktime.
- **Voice:** "Sia - Confident, Clear and Helpful" (`XwkIUwRxNu9PpezCu4Vg`), model `eleven_v4_turbo`. A young Indian female voice for Hindi and English.
- **Speed:** about 1.0. Stability is medium, so the voice sounds natural rather than monotone.

## Transcriber
- **Provider:** Sarvam `saaras:v3`, language `hi-IN`, mode `codemix` (from v3). In v1 and v2 the language was `unknown` (auto-detect), and English speech was sometimes transcribed as Kannada, Marathi or Malayalam fragments. Codemix with hi-IN outputs only English and Hindi, which suits Hinglish. From v4 it also has a transcriber prompt (see below), because in v3 short Hindi replies such as हाँ were transcribed as "Han", "Oh" or "How".
- **Transcriber prompt:** "Phone interview for a software developer job in India. The applicant speaks Hindi, English or Hinglish. Common short replies: हाँ, हाँ जी, जी, नहीं, ठीक है, अच्छा, yes, no, okay. Technical words such as array, string, Java, Python, database and class are spoken in English." The docs list Sarvam as best for Hindi and Indian languages, and it handles Hinglish.
- **Fallback:** if English accuracy is poor in tests, switch to Deepgram (multi), or ElevenLabs with Secondary Languages set to Hindi.

## Language
- Default Language: English.
- Language Switching: ON.
- Allowed Languages: English and Hindi.
- Language Switch Min Words: 5 (from v3, up from 3, so that short noisy fragments do not trigger a switch).
- Language Lock-in Time: 30 s (from v4, up from 5 s). After a switch, the agent stays in the new language, so short mis-transcribed replies cannot flip it back.
- Language Switching Instructions: "Switch to Hindi when the applicant speaks mostly in Hindi or asks for Hindi. Switch to English when the applicant speaks mostly in English. Mixed Hinglish stays in the current language. Ignore single words or short fragments in other languages; they are usually transcription errors. Once the call is in Hindi, short replies such as han, haan, ji, oh or hmm mean yes and never switch the language back to English."

## Call initiation and ending
- **Call initiation:** Agent Initiates Naturally. This lets the LLM handle a missing name. Do not use a custom first message that contains `{{name}}`.
- **Allow Initial Message Interruption:** ON.
- **End call:** an `end_call` function (type `end`), plus `end_call_msg` holding the English and Hindi closing lines from call_flow 6.2 as a fallback hang-up trigger.
- **Silence:**
  - Silence Message Count: 2.
  - Wait Till User Reply: 12 s (from v3, up from 7 s, so applicants have time to think during technical questions).
  - Silence Mode: Dynamic.
  - The call ends after the last silence message.

## Call settings
- Time Limit: 900 s.
- Noise Cancellation: ON (Callkaro strategy, strength about 0.5).
- Background Noise: off or a light office sound at low volume.
- Leave Voicemail Message: OFF. An unanswered screening call is simply retried.
- Format To Number As Indian: ON.

## Filler configuration
- **Not set in v1.** The `filler_config` schema for static phrases is not documented in the MCP, so v1 keeps the default `none`. Set it in the dashboard if tests show dead air.
- Intended type: Static.
- Filler Phrase: "Hmm", "Okay", "Achha".
- This avoids dead air while the LLM thinks after long technical answers.

## Custom pronunciations
- "HireRight": hire-right.
- "SDE": S D E.
- "MayaAI": Maya A I.
