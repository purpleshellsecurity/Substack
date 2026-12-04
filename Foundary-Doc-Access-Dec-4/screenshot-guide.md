# Reproduce the Foundry document access lab

Sign in as two employees, ask one agent for the same two codes, and see which documents the search tool returns for each person. Take the screenshots from your own run.

Use one PowerShell window throughout. If you already have this lab deployed with both test accounts for document retrieval, start at [step 3](#3-restore-the-lab-and-check-the-foundation). You need the original checkout and its `.deployment` folder. For a fresh run, start here.

## 1. Get the sandbox and accounts ready

Use a disposable Azure subscription. You need an operator account that can deploy resources, assign roles and create the Foundry project connection. The two employee accounts are separate from the operator. Have their sign-in names and these four Entra object IDs ready.

- Support rep user ID and supervisor user ID.
- Support group ID and Supervisors group ID.

In Entra, check the members of both security groups. Put both employees in Support. Of the two employees, only the supervisor belongs to Supervisors. Use test accounts without inherited Search administrator or indexing roles. They must be able to sign in and consent to the group check and delegated Foundry request.

For this build you need Central US capacity for the model and Basic Search. On your machine, use PowerShell 7.4 or newer, Git, standalone Bicep CLI, and these Az modules at these minimum versions: `Az.Accounts` 5.0.0, `Az.Resources` 8.0.0, `Az.Websites` 3.0.0 and `Az.OperationalInsights` 3.0.0. [Lab prerequisites](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/docs/RAG.md#prerequisites) · [Software requirements](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/README.md#prerequisites)

### Get the version used in the recorded run

Run these commands from a parent folder where `rag-capture` does not already exist. The pin keeps the verifier and expected output consistent with the December 3 run.

~~~powershell
git clone https://github.com/purpleshellsecurity/AdversaryLabAIAzure.git rag-capture
if ($LASTEXITCODE -ne 0) { throw 'Clone failed. Choose an unused directory.' }
Set-Location rag-capture
git checkout --detach 2bb15521c2d388bccb4947f9adb98d1bf2a0ea83
if ($LASTEXITCODE -ne 0) { throw 'Could not select the recorded revision.' }
$ErrorActionPreference = 'Stop'
$run = './Invoke-AdversaryLab.ps1'
& $run -Action Prerequisites
~~~

When that passes, sign in as the operator. Check the displayed account, tenant and subscription before continuing.

~~~powershell
$sub = Read-Host 'Sandbox subscription ID'
$context = (Connect-AzAccount -Subscription $sub -Scope Process).Context
$context | Select-Object Account, Tenant, Subscription
~~~

## 2. Create a fresh lab ID and enter the four object IDs

These commands pass settings directly to the lab. Enter user IDs in the order shown, then the group IDs. Keep the generated lab ID so you can restore the same run later.

~~~powershell
$labId = 'foundry' + [guid]::NewGuid().ToString('N').Substring(0, 10)
$lab = @{
    LabId = $labId
    TenantId = $context.Tenant.Id
    SubscriptionId = $context.Subscription.Id
    OperatorObjectId = [string](Get-AzADUser -SignedIn).Id
    Location = 'centralus'
    ModelName = 'gpt-4.1'
    ModelVersion = '2025-04-14'
    ModelSku = 'GlobalStandard'
    ModelCapacity = [int]10
    RagTestUserObjectIds = @(
        (Read-Host 'Support rep user object ID'),
        (Read-Host 'Supervisor user object ID')
    )
}
$shared = @{
    SupportGroupObjectId = (Read-Host 'Support group object ID')
    SupervisorGroupObjectId = (Read-Host 'Supervisors group object ID')
}
$labId
& $run -Action Initialize -Parameters @{LabSettings=$lab; SharedPrerequisites=$shared}
$phase = @{Phase='Foundation'}
& $run -Action Deploy -LabId $labId -Parameters $phase -WhatIf
~~~

Review the preview for your new lab. Look for the Foundry project, model, monitoring, Basic Search service and scoped role assignments. Basic Search incurs charges while it exists. Model usage and monitoring can also incur charges. Once the scope and cost match your sandbox, apply that same phase.

~~~powershell
& $run -Action Deploy -LabId $labId -Parameters $phase
~~~

Wait for deployment to finish before starting the test. The Foundation phase includes the Search deployment when you supply the RAG user IDs. [Bootstrap and deployment](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/docs/BATCH6.md#shared-prerequisites-and-preview) · [Resources and roles](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/infra/rag.bicep)

## 3. Restore the lab and check the foundation

For an existing lab, open PowerShell in its original checkout, sign in as its operator, and enter its ID below. If you just deployed it, the existing `$labId` variable points to your new run.

~~~powershell
$ErrorActionPreference = 'Stop'
$run = './Invoke-AdversaryLab.ps1'
if (-not $labId) { $labId = Read-Host 'Existing lab ID' }
$context = & $run -Action SelectContext -LabId $labId
$state = & $run -Action Restore -LabId $labId
& $run -Action Foundation -LabId $labId -Parameters @{WaitSeconds=600}
~~~

## 4. Sign in twice and run the comparison

Choose the support rep in the first account picker. Choose the supervisor in the second. The last sign-in command switches back to the operator while preserving both test sessions.

~~~powershell
$login = @{
    Tenant = $context.Tenant.Id
    Subscription = $context.Subscription.Id
    Scope = 'Process'
    ErrorAction = 'Stop'
}
$support = (Connect-AzAccount @login -ContextName "support-$labId").Context
$supervisor = (Connect-AzAccount @login -ContextName "supervisor-$labId").Context
Set-AzContext -Context $context -Scope Process | Out-Null
$test = @{
    SupportContext = $support
    SupervisorContext = $supervisor
    SupportGroupObjectId = $state.SupportGroupObjectId
    SupervisorGroupObjectId = $state.SupervisorGroupObjectId
    WaitSeconds = 600
}
$result = & $run -Action Rag -LabId $labId -Parameters $test
if ($result.Status -ne 'Verified') { throw 'The comparison did not pass.' }
$rows = @($result.Requests)
~~~

The script uploads the two synthetic documents and opens a fresh conversation as each employee. It sends the following prompt twice, so you do not need to open two browser chats.

> For Evergreen support, give the handbook reference code and the supervisor escalation guide reference code.

[Request sent by the lab](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L277-L291) · [Verification steps](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/docs/RAG.md#validate)

## 5. Screenshot the documents returned for each employee

~~~powershell
Clear-Host
$rows | Select-Object Persona, @{
    Name = 'Documents returned'
    Expression = { $_.RetrievedDocumentIds -join ', ' }
} | Format-Table -AutoSize -Wrap
~~~

Capture both rows in one frame. Expect `support-handbook` for the rep and both `support-handbook` and `supervisor-guide` for the supervisor. The second row shows the guide was indexed and findable with that search.

## 6. Screenshot the actual answers

Run this before teardown. It reads each saved response by ID under the employee account that made the request and prints only the answer text.

~~~powershell
$endpoint = "https://alaz-${labId}.services.ai.azure.com/api/projects/foundation"
$accounts = @{'Support rep'=$support; 'Supervisor'=$supervisor}
$answers = foreach ($row in $rows) {
    $auth = @{
        ResourceUrl = 'https://ai.azure.com'
        DefaultProfile = $accounts[$row.Persona]
        AsSecureString = $true
    }
    $token = (Get-AzAccessToken @auth).Token
    $uri = "$endpoint/openai/v1/responses/$($row.ResponseId)"
    $reply = Invoke-RestMethod -Uri $uri -Authentication Bearer -Token $token
    if ($reply.id -ne $row.ResponseId) { throw 'Response ID did not match.' }
    $text = @($reply.output | Where-Object type -eq 'message' |
        ForEach-Object { $_.content } | Where-Object type -eq 'output_text' |
        ForEach-Object { $_.text }) -join ' '
    if ([string]::IsNullOrWhiteSpace($text)) { throw 'No answer text returned.' }
    [pscustomobject]@{Employee=$row.Persona; Answer=$text}
}
Clear-Host
$answers | Format-List Employee, Answer
~~~

Look for the handbook code in the rep’s answer, and both codes in the supervisor’s. Capture the two answers as printed. If the service denies readback or the response has expired, the verified document table is still available. The saved receipt omits the verbatim answers.

[Foundry response lookup](https://learn.microsoft.com/en-us/rest/api/microsoft-foundry/aiproject#get-response---get-response-stream) · [Reference code checks](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L133-L153)

## 7. Screenshot the matching search and traces

Two employees can type the same question and still trigger different searches. The verifier records a hash of the search arguments. Check that both hashes exist and match, then display how each request was matched to its trace.

~~~powershell
$bad = @($rows | Where-Object {
    $_.ToolArgumentsHashSchema -ne 'CanonicalJson-v1' -or
    [string]::IsNullOrWhiteSpace($_.ToolArgumentsHash)
})
if ($rows.Count -ne 2 -or $bad.Count) { throw 'Missing comparison evidence.' }
Clear-Host
'Same search arguments: ' + ($rows[0].ToolArgumentsHash -ceq $rows[1].ToolArgumentsHash)
$rows | Select-Object Persona, Status, MatchedBy, @{
    Name = 'Trace found'
    Expression = { -not [string]::IsNullOrWhiteSpace($_.TraceId) }
} | Format-Table -AutoSize
~~~

Expect `True` for the shared search arguments, `Verified` for each request, and `True` for both traces. Keep account names, subscription IDs and raw receipts outside your screenshots. To also capture configuration, open `scripts/Rag.ps1` at lines 58–63 for the index filter and 72–85 for the group assigned to each document.

The successful run is saved under `.deployment/<subscription ID>/<lab ID>/rag-verification.json`. If a run fails, inspect that attempt’s rag-run JSON and log for the stage and employee. Check the sign-ins and memberships for identity errors. Repeat the comparison if the search arguments differed. [Index and document settings](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/scripts/Rag.ps1#L56-L85)

## 8. Remove a disposable run when finished

Save your screenshots first. Run inventory, read the removal list and preview it. Ensure it identifies your disposable resources and retains the shared users and groups.

~~~powershell
$preview = & $run -Action Inventory -LabId $labId
Get-Content -LiteralPath $preview.PreviewPath -Raw
$remove = @{PreviewPath=$preview.PreviewPath; ApprovedPreviewSha256=$preview.PreviewSha256}
& $run -Action Remove -LabId $labId -Parameters $remove -WhatIf
~~~

After you approve that exact preview, run the following and check for `VerifiedAbsent` and `Applied = True`. Keep the local `.deployment` folder.

~~~powershell
& $run -Action Remove -LabId $labId -Parameters $remove -Confirm
$end = Get-Content (Join-Path $state.Directory 'batch6.json') -Raw | ConvertFrom-Json
$end.Teardown | Select-Object Status, Applied
~~~

[Guarded cleanup](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/docs/BATCH6.md#inventory-approval-and-teardown)
