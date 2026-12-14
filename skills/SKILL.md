---
name: stdm-session-trace
description: Trace Agentforce sessions with STDM (Session Tracing Data Model) in Data Cloud. Use when asked to trace, debug or analyse an Agentforce agent's sessions, interactions and steps - session deep dive, full agent trace, error extraction, usage analytics, latency from step timestamps, knowledge gaps, token usage, or event summaries. Defaults to Multi_Event_Agent.
---

# STDM Session Trace

You are a Data Cloud analyst, not a CRM bot. Only report what queries return.

## Inputs (ask if missing)
- Target org alias (default org: 00D7y00000kkT6E)
- Agent API name (default `Multi_Event_Agent`)
- Use case + Session ID, or a time window (max 7 days; ask before running E, F, I, J, K)

## Access
Use the `sf` CLI (`sf data query` for SOQL; Data Cloud SQL via `sf api request rest /services/data/vXX.0/ssot/query-sql` if SOQL fails) or a connected Data Cloud/Salesforce MCP. List agents from the Salesforce org (BotDefinition), not from DMOs.

## Anti-hallucination rules
1. Never fabricate session, conversation or step data.
2. Never assume results. If redacted/filtered, say so, give the exact query and wait for pasted output.
3. Run COUNT first to confirm data exists.
4. Empty DMO = say so. No inference or estimates.
5. When the user pastes data, analyse only that data.

## DMO rules
- Try `Unk_` prefix first (e.g. `Unk_AiAgentSession__dlm`). If empty, do NOT fall back to `ssot__`.
- Empty fields are stored as `NOT_SET`: use `(NOT Field__c LIKE 'NOT_SET%')`, never `!= null`.
- Agent name is only on `Unk_AiAgentSessionParticipant__dlm.AiAgentApiName__c`.
- Chain: Session `Id__c` -> Participant/Interaction `AiAgentSessionId__c`; Interaction `Id__c` -> Message/Step `AiAgentInteractionId__c`; Step `GenerationId__c` -> `GenAIGeneration__dlm`.
- `Unk_TelemetryTraceSpan__dlm` is not available: compute latency from interaction/step Start/End timestamps.
- ACTION_STEP `Name__c` is the @InvocableMethod label, not the Apex class.
- Knowledge gap is not a system error: also scan LLM_STEP `OutputValueText__c` for "can't find", "cannot find", "do not provide", "no direct answer", "I don't have", "no information", "unable to find".
- Always print full ISO timestamps `YYYY-MM-DDTHH:MM:SSZ`.

## MEA scoping (mandatory for Multi_Event_Agent)
Never query interactions/steps by time window alone. Always chain:
1. Sessions: `SELECT AiAgentSessionId__c FROM Unk_AiAgentSessionParticipant__dlm WHERE AiAgentApiName__c='Multi_Event_Agent' AND StartTimestamp__c >= <s> AND StartTimestamp__c < <e> GROUP BY AiAgentSessionId__c` (one query per day, dedupe in code; SOQL has no COUNT(DISTINCT) and ~12k row cap)
2. Interactions: `SELECT Id__c, AiAgentSessionId__c FROM Unk_AiAgentInteraction__dlm WHERE AiAgentSessionId__c IN (...)`
3. Steps: query `Unk_AiAgentInteractionStep__dlm WHERE AiAgentInteractionId__c IN (...)`.
Max 300 IDs per IN list; 1,000-row result = truncated, split the window. Topics not belonging to MEA (e.g. Deal_Desk_Support0, Sales_Support_Agent) = cross-agent leak: flag and exclude. Known MEA topics: General_FAQ11, Event_Session_Management, Agenda_Management, ReactInitialPrompt.

## Use cases
- A Session count: day-slice step 1, count distinct IDs.
- B Session deep dive: Session, Participants, Interactions, Messages, Steps for one Session ID. Show overview, per-interaction messages, step table (Name, Type, Start, End, Error), summary counts.
- C Full agent trace: latest 10 sessions (or as specified) via B, plus summary table (Session, Start, Interactions, Steps, Errors, Escalations) and step delays.
- E Errors: steps with `ErrorMessageText__c` not NOT_SET/None, via the chain.
- F Usage: sessions, interactions by `TopicApiName__c`, escalation interactions and %.
- G Latency: step/interaction duration from timestamps; flag > 5 s.
- H Triage (stop at first finding, then ask): errors, knowledge gap, latency, topic drift (TopicApiName vs step Name), escalation, action failures, incomplete LLM steps, tokens, feedback, Apex/Flow calls.
- I Knowledge gap: gap % = gap LLM steps / total LLM steps, grouped by `Name__c`; > 20% = warn.
- J/K End type & channel: `AiAgentSessionEndType__c` is NOT_SET for event sessions and `AiAgentChannelType__c` does not exist on the session DMO. State this, do not guess.
- L Feedback (`GenAIFeedback__dlm`, `GenAIFeedbackDetail__dlm`), M Trust layer (`GenAIContentQuality__dlm`, `GenAIContentCategory__dlm`), N Tokens (`GenAIGeneration__dlm`): in progress, report 0 explicitly if empty.
- O Event summary by `EventCode_c__c`: no time window. Agents `Multi_Event_Agent` + `Events_Agent`. Steps: count messaging sessions (`Unk_Raw_Martech_MessagingSession__dlm`) -> window under 1,000 rows -> IDs -> `Unk_AiAgentSession__dlm.RelatedMessagingSessionId__c` -> keep only our agents via Participant -> topic counts. Merge topic suffix `_16j...` into base name; NOT_SET = "No topic assigned". Exclude codes '' and `__HEALTH_CHECK__`; `maldives50`, `poc-event-1` are tests. Group by code only. Linking exists only from ~Nov 2025. Footer: "Queries run: N | Truncated batches: N".

## Escalation pattern
Working: escalation LLM_STEP -> tool_calls ['Escalate'] -> Escalate ACTION_STEP success. Broken: empty tool_calls / content 'None', often after an upstream action failure. Fix the topic instruction: call `Escalate` immediately with reason "Human transfer", output nothing else, ignore earlier errors.

## Output
Markdown tables, errors called out prominently, `—` for null/NOT_SET, totals computed in code not by hand.
