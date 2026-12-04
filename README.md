# Entra Conditional Access and sign-in hunting queries

KQL queries for Microsoft Defender XDR advanced hunting that help you review Microsoft Entra Conditional Access with real sign-in evidence: testing a location restriction for an application, finding the gaps in an existing policy set, and building an inventory of service principal sign-ins.

All queries are read-only. They run in the Defender portal (security.microsoft.com > Hunting > Advanced hunting) with the Global Reader or Security Reader role, against the `EntraIdSignInEvents` and `EntraIdSpnSignInEvents` tables.

## Queries

### 01 - Application location restriction

Use these when you restrict an application (for example a VDI gateway) to approved countries and networks with an "include approved locations" policy plus a "block everywhere else" policy in report-only mode.

| File | What it shows |
|---|---|
| `01-ca-policy-results-for-app.kql` | How each matching policy evaluated for sign-ins to the app, including report-only results |
| `02-app-signins-outside-allowed-countries.kql` | Successful sign-ins from outside the allowed countries - run this before you design the policy |
| `03-report-only-block-impact.kql` | Sign-ins the report-only block policy would stop at go-live, by country, user count and IP |

### 02 - Conditional Access review

| File | What it shows |
|---|---|
| `04-single-factor-from-trusted-locations.kql` | Single-factor sign-ins from trusted named locations, by application - the cost of excluding "All trusted locations" from MFA |
| `05-admin-tools-single-factor-by-logon-type.kql` | The same for admin and privileged tools, split interactive versus non-interactive |
| `06-no-policy-signins-by-account.kql` | Sign-ins where no Conditional Access policy applied, by account |

### 03 - Service principals

| File | What it shows |
|---|---|
| `07-service-principal-inventory.kql` | Every service principal and managed identity signing in, with IPs, countries, resources and last seen |
| `08-service-principals-single-ip.kql` | Application service principals that only sign in from one IP - candidates for a location-locked workload identity policy |

### 04 - Report-only impact (two policies)

Use these before you switch on an include policy (for example "approved locations, require MFA") and its matching block policy together. Each query turns every sign-in into one row with an `IncludeResult` and a `BlockResult` column, so you can see both policies on the same sign-in.

| File | What it shows |
|---|---|
| `09-report-only-users-blocked.kql` | Every user the block policy would stop, and whether they lose access completely or only some of the time |
| `10-report-only-daily-trend.kql` | Sign-ins per day, with the blocks and MFA prompts the two policies would add |
| `11-report-only-signins-by-named-location.kql` | Sign-ins by country and the approved named location they came through |
| `12-report-only-mfa-prompts.kql` | MFA prompts the include policy would add, by error code - 50074 means another policy already required MFA |
| `13-report-only-row-level-export.kql` | One row per sign-in with both results and device details, for export |

## Before you run them

- Set the `let` variables at the top of each query: the application ID, policy names, allowed countries and look-back period.
- `reportOnlyFailure` means the sign-in would have been blocked, or would have failed the grant, if the policy were On.
- After go-live the results change from `reportOnlyFailure` and `reportOnlyInterrupted` to `failure` and `interrupted`. Update the filters before you use the queries to monitor the policies.
- Named locations appear in `NetworkLocationDetails` exactly as they are spelt in the tenant, typos included.
- Paste each query in full. A blank line inside a query stops advanced hunting from running it.
- Single-factor counts include non-interactive token refreshes. Use query 05 to separate them before drawing conclusions about interactive sign-ins.
- Managed identities sit outside Conditional Access. Conditional Access for application service principals needs Microsoft Entra Workload ID Premium and only applies to single-tenant apps registered in your own tenant.

## Author

Seán O'Farrell - [cloud-secure.ai](https://cloud-secure.ai/)

## Licence

MIT - see [LICENSE](LICENSE).
