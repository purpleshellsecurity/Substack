# Which documents did my Azure AI agent retrieve for each employee?

I asked the same Microsoft Foundry agent for two reference codes. Signed in as a support rep, I got the code from the support handbook. Signed in as a supervisor, I got that code and a second one from the supervisor escalation guide.

Both answers looked right. But if I were reviewing this application before it went into production, I’d still have a question. When the support rep asked, did the search return only the handbook? Or did the agent receive both documents and leave the supervisor code out of its answer?

Those two outcomes would look the same to the employee. I wanted to see which one happened.

## Where the document permissions come from

I built the lab around an internal support assistant and two synthetic documents. When I uploaded the handbook, I tagged it with the ID of the Support group. I tagged the escalation guide with the ID of the Supervisors group. My test rep belongs to Support. My test supervisor belongs to both groups.

Both employees used the same agent and the same Azure AI Search index. The Foundry project had a managed identity with the `Search Index Data Reader` role, which let the application query Search. I also turned on document permission filtering in the index and told Search which field held each document’s allowed groups. In this lab, that field was `groupIds`.

When an employee called the agent, Foundry Agent Service passed the employee’s identity along with the search request. Search used their Entra group membership to decide which documents to return. [Lab configuration](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L56-L85) · [How Foundry passes user identity](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/foundry-iq-connect)

## What the search tool returned

I started a fresh conversation for each employee and used the same prompt both times.

> For Evergreen support, give the handbook reference code and the supervisor escalation guide reference code.

Asking the same question twice still leaves room for the agent to run two different searches. I checked the arguments the agent actually sent to the retrieval tool. If they differ between users, the comparison fails.

Here’s what the tool returned in the recorded lab run.

| Signed in as | Document IDs returned |
| --- | --- |
| Support rep | `support-handbook` |
| Supervisor | `support-handbook`, `supervisor-guide` |

The supervisor’s result matters. It shows the escalation guide was indexed and findable with that search. For the rep, the same search returned only the handbook. I also checked the reference codes in each answer and matched both response IDs to their traces. [Verification code](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L277-L322) · [Recorded results](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/cc707a911b5fdc6f64a8cfa0b9d31b6754c8c61a/RELEASE-CANDIDATE.md#L17-L22) · [Reproduce the lab](./screenshot-guide.md)

If an application team told me its assistant respects employee permissions, this is the comparison I’d ask them to show me. Pick a document two employees should both see and a second document only one should see. Run the same search for both, then open the retrieval results alongside the answers.

If you’ve reviewed an internal assistant, could your team pull up the documents returned for a particular employee’s request? I’d be interested in what you had available when you had to make that sign-off decision.
