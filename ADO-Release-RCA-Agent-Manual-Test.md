# Azure DevOps Release-Failure Agent — Manual Test Guide

## 1. Is this the same implementation built in Azure-AI-Try?

Yes, this agent is the new, separate implementation of the earlier Azure DevOps failure-analysis work.

It is built in:

`C:\MyWorkspace\ABB-IAPCP-CPM-Release-Agent`

It applies the evidence and reporting requirements established during the earlier Azure-AI-Try work, but it does not modify or enhance earlier HTML reports. No reference report or reference-release data is needed when running the agent: its built-in renderer creates the report from the requested release's live Azure DevOps data.

The agent now has a working end-to-end live collection path for release metadata, environments, failed tasks, supplied test-run results, reporting, verification, comparison, and interruption analysis.

Currently working:

- Read-only Azure CLI authentication.
- Allow-listed Azure DevOps read operations.
- Release metadata retrieval.
- Finding schema and evidence-gap handling.
- Deterministic rule classification.
- Rule and finding-ID hashing.
- Fresh HTML, JSON, and CSV renderer.
- Failure findings appear before supporting evidence, build-input, environment, and execution-coverage sections.
- Environment-level category counts are included in the environment inventory instead of a separate duplicate category matrix.
- Generated environment coverage is checked against the live release inventory; the reference report does not supply expected findings or counts.
- Cross-release and agent-interruption modules.
- Verification and cleanup controls.
- Sanitized fixtures.

In single-release mode, the agent reads each attached build artifact, retrieves the live build URI, discovers associated test runs, and fetches paginated results. No test-run ID needs to be supplied. Repeated `--test-run-id` options are supplemental; IDs not discovered from the target release's attached builds are flagged as unverified and cannot support release pass-rate claims.

If an attached build, run list, or result page cannot be read, the run record and report show the specific evidence gap; the CLI returns `incomplete` when evidence retrieval is incomplete.

Large log/agent evidence collection requires explicit approval and is documented as an evidence gap until supplied.

## 2. Before testing

Open PowerShell.

Verify Python:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe --version
```

Verify Azure CLI:

```powershell
az account show --query "{subscription:id,tenant:tenantId,state:state}" -o table
```

Do not display or copy an access token, PAT, Authorization header, or secret.

## 3. Open the agent directory

```powershell
Set-Location C:\MyWorkspace\ABB-IAPCP-CPM-Release-Agent
```

Run unit tests:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m unittest discover -s tests -p "test*.py"
```

Expected result:

- All available tests pass.
- No Azure DevOps mutation occurs.

## 4. Check the CLI

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m ado_rca_agent --help
```

Confirm the following options are present:

- `--org`
- `--project`
- `--release-id`
- `--mode`
- `--earlier-release-id`
- `--task-id`
- `--job-id`
- `--output`
- `--dry-run`
- `--json`
- `--get-release`
- `--test-run-id`

## 5. Test live read-only release metadata

Use release 22786 as the initial test:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m ado_rca_agent `
  --org "https://dev.azure.com/ABB-IAPCP-CPM" `
  --project "cpmPlus" `
  --release-id 22786 `
  --get-release `
  --json
```

Expected result:

- Status: `ok`
- Release ID: `22786`
- Release name is returned.
- Release status is returned.
- Environment count is `14`.

Run the analysis without supplying test-run IDs; associated runs are discovered automatically:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m ado_rca_agent `
  --org "https://dev.azure.com/ABB-IAPCP-CPM" `
  --project "cpmPlus" `
  --release-id 22786 `
  --mode single `
  --output "C:\MyWorkspace\ABB-IAPCP-CPM-Release-Agent\runs\manual-22786" `
  --json
```

Expected result: the JSON and generated report list attached build IDs, discovered run IDs, queried result totals/outcomes, and any discovery or retrieval gaps. Use `--test-run-id <id>` only when you intentionally want to query additional evidence; an ID not discovered from the target release's attached builds will be marked unverified.

If authentication or access fails:

- Confirm `az account show` succeeds.
- Confirm Azure DevOps access is available.
- Do not paste credentials into the command or source files.

## 6. Test write-call rejection

Run the unit test suite; the ADO client tests must prove that PATCH and unsupported POST calls are rejected.

Run only the ADO client tests:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m unittest tests.test_ado_client
```

If this module name is not discovered directly on your environment, run the complete suite from the project directory.

Expected behavior:

- GET read operations are allowed.
- POST is allowed only for read-oriented test query operations in the allow-list.
- PATCH, PUT, DELETE, and unsupported POST calls are rejected.
- No queue, rerun, cancel, approve, create, update, or delete operation exists.

## 7. Test bearer-token redaction

Run the complete unit suite. It includes a regression test proving that a bearer Authorization header is fully redacted.

Do not deliberately print real credentials in the test output.

Expected result:

- Test suite passes.
- Generated run records contain no credential values.
- No bearer token or Authorization header remains in generated test text.

## 8. Test the report renderer

The report renderer produces live HTML/JSON/CSV reports and is verified with unit coverage. Test-run and environment mappings remain evidence-dependent.

Run the report tests:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m unittest tests.test_report
```

Expected behavior:

- Fresh HTML is generated in a temporary test directory.
- JSON and CSV outputs are produced.
- Search, filter, reset, drill-down, and CSV controls are represented.
- No external stylesheet or script dependency is used.

## 9. Test cross-release and agent-interruption modules

Run:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m unittest tests.test_compare tests.test_interruption
```

Expected behavior:

- Missing method data remains a missing-item gap.
- Exact recurrence is not inferred without matching method and error evidence.
- Agent interruption states direct and unprovable causes separately.
- No unsupported root cause is invented.

## 10. Verify live-release scope

The requested Azure DevOps release is the source of truth for release metadata, environment inventory, task evidence, and any supplied test results. No report file is required as input. Release 22786 was an example used to communicate desired report presentation; its finding IDs, counts, and release data are not runtime inputs and are not acceptance expectations.

The generated report and run record should show that:

- The release ID matches the requested target.
- The environment inventory matches the live release metadata, including environments without findings.
- Every finding belongs to the target release and any mapped environment exists in that release.
- Missing test-run, task, method, or environment details are reported as evidence gaps rather than inferred from another release.
- The failure list precedes lower-priority supporting sections; evidence coverage, build inputs, environment outcomes/category counts, and execution coverage/test-rate limitations appear afterward.
- Category counts are integrated into the environment inventory; there is no duplicate category-by-environment matrix.

All report data and validation expectations must come from the live target release and the evidence collected for that run.

## 11. Test cleanup

The cleanup command requires an existing run ID:

```powershell
C:\Users\INMARAN8\AppData\Local\Programs\Python\Python312\python.exe -m ado_rca_agent `
  --output "C:\MyWorkspace\ABB-IAPCP-CPM-Release-Agent\runs" `
  --cleanup-run "<run-id>"
```

The cleanup process will block or require `--approve-cleanup` for temporary evidence directories.

Do not approve deletion outside the agent's declared output directory.

## 12. Current limitations

The main remaining limitations are evidence-source dependent:

- Test-run discovery depends on the target release publishing attached build artifacts and the signed-in identity having read access to builds and test runs.
- Full environment-to-method mapping may need release logs when test records do not publish that mapping.
- Registered agent names and hostnames may be unavailable.
- Large log and archive downloads require explicit approval.
- Raw event and infrastructure telemetry is normally outside Azure DevOps release/task records.

## 13. Expected overall status

**Framework and components:** implemented and testable.

**Live single-release collection:** implemented and verified.

**Test-result collection:** automatically discovers test runs from the target release's attached builds and fetches paginated results; explicit run IDs are optional.

**Cross-release comparison:** implemented and verified.

**Agent-interruption RCA:** implemented and verified.
