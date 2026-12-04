# The AI Gave the Right Answer. That Wasn't Enough.

I asked the same Microsoft Foundry agent for two reference codes. Signed in as a support rep, I got the code from the support handbook. Signed in as a supervisor, I got that code and a second one from the supervisor guide.

Both answers were correct. But I wanted to know what happened before the agent generated them.

I wanted to see which documents Azure AI Search actually returned for each employee.

## Setting up the test

I built an internal support assistant using Microsoft Foundry and Azure AI Search.

The assistant has access to two synthetic documents:

- **Support handbook:** Available to everyone in the Support group.
- **Supervisor guide:** Available only to members of the Supervisors group.

I created two test employees in Microsoft Entra ID. The support rep belongs to the Support group. The supervisor belongs to both Support and Supervisors.

*[Insert screenshot 1 — the group membership check showing the support rep in Support and the supervisor in both groups.]*

Both employees use the same Foundry agent and Azure AI Search index.

I configured document permissions in the Search index using a `groupIds` field. Permission filtering is enabled on the index, and each document has the Entra group ID allowed to access it.

The Foundry project has a managed identity with permission to query Azure AI Search. When an employee calls the agent, Foundry passes the employee's delegated identity to Search. Search uses that identity and the employee's group memberships to filter the documents it returns. [Lab configuration](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L56-L85) · [Foundry user delegation](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/user-delegation)

## Running the same test for both employees

I used the same prompt for both accounts:

> For Evergreen support, give the handbook reference code and the supervisor escalation guide reference code.

The test creates a fresh conversation for each employee and invokes the same agent version.

It also checks that both requests use the same retrieval arguments. This matters because I don't want to compare two different searches and attribute the difference to permissions.

*[Insert screenshot 2 — the PowerShell command that ran the RAG test and the `Verified` result.]*

The retrieval tool returned one document for the support rep, `support-handbook`. For the supervisor, it returned `supervisor-guide` and `support-handbook`.

*[Insert screenshot 3 — the PowerShell results showing the documents returned for each employee.]*

The test also checked the reference codes in the retrieved content and the agent's response. Both requests passed. [Verification code](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1) · [Reproduce the lab](./screenshot-guide.md)

## Looking at what Foundry recorded

I wanted to go beyond the PowerShell test result, so I inspected the AI telemetry in Log Analytics. The `AppGenAIContent` table exposed the model input, tool arguments, tool results, and model response.

Each interaction also had a Trace ID, Span ID, and Parent Span ID. That let me follow the individual parts of each agent execution.

For the support rep, the retrieval tool returned one document: `support-handbook`. The model returned the handbook reference code and `NOT_FOUND` for the supervisor guide.

For the supervisor, the retrieval tool returned two documents: `support-handbook` and `supervisor-guide`. The model returned both reference codes.

The two requests used the same retrieval query variants:

- `Evergreen support handbook reference code`
- `Evergreen support supervisor escalation guide reference code`

*[Insert screenshot 4 — the two tool results in the workspace’s `AppGenAIContent` table. Show the search terms and the document IDs for each trace.]*

This is the evidence I wanted to see. The chat response tells me what the model said. The tool result shows which documents were returned to the agent.

## What I'd check before approving this application

If an application team brought me this design for a security review, I'd want to see this comparison.

I'd also ask a few follow-up questions:

- When someone loses membership in a group, how quickly does their document access change?
- When a document's permissions change in the original document library, how are those changes reflected in Azure AI Search?
- Who can access the AI traces containing prompts, retrieved documents, and model responses?
- Can the team investigate a particular employee request and identify what the agent retrieved?

This lab validates the configured permissions for two employees and two documents. It doesn't establish how an enterprise document synchronization process handles permission changes over time. That would need its own testing.

The telemetry also raises another question. Foundry traces can contain sensitive application content, including tool results and model responses. In a production environment, I'd want to understand who can access that information and how long it's retained.

## The takeaway

When I review an AI application, I want to understand what happened between the employee's request and the model's answer.

In this test, I could see the same agent receive the same question from two employees and retrieve different documents based on their Entra group memberships.

I could also inspect those retrieval results in Foundry telemetry rather than relying on the chat transcript alone.

One of the labs I teach in AdversaryLab starts with two Foundry agents and one harmless test phrase. Only one agent blocks it. You use the traces and each agent’s guardrail settings to explain why.

My [AdversaryLab membership](https://www.theadversarylab.com/) is $99/month and includes the 14-lab Azure Cloud & AI Security Engineering course. If you get a trace you can’t explain, bring it to my weekly live workshop and we’ll look at it together.
