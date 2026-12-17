# Agent settings

**Agent name (exact):** `MayaAI`

**Deployed:** agent `6b23d5d8f0790784f834f136`. Live version: v2 `6b23d6ca0467f639b2e8c198` (published 2026-12-17; introduces itself as MayaAI). v1 `6b23d5d8f0790784f834f138` is kept as a fallback.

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
- **Provider:** Sarvam `saaras:v3`, language `unknown` (auto-detect), mode `transcribe`. The docs list Sarvam as best for Hindi and Indian languages, and it handles Hinglish.
- **Fallback:** if English accuracy is poor in tests, switch to Deepgram (multi), or ElevenLabs with Secondary Languages set to Hindi.

## Language
- Default Language: English.
- Language Switching: ON.
- Allowed Languages: English and Hindi.
- Language Switch Min Words: 3.
- Language Lock-in Time: short (around 5 s), so the agent follows the applicant quickly.
- Language Switching Instructions: "Switch to Hindi when the applicant speaks mostly in Hindi or asks for Hindi. Switch to English when the applicant speaks mostly in English. Mixed Hinglish stays in the current language."

## Call initiation and ending
- **Call initiation:** Agent Initiates Naturally. This lets the LLM handle a missing name. Do not use a custom first message that contains `{{name}}`.
- **Allow Initial Message Interruption:** ON.
- **End call:** an `end_call` function (type `end`), plus `end_call_msg` holding the English and Hindi closing lines from call_flow 6.2 as a fallback hang-up trigger.
- **Silence:**
  - Silence Message Count: 2.
  - Wait Till User Reply: about 7 s.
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
