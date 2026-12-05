# I Know What Your Agent Did Last Summer

*Well… last month. Here's what I found in the Microsoft Foundry logs.*

I wanted to see what happens inside a Microsoft Foundry agent when two employees ask the same question.

I signed in as a support rep and asked for two reference codes. The agent returned the code from the support handbook and said it couldn't find the supervisor guide's code.

Then I signed in as a supervisor and asked the same question. This time, the agent returned both codes.

The answers were expected. What interested me was the activity behind them: what the model received, which tool it called, what the tool returned, and what the model said afterward.

I wanted to see how much of that I could reconstruct from the telemetry.

## The test setup

I built an internal support assistant using Microsoft Foundry and Azure AI Search. It had access to two synthetic documents:

- **Support handbook:** Available to members of the Support group.
- **Supervisor guide:** Available only to members of the Supervisors group.

I used two test employees in Microsoft Entra ID. The support rep belonged to Support. The supervisor belonged to both Support and Supervisors.

*[Screenshot 1 — Entra group membership. The support rep belongs to Support; the supervisor belongs to both groups.]*

Both employees used the same Foundry agent and Azure AI Search index. The Search index had permission filtering enabled, with a `groupIds` field identifying which Entra group could access each document.

The Foundry project had a managed identity with permission to query Search. For each employee request, Foundry passed that employee's delegated identity to Search so the document permissions could be evaluated in that user's context. [Lab configuration](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L56-L85) · [Foundry user delegation](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/user-delegation)

## Running the test

I used the same prompt for both employees:

> For Evergreen support, give the handbook reference code and the supervisor escalation guide reference code.

The lab created a fresh conversation for each employee and invoked the same agent version. It also checked that both requests used the same retrieval arguments, so I wasn't comparing two different searches.

I ran the comparison with the lab's PowerShell command:

`Invoke-AdversaryLab.ps1 -Action Rag`

*[Screenshot 2 — PowerShell command and successful test result. The run completed with Status: Verified.]*

The test returned these results:

**Support rep**
- Retrieved: `support-handbook`
- Documents returned: 1
- Status: Verified

**Supervisor**
- Retrieved: `support-handbook` and `supervisor-guide`
- Documents returned: 2
- Status: Verified

*[Screenshot 3 — PowerShell output showing the documents returned for each employee.]*

That confirms the result of the test. I also wanted to see what the agent's execution looked like in the logs.

## Looking inside the agent execution

I opened the Log Analytics workspace and queried the `AppGenAIContent` table. Foundry had recorded the model input, tool arguments, tool results, and model response.

I filtered the records to the two test traces and focused on the execution sequence:

- `invoke_agent`: the agent handles the request.
- `execute_tool`: the agent calls the knowledge retrieval tool.
- `chat`: the model produces its response.

The Trace ID groups the related spans. The Span ID identifies an individual operation, and the Parent Span ID shows how the operations relate.

*[Screenshot 4 — KQL results showing the two agent executions, their spans, retrieval arguments, and tool results in AppGenAIContent.]*

The useful part is the `execute_tool` record.

For the support rep, the tool call used two query variants:

- `Evergreen support handbook reference code`
- `Evergreen support supervisor escalation guide reference code`

But the tool returned one document: `support-handbook`.

For the supervisor, the same query variants returned two documents: `support-handbook` and `supervisor-guide`.

The model responses followed those results. The support rep received the handbook code and `NOT_FOUND` for the supervisor guide. The supervisor received both reference codes.

The chat response tells me what the model said. The tool result shows what the retrieval tool returned to the agent. Being able to inspect both gives me a much clearer picture of the execution than the final answer alone.

## What I'd look at during an investigation

For this test, I used a small set of fields to follow the activity:

- `TraceId`, `SpanId`, and `ParentSpanId` to relate the operations.
- `InputMessages` to see what the model received.
- `ToolCallArguments` to see what the agent asked the retrieval tool to do.
- `ToolCallResult` to see what came back.
- `OutputMessages` to compare the model's response with the tool result.

Those fields can help an engineer reconstruct an agent interaction and investigate unexpected behavior. They also contain potentially sensitive content. In a production environment, access to AI traces, retention, and the handling of prompts and tool results need to be considered as part of the logging design.

This test covers two users and two documents. It doesn't test permission revocation, synchronization of permissions from an upstream document source, or every possible agent interaction. Those would need separate tests.

If you want to reproduce the lab, the [screenshot guide](./screenshot-guide.md) walks through the setup, test, and evidence collection. The [AdversaryLabAIAzure repository](https://github.com/purpleshellsecurity/AdversaryLabAIAzure) contains the lab implementation.

## Want to practice these skills?

If you want to build practical AI security engineering skills, join me in [AdversaryLab](https://www.theadversarylab.com/).

You'll work through hands-on labs where you build and test cloud and AI workloads, inspect security controls, and investigate what your agents actually did. The $99/month membership includes the 14-lab Azure Cloud & AI Security Engineering course and weekly live workshops where you can bring your results and work through them with me.
