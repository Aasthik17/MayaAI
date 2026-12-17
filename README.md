# HireRight Tech: SDE Screening Voice Agent (CallKaro AI)

This is a voice agent on CallKaro AI that runs the first-round phone screening for HireRight Tech's SDE role.

**What the agent does on a call:**
1. Introduces itself as an AI interviewer.
2. Confirms the applicant details HR already has.
3. Collects any missing details.
4. Asks 3 to 5 technical questions, with follow-ups.
5. Closes with "HR will reach out if you're selected for the second round".

The agent speaks English and Hindi, following the applicant's language.

**Agent name on the platform:** `MayaAI`

## Layout
- `agent/prompt/*.md`: the Advanced-mode prompt boxes (Role, Goal, Instructions, Call Flow, Guardrails, Rebuttals).
- `agent/post_call_variables.json`: the post-call analysis strategy, the variables, and the call drop-off reasons that HR shortlists from.
- `agent/settings.md`: the voice, LLM, transcriber, language and call settings, with the reasons for each.
- `tests/scenarios.md`: the test-call metadata, the expected behaviour and a results log.

## Deploying
These files are the source of truth. Push them to CallKaro with the CallKaro MCP server from Claude Code:
```
claude mcp add --transport http --scope user callkaro https://mcp.callkaro.ai/api/mcp
claude mcp login callkaro
```
Then ask Claude Code to create or update the agent from these files and publish a new version.

## Submission
Email hiring@callkaro.ai with:
- one English recording and one Hindi recording from test calls,
- the account email,
- the exact agent name above.
