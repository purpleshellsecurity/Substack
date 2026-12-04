# Purple Shell Security PowerShell coding standard

**Status:** Initial baseline  
**Applies to:** PowerShell scripts and modules in AdversaryLabAWS, AdversaryLabAKS, AdversaryLabAIAzure, and future Purple Shell Security projects.

This standard uses Microsoft's PowerShell guidance, the PowerShell Community Style Guide, and PSScriptAnalyzer as its starting points. It is a practical baseline, not a requirement to rewrite working code just to match formatting preferences.

## 1. Naming and layout

- Use approved PowerShell verbs for functions and scripts. Check names with `Get-Verb`.
- Use descriptive PascalCase names: `Get-LabState`, `Test-LabPrerequisite`, `Invoke-LabRagTest`.
- Use full cmdlet and parameter names in examples. Avoid aliases such as `%`, `?`, `select`, and `fl`.
- Use four spaces for indentation. Keep one statement per line.
- Use splatting for commands with several parameters.
- Put reusable functions in modules; keep script entry points focused on input, orchestration, and output.
- Add comment-based help to reusable functions and public entry-point scripts.

## 2. Parameters and input validation

- Use `[CmdletBinding()]` for reusable functions and advanced scripts.
- Give parameters explicit types and mark required inputs as mandatory.
- Validate constrained values with attributes such as `ValidateSet`, `ValidatePattern`, and `ValidateRange`.
- Validate related values together when an attribute cannot express the requirement.
- Prefer named parameters over positional arguments in examples and automation.
- Avoid silently guessing missing tenant, subscription, identity, or resource values.

## 3. Errors and cleanup

- Set `$ErrorActionPreference = 'Stop'` in scripts where a failed operation must stop the workflow.
- Use `-ErrorAction Stop` on critical cmdlets whose errors must enter the script's `catch` path.
- Use `try/catch/finally` when the script must add useful context, record a failure, or release a resource such as a lock.
- Do not catch an error and continue as if the operation succeeded.
- Preserve the original error when rethrowing; do not replace useful exception details with a generic message.
- Use clear, actionable error messages. Do not put access tokens, secrets, raw prompts, or sensitive user data in errors or logs.

## 4. Authentication and secrets

- Use Microsoft-supported authentication flows and least-privilege identities.
- Keep tokens and secrets out of source control, command output, screenshots, and receipts.
- For Az token hand-offs, use `Get-AzAccessToken -AsSecureString` and pass the secure token directly to the supported request cmdlet.
- Keep operator identity, test-user identity, project identity, and backend identity distinct in both code and evidence.
- Never ask learners to paste tokens or client secrets into a script or terminal command.

## 5. Safe changes and output

- Any function that changes cloud resources should support `ShouldProcess` through `[CmdletBinding(SupportsShouldProcess)]`, unless the operation is deliberately delegated to a guarded command that already owns the confirmation boundary.
- Use `$PSCmdlet.ShouldProcess()` before making the change. Support `-WhatIf` and `-Confirm` where appropriate.
- Preview and validate target scope before applying changes. Do not infer ownership from a resource name alone.
- Return structured objects from functions so callers can inspect and reuse results.
- Use `Write-Verbose`, `Write-Information`, and `Write-Warning` for messages with clear purposes. Keep data output separate from status messages.
- Make logs useful for troubleshooting, but sanitize them and avoid recording secrets or unnecessary personal data.

## 6. Testing and static analysis

- Use Pester for PowerShell unit and integration-style tests. Mock Azure and Microsoft Graph calls in offline tests.
- Test successful behavior, expected failures, invalid input, and security-relevant negative cases.
- Run PSScriptAnalyzer on changed PowerShell files. Fix errors and warnings; document any justified suppression with a narrow scope and reason.
- Run the project's full test suite and relevant deployment/template validation before merging.
- Keep offline test results separate from live Azure validation. A passing mock test does not prove that a cloud service behaved as expected.
- Add or update tests whenever a bug is fixed.

## 7. Documentation and learner examples

- Show complete commands in the order they should be run.
- Set the expected Azure context explicitly and tell the learner which account should be signed in.
- Check external command exit codes, such as `$LASTEXITCODE` after Git.
- Use `-ErrorAction Stop` for critical Azure cmdlets in examples.
- Explain what a command changes before asking the learner to run it.
- Include a preview step before resource creation or deletion, and require the learner to inspect the preview.
- Show the expected output and explain what it proves.
- Tell learners what information to keep private in screenshots and logs.
- Do not claim a test passed unless the guide points to the actual evidence produced by that run.

## 8. Review checklist

Before merging PowerShell changes, check:

- [ ] Names use approved verbs and descriptive nouns.
- [ ] Public parameters are typed and validated.
- [ ] Critical operations stop on errors and preserve useful failure details.
- [ ] Secrets and sensitive data are not exposed.
- [ ] Resource changes have an appropriate preview/confirmation boundary.
- [ ] Functions return structured data; status messages do not pollute the data stream.
- [ ] Pester tests cover success and meaningful failure cases.
- [ ] PSScriptAnalyzer reports no unexplained errors or warnings.
- [ ] The relevant offline tests and template checks pass.
- [ ] Live validation is reported separately and accurately.

## References

- [Microsoft: PowerShell scripting best practices](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started)
- [Microsoft: Approved verbs for PowerShell commands](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/rules/useapprovedverbs)
- [PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer)
- [PowerShell Community Style Guide](https://github.com/PoshCode/PowerShellPracticeAndStyle)
