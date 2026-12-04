# Reproduce the Foundry document access test

This guide shows you how to run the test yourself and take screenshots of the results.

You will use two test accounts:

- A **support rep**, who should only see the support handbook.
- A **supervisor**, who should see the support handbook and the supervisor guide.

Both accounts will ask the same AI agent the same question. You will then check which documents the search returned for each person.

You need a disposable Azure subscription. The lab creates Azure resources that can cost money.

If you already have this lab deployed and still have its original `.deployment` folder, skip to [Step 4](#4-open-your-existing-lab). Otherwise, start at Step 1.

## 1. Get the tools and accounts ready

You need:

- PowerShell 7.4 or newer.
- Git and the Bicep command-line tool.
- These Azure PowerShell modules: Az.Accounts 5.0.0+, Az.Resources 8.0.0+, Az.Websites 3.0.0+, and Az.OperationalInsights 3.0.0+.
- An Azure test subscription where you can create resources and assign roles.
- Three accounts in the same Entra tenant: one account to set up the lab, one support rep, and one supervisor.
- Two Entra security groups: **Support** and **Supervisors**.

Set up the group memberships like this:

| Account | Support group | Supervisors group |
|---|---|---|
| Support rep | Member | Not a member |
| Supervisor | Member | Member |

The two test accounts should not have extra Search administrator or indexing permissions. Those extra permissions could affect the test.

You will need the Entra object ID for each test account and each group. You can find these in the Microsoft Entra admin center.

The supported lab setup uses Central US for Foundry and Azure AI Search. Check that your subscription has model and Search capacity there before you start.

More details: [Lab requirements](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/docs/RAG.md#prerequisites).

## 2. Download the lab

Open PowerShell in the folder where you want the lab files. These commands download the version used for the recorded test.

```powershell
$ErrorActionPreference = 'Stop'

git clone https://github.com/purpleshellsecurity/AdversaryLabAIAzure.git rag-capture
if ($LASTEXITCODE -ne 0) {
    throw 'Clone failed. Choose a folder that does not already exist.'
}

Set-Location -Path 'rag-capture'

git checkout --detach 2bb15521c2d388bccb4947f9adb98d1bf2a0ea83
if ($LASTEXITCODE -ne 0) {
    throw 'Could not select the lab version.'
}

$run = './Invoke-AdversaryLab.ps1'
& $run -Action Prerequisites
```

## 3. Sign in and create a new lab

Sign in with the account you will use to set up the lab. Check that the tenant and subscription are the ones you intend to use.

```powershell
$subscriptionId = Read-Host 'Sandbox subscription ID'

$connectParameters = @{
    Subscription = $subscriptionId
    Scope = 'Process'
    ErrorAction = 'Stop'
}

$operatorSignIn = Connect-AzAccount @connectParameters
$context = $operatorSignIn.Context

if (-not $context) {
    throw 'Azure sign-in did not return a context.'
}

$context | Select-Object Account, Tenant, Subscription
```

Create a new ID for this run and enter the four Entra object IDs when asked.

Enter the IDs in this order:

1. Support rep account.
2. Supervisor account.
3. Support group.
4. Supervisors group.

```powershell
$operator = Get-AzADUser -SignedIn -ErrorAction Stop
if (-not $operator.Id) {
    throw 'Could not read the signed-in operator object ID.'
}

$labId = 'foundry' + [guid]::NewGuid().ToString('N').Substring(0, 10)

$lab = @{
    LabId = $labId
    TenantId = $context.Tenant.Id
    SubscriptionId = $context.Subscription.Id
    OperatorObjectId = [string]$operator.Id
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

& $run -Action Initialize -Parameters @{
    LabSettings = $lab
    SharedPrerequisites = $shared
}

$phase = @{ Phase = 'Foundation' }

& $run -Action Deploy -LabId $labId -Parameters $phase -WhatIf
```

Read the preview. Make sure it is creating resources for this lab and that you understand the possible charges. The Basic Search service, model use, and monitoring can cost money.

If the preview looks right, create the resources:

```powershell
& $run -Action Deploy -LabId $labId -Parameters $phase
```

Wait for the deployment to finish before moving on.

## 4. Open your existing lab

If you just created the lab, keep using the same PowerShell window.

If you are returning to a lab you already deployed, open PowerShell in the original lab folder and sign in as the account that created it. Enter the lab ID when prompted.

```powershell
$ErrorActionPreference = 'Stop'
$run = './Invoke-AdversaryLab.ps1'

if (-not $labId) {
    $labId = Read-Host 'Enter your lab ID'
}

$context = & $run -Action SelectContext -LabId $labId
$state = & $run -Action Restore -LabId $labId

& $run -Action Foundation -LabId $labId -Parameters @{
    WaitSeconds = 600
}
```

Keep the `.deployment` folder created by the lab. It contains the saved settings and test results needed to continue.

## 5. Sign in as the two employees and run the test

The next commands will open a sign-in prompt twice.

- First, sign in as the **support rep**.
- Second, sign in as the **supervisor**.

```powershell
$loginParameters = @{
    Tenant = $context.Tenant.Id
    Subscription = $context.Subscription.Id
    Scope = 'Process'
    ErrorAction = 'Stop'
}

$supportSignIn = Connect-AzAccount @loginParameters -ContextName "support-$labId"
$supervisorSignIn = Connect-AzAccount @loginParameters -ContextName "supervisor-$labId"

$support = $supportSignIn.Context
$supervisor = $supervisorSignIn.Context

if (-not $support -or -not $supervisor) {
    throw 'Both employee sign-ins must complete successfully.'
}

Set-AzContext -Context $context -Scope Process -ErrorAction Stop | Out-Null

$testParameters = @{
    SupportContext = $support
    SupervisorContext = $supervisor
    SupportGroupObjectId = $state.SupportGroupObjectId
    SupervisorGroupObjectId = $state.SupervisorGroupObjectId
    WaitSeconds = 600
}

$result = & $run -Action Rag -LabId $labId -Parameters $testParameters

if ($result.Status -ne 'Verified') {
    throw 'The test did not pass. Check the error before continuing.'
}

$rows = @($result.Requests)
if ($rows.Count -ne 2) {
    throw 'The test did not return results for both employees.'
}
```

The script uploads two sample documents, signs in as each employee, and asks the same question in a separate conversation:

> For Evergreen support, give the handbook reference code and the supervisor escalation guide reference code.

You do not need to type the question yourself. The script sends it for both accounts.

## 6. Take a screenshot of the documents each person received

Run this:

```powershell
Clear-Host

$documentResults = $rows | Select-Object Persona, @{
    Name = 'Documents returned'
    Expression = { $_.RetrievedDocumentIds -join ', ' }
}

$documentResults | Format-Table -AutoSize -Wrap
```

You should see:

| Employee | Documents returned |
|---|---|
| Support rep | `support-handbook` |
| Supervisor | `support-handbook`, `supervisor-guide` |

Take a screenshot showing both rows. This is the main result of the test.

It shows that the search returned only the handbook for the support rep. For the supervisor, it returned both documents.

## 7. Take a screenshot of each employee's answer

Run this while the lab is still deployed:

```powershell
$projectEndpoint = "https://alaz-$labId.services.ai.azure.com/api/projects/foundation"
$employeeContexts = @{
    'Support rep' = $support
    'Supervisor' = $supervisor
}

$answers = foreach ($row in $rows) {
    $tokenParameters = @{
        ResourceUrl = 'https://ai.azure.com'
        DefaultProfile = $employeeContexts[$row.Persona]
        AsSecureString = $true
        ErrorAction = 'Stop'
    }

    $token = (Get-AzAccessToken @tokenParameters).Token
    $responseUri = "$projectEndpoint/openai/v1/responses/$($row.ResponseId)"

    $requestParameters = @{
        Uri = $responseUri
        Method = 'Get'
        Authentication = 'Bearer'
        Token = $token
        TimeoutSec = 45
        MaximumRedirection = 0
        ErrorAction = 'Stop'
    }

    $reply = Invoke-RestMethod @requestParameters

    if ($reply.id -ne $row.ResponseId) {
        throw 'The response ID did not match the saved test result.'
    }

    $answerText = @(
        $reply.output |
            Where-Object { $_.type -eq 'message' } |
            ForEach-Object { $_.content } |
            Where-Object { $_.type -eq 'output_text' } |
            ForEach-Object { $_.text }
    ) -join ' '

    if ([string]::IsNullOrWhiteSpace($answerText)) {
        throw "No answer text was returned for $($row.Persona)."
    }

    [pscustomobject]@{
        Employee = $row.Persona
        Answer = $answerText
    }
}

Clear-Host
$answers | Format-List -Property Employee, Answer
```

The support rep's answer should contain the handbook code. The supervisor's answer should contain both codes.

Take a screenshot showing both answers.

If the response cannot be opened or has expired, keep the screenshot from Step 6. The saved test results contain the document IDs, but do not save the full answers.

## 8. Show that both employees made the same search request

This check helps make the comparison fair. It confirms that the agent used the same search settings for both employees.

Run:

```powershell
$badResults = @(
    $rows | Where-Object {
        $_.ToolArgumentsHashSchema -ne 'CanonicalJson-v1' -or
        [string]::IsNullOrWhiteSpace($_.ToolArgumentsHash)
    }
)

if ($rows.Count -ne 2 -or $badResults.Count -gt 0) {
    throw 'The comparison evidence is incomplete.'
}

$sameSearchArguments = $rows[0].ToolArgumentsHash -ceq $rows[1].ToolArgumentsHash

Clear-Host
"Both searches used the same arguments: $sameSearchArguments"

$traceResults = $rows | Select-Object Persona, Status, MatchedBy, @{
    Name = 'Trace found'
    Expression = { -not [string]::IsNullOrWhiteSpace($_.TraceId) }
}

$traceResults | Format-Table -AutoSize
```

You should see:

- `True` for the same search arguments.
- `Verified` for both employees.
- `True` for both traces.

Take a screenshot of this output too.

A trace is the record that lets you connect an employee's request to what happened inside the application. The test checks that both requests have a matching trace.

You can also show how the lab is set up by opening `scripts/Rag.ps1`:

- Lines 58–63 show where document access filtering is turned on.
- Lines 72–85 show which group is assigned to each sample document.

The full test result is saved in:

```text
.deployment/<subscription ID>/<lab ID>/rag-verification.json
```

If the test fails, read the error first. The lab also saves a run result and a log that show which step failed. Common causes include signing in with the wrong account or using the wrong group IDs.

## 9. Remove the test resources when finished

Take your screenshots before removing the lab.

When you are ready, create a list of the resources the lab plans to remove:

```powershell
$preview = & $run -Action Inventory -LabId $labId
Get-Content -LiteralPath $preview.PreviewPath -Raw -ErrorAction Stop

$removeParameters = @{
    PreviewPath = $preview.PreviewPath
    ApprovedPreviewSha256 = $preview.PreviewSha256
}

& $run -Action Remove -LabId $labId -Parameters $removeParameters -WhatIf
```

Read the list carefully. Make sure it contains only the test resources you intend to remove. The shared test accounts and groups should be kept.

Only after you have checked and approved that exact list, run:

```powershell
& $run -Action Remove -LabId $labId -Parameters $removeParameters -Confirm

$receiptPath = Join-Path $state.Directory 'batch6.json'
$end = Get-Content -LiteralPath $receiptPath -Raw -ErrorAction Stop |
    ConvertFrom-Json

$end.Teardown | Select-Object Status, Applied
```

Look for `VerifiedAbsent` and `True`. Keep the local `.deployment` folder because it contains the record of the run.

More detail: [Lab cleanup instructions](https://github.com/purpleshellsecurity/AdversaryLabAIAzure/blob/2bb15521c2d388bccb4947f9adb98d1bf2a0ea83/docs/BATCH6.md#inventory-approval-and-teardown).

## PowerShell style used in this guide

The commands use the Purple Shell Security baseline: full cmdlet names, named parameters, explicit error handling for important Azure operations, parameter splatting for longer commands, and clear separation between the data being checked and the output shown on screen.

See [PowerShell coding standard](./powershell-coding-standard.md) for the wider project standard.
