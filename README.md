# Windows Server RDS Learning Path 31 — Validate the RDS Licensing Configuration

**Level:** Intermediate · **Module:** 31/70

## Goal
Validate license-server discovery, activation state, selected mode, CAL compatibility, reporting and event health.

## Setup
1. Open RD Licensing Diagnoser from Server Manager.
2. Verify the deployment discovers the intended license server.
3. Confirm the configured mode matches the entitlement.
4. Confirm Session Host, license-server and CAL versions are compatible.
5. Review available and issued CAL reports.
6. Test an approved user/device connection.
7. Record any evaluation/grace-period state accurately.

```powershell
Get-RDLicenseConfiguration -ConnectionBroker 'RDS01.corp.lab'
Get-Service TermServLicensing
Get-WinEvent -LogName 'Microsoft-Windows-TerminalServices-Licensing/Operational' `
  -MaxEvents 100 -ErrorAction SilentlyContinue
```

## Evidence
Save Licensing Diagnoser, server/CAL version matrix, issued/available reports, mode, events and test connection under `evidence/`.

## Troubleshooting
Warnings commonly result from wrong mode, undiscovered server, inactive licensing service, incompatible CAL version or unavailable entitlements.

## Security and compliance
Do not delete registry keys or reset grace periods. Correct configuration and acquire the required CALs.

## Rollback
Restore only the documented deployment settings; preserve licensing reports for audit.

## References
- https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-client-access-license

## Next
`Windows-Server-RDS-Learning-Path-32-Deploy-an-Internal-RDS-Certificate`
