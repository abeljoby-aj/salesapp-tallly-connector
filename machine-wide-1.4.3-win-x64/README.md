# Connector 1.4.2 graphical installation

Use the full **SalesApp-Connector-win-x64.zip**. Extract it to a trusted folder, leaving the `payload` folder beside `ConnectorSetup.exe`. Open **ConnectorSetup.exe** and approve Windows UAC. The local test build is unsigned. Publish a signed, timestamped Setup EXE in the verified package before distributing it to a client.

## Installation and upgrade

- New PC or replacement of a Windows connector that already uses `NT SERVICE\SalesAppTallyConnector` — select **Install / upgrade**. Setup stages and checks the payload, safely drains a supported running service, registers the service for automatic start, preserves protected settings and credentials, and puts Connector Manager on the desktop and Start Menu. The new worker begins with Master Sync, Order Sync and heartbeat disabled. The first **Save & Apply** starts or restarts it.
- A 1.4.x installation can also be removed using **Uninstall** in the extracted Setup. This keeps ProgramData settings and credentials for future installers. An in-place upgrade is simpler when keeping the same PC and company.
- A connector running under a personal or other Windows account must be removed through its original installer or retired by an administrator. Setup refuses to take over an unexpected account. If an older service cannot confirm its pause state, use its original Manager to stop it safely and retry the upgrade.
- After upgrading, reopen Manager from the new desktop or Start Menu shortcut.

## Production SalesApp environment

Use Production in Vercel. Paste keyring JSON directly as the value, without outer shell quotes. Environment edits apply to a new deployment. [Vercel environment variables](https://vercel.com/docs/environment-variables)

| Variable | Cutover action and value |
| --- | --- |
| `TALLY_CONNECTOR_ENABLED` | Retain or set `true` to expose the connector API. |
| `TALLY_CONNECTOR_KEYS` | Add a server-only secret when switching to individual credentials. JSON maps connector IDs to `current`, `companyName` and `companyGuid`. Optional `previous` is for rotation only. Omit the entire variable while any legacy-signature connector still needs access. An empty value does not enable legacy fallback. |
| `TALLY_CONNECTOR_SHARED_SECRET` | Retain the existing raw secret during the server-first transition. Remove it from the production environment when switching to the v2-only keyring after all required workers are ready. |
| `TALLY_MASTER_AUTHORITY` | Retain the existing value. Use `true` for the existing Tally-first catalog ownership workflow. The Manager's Master Sync switch controls whether the worker sends snapshots. |
| `TALLY_ORDER_SYNC_ENABLED` | Keep `false` for first verification. Set `true` only if Order Sync is approved and configured. Manager must also enable Order Sync. |
| `TALLY_ORDER_MAX_ATTEMPTS` | Retain the current value if configured. Valid decimal integers are `1`–`50`. Default is `8`. |
| `TALLY_INTEGRATION_ENABLED` | Keep `false`. This is the legacy export flag. |
| `TALLY_COMPANY_NAME`, `TALLY_SALES_LEDGER` | Legacy manual-export settings. The connector uses the Manager fields. No change is required for this upgrade. |

Keep the existing non-connector environment, including `DATABASE_URL`, `AUTH_SECRET`, `AUTH_URL` and `WEBAUTHN_RP_ID`. This release adds no database migration.

### Individual connector credentials

1. Choose a unique Connector identifier such as `office-01`. Use 1–100 ASCII letters, digits, dots, underscores or hyphens.
2. In Manager, select the intended Tally company first. In **Set shared secret**, click **Generate** for a 64-character hexadecimal secret, **Copy secret** to enter it in the private server configuration, then **Protect secret** on the PC. Use a different secret for each connector ID. Clear the clipboard after use.
3. Replace the placeholders in this example. The JSON key is the Manager identifier. Use the exact Tally name and GUID filled in by discovery.

```json
{"office-01":{"current":"<64-character generated secret>","companyName":"<exact Tally company name>","companyGuid":"<discovered company GUID>"}}
```

For a later rotation, put the replacement in `current` and the existing key in `previous`, deploy the configuration, protect the replacement on that PC, verify it, then remove `previous` in a new deployment.

## Manager settings

| Manager field | Value |
| --- | --- |
| SalesApp URL | Required. The canonical HTTPS origin matching production `AUTH_URL`, without an API path. |
| Tally XML endpoint | Required. Same PC default `http://127.0.0.1:9000`. Remote endpoints require trusted HTTPS. |
| Exact Tally company name and Pinned company GUID | Required for the scoped rollout. **Find Tally companies** is new and fills both fields. Test against the open, intended company. |
| Connector identifier | Existing field. Required to match a keyring entry exactly. |
| Set shared secret | Existing DPAPI workflow. **Generate** and **Copy secret** are new. Protect the exact value in the keyring. |
| Debtor root group | Existing. Start with `Sundry Debtors` unless the company uses a different root. |
| Order sales ledger | Existing. Required when enabling orders. Enter the exact existing sales ledger name. |
| Order stock location | Existing. Enter the exact Tally stock location when required for the site's order workflow. Otherwise leave blank. |
| Master interval, Order interval | Existing. Defaults `900` and `30` seconds. Allowed ranges `30`–`86400` and `10`–`86400`. |
| Tally timeout, SalesApp timeout, Order attempt budget | Existing. Defaults `40`, `20` and `180` seconds. Allowed ranges `1`–`60`, `5`–`150` and `30`–`240`. |
| Enable Master Sync, Enable Order Sync, Enable remote health reporting | Existing. Start with all off, then enable the intended features after testing. |

## Cutover and verification

1. Deploy the hardened SalesApp API first, keeping the current shared-secret mode while the old worker needs it. Keep Order Sync off during the cutover.
2. Run graphical Setup. On the intended PC open TallyPrime, open the company and use Manager's **Find Tally companies**. Select the exact company. Set the SalesApp URL, Connector identifier and other fields.
3. Generate and protect the individual secret. Add the keyring entry and deploy the Production environment change after all required workers are v2 ready. When moving a single worker, this is the same PC already staged with all switches off.
4. Click **Test Tally** and **Test SalesApp**. Both use the values currently shown in Manager and do not run the sync workers. Leave the switches off and click **Save & Apply**, then **Refresh health** to verify service startup.
5. Enable approved features in steps. For Master Sync, enable it and optionally remote health reporting, click **Save & Apply**, and inspect the Windows Manager and SalesApp **Admin > Tally Sync**. Enable Order Sync separately only after confirming the company, ledger, stock location, and pending queue. Keep the old deployment and installer available until staging confirms normal operation.

The graphical and worker regression suites use synthetic data. Actual elevated SCM registration, automatic upgrade stop, service restart, and reboot recovery require acceptance on a staging Windows PC.

## Verification evidence

The self-contained win-x64 ZIP contains ConnectorSetup.exe and the payload with Connector.exe, ConnectorManager.exe and default settings. SHA-256 is `DEFD453D0A4C2947B39DC887DDB4FC001DA43BC687BE2F36C6320B9D49CBFAF9`. Release builds and worker and WinForms smoke tests passed. The packaged worker discovered two synthetic Tally identities without a preselected company, accepted the matching GUID and rejected a mismatched GUID. It also authenticated to the local SalesApp API with machine DPAPI and v2 HMAC. The API fixture used disposable PostgreSQL. Setup, restart and rollback were not exercised against an installed Windows service.

## Connector 1.4.3 installation repair

Use the full 1.4.3 ZIP from the connector releases directory. Extract it with the payload beside ConnectorSetup.exe. Close open Manager windows, launch the extracted Setup, accept UAC, and choose **Install / upgrade / repair**. For an existing virtual-account installation, this is an in-place upgrade. Keep the protected configuration and secret. The new workers remain disabled until **Save & Apply** enables them. Open Manager from the new Desktop or Start Menu shortcut and run Test Tally and Test SalesApp before enabling any workers. If the secret test fails, protect the existing configured secret again through Manager and retry the test. Server-side environment settings are unchanged from 1.4.2.

For removal, use **Uninstall** in the extracted Setup. If Setup reports files in use, close older Manager windows and rerun Uninstall. ProgramData settings and the secret are retained. If Setup rejects an unexpected owner or writable ACL, keep the existing files for an administrator to review. The repair path only accepts trusted settings and secrets, including files owned by the same elevated administrator when their ACL already restricts access.

The two shortcuts were read from the affected PC. Both targeted the registered 1.4.2 Manager in Program Files and the non-elevated diagnostic account received Access is denied opening that executable. The 1.4.2 installer granted access to Administrators, SYSTEM and the service, leaving no launch access for standard users before UAC. Version 1.4.3 grants read and execute on the launcher and its containing directories without granting access to ProgramData or worker payloads. Protected writes assign Administrators ownership and a restrictive explicit ACL before publishing each setting or secret. The .NET Application log identified a protected-secret startup failure. The underlying live secret ACL and decryption could not be inspected without elevation. The new service keeps monitoring available with workers off when the credential cannot be read.

The 1.4.3 ZIP is unsigned. Elevated installation, actual shortcut launch, service-account operation, repair, uninstall, and reboot have not been exercised in this investigation. The installed connector was inspected read-only.

The 1.4.3 Release builds and self-contained package completed. Packaged probes on Windows accepted disabled configuration without a credential and rejected enabled configuration with a missing credential. ZIP SHA-256 is 1877CC0C90DEB671026B443ED17A884384B27B675ED111376535CB4581579FCD. Packaging used cached dependencies because the sandbox could not refresh NuGet advisory data.
