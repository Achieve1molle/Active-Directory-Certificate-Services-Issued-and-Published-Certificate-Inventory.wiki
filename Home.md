Welcome to the Active-Directory-Certificate-Services-Issued-and-Published-Certificate-Inventory wiki!


This single-page wiki documents `Export-ADCSMultiCAInventory.ps1` for inventorying four Windows Server 2012 R2 PKI servers before an AD CS upgrade. Run the script **locally on each server**. It detects installed AD CS role services and the local CA type, exports issued-request records from a local CA, and inventories templates published by a local enterprise CA.

> **Validation status:** The replacement script has not been run against your target Windows Server 2012 R2 environment. Test it on one server and inspect the results before using its output as an upgrade baseline. It is an inventory tool, **not** a CA backup, private-key export, migration tool, or certification that an upgrade is ready.

## What is collected

| Export mode | Scope |
| --- | --- |
| `Inventory` | Installed AD CS features, local CA identity and type, and CertSvc status. |
| `Issued` | Inventory plus issued requests from the **local CA** (`Disposition=20`), related raw database views, and schema command output. |
| `Templates` | Inventory plus template names published by the **local enterprise CA**, readable AD template attributes, and template ACL entries. |
| `All` | All applicable exports. This is the default. |

A server that hosts Web Enrollment or Online Responder **without a CA** still produces a role inventory but has no local CA issuance database. A standalone CA does not publish AD certificate templates, so the template section is skipped.

### Four-server data model

- **Issued requests are per CA:** run the script on each server that hosts a CA. One CA's database export does not represent certificates issued by the other CAs.
- **Template definitions and ACLs are shared AD objects:** the same template settings can appear in multiple runs.
- **Publication is per enterprise CA:** the CA-to-template mapping identifies which CA publishes each template. Two CAs may publish the same template.
- Keep the server and CA identity columns when comparing or combining exports. Do not treat repeated template definitions as duplicate issuance records.

## Prerequisites

1. Run in **Windows PowerShell 4.0 or later** on each target server. Use Windows PowerShell rather than PowerShell 7 for this Windows Server 2012 R2 workflow.
2. Place `Export-ADCSMultiCAInventory.ps1` in `C:\Script` or adjust the paths below.
3. Use an account with permission to read the local CA database when exporting issued records.
4. For enterprise template exports, install the **ActiveDirectory** PowerShell module and use an account that can read the AD Configuration partition and template security descriptors.
5. Ensure `certutil.exe` is available on CA servers and the output path is writable.
6. Store the results in approved, restricted storage. Requester information, certificate metadata, CA configuration, and ACLs may be sensitive.

For an offline root CA, run the inventory when that server is available. If it is a standalone CA, no AD template export is expected.

## Download and preflight

Save the script as `C:\Script\Export-ADCSMultiCAInventory.ps1`. Before execution, run this parser check in Windows PowerShell:

```powershell
$path = 'C:\Script\Export-ADCSMultiCAInventory.ps1'
$tokens = $null
$errors = $null

[System.Management.Automation.Language.Parser]::ParseFile(
    $path, [ref]$tokens, [ref]$errors
) | Out-Null

$errors
```

**Expected:** `$errors` produces no output. This checks syntax only; it does not verify AD access, CA permissions, or whether this Windows version supports each `certutil` option.

## Run the inventory

Run locally on **each of the four PKI servers**:

```powershell
Set-Location C:\Script
.\Export-ADCSMultiCAInventory.ps1 -Export All -OutputRoot C:\ADCS-Inventory
```

To run only one section:

```powershell
.\Export-ADCSMultiCAInventory.ps1 -Export Inventory -OutputRoot C:\ADCS-Inventory
.\Export-ADCSMultiCAInventory.ps1 -Export Issued -OutputRoot C:\ADCS-Inventory
.\Export-ADCSMultiCAInventory.ps1 -Export Templates -OutputRoot C:\ADCS-Inventory
```

Every invocation creates its own `<Server>_<CA>_<timestamp>` folder beneath the output root. Running `Inventory` and then `All` creates **two** folders. The script may complete while reporting warnings about an individual export; always inspect the results.

## Output files

| File | Meaning |
| --- | --- |
| `ServerAndCAInventory.csv` | Server name, installed AD CS roles, detected CA name/type, CertSvc state, and requested mode. |
| `InstalledADCSRoles.csv` | Installed AD CS features; absent if no matching features are found or role detection fails. |
| `IssuedCertificates_Raw.csv` | Native `certutil` CSV output for issued requests. Preserve and inspect it. |
| `IssuedCertificates_ByCA.csv` | Parsed issued rows stamped with `CAServer`, `CAName`, and `CAType`; created only when a usable Request ID header and rows are found. |
| `RequestCertificateSchema.txt` | Output of the CA database schema command. |
| `ExtensionSchema.txt`, `AttributeSchema.txt` | Output of related schema commands; verify support and review warnings. |
| `Extensions_Raw.csv`, `RequestAttributes_Raw.csv` | Raw related database tables, **not** limited to issued requests. Relate records by Request ID after checking actual headers. |
| `CAPublishedTemplateMapping.csv` | Names of templates published by the local enterprise CA and its AD enrollment object. |
| `PublishedTemplateAttributes.csv` | Readable properties of published AD templates, one value per row; binary values are Base64. |
| `PublishedTemplatePermissions.csv` | Template ACL entries and SDDL visible to the executing identity. |
| `Warnings.txt` | Created when warnings are recorded, including skipped or failed sections. |

**Important:** These are CA database **inventory records**, not individual `.cer` files or private keys. A default issued-request view is not guaranteed to contain every possible database field. The schema and related tables remain separate; the script does not join them into a complete per-certificate record. ACL entries are not a calculated effective-permissions assessment. A failed `certutil` command may leave error text in a file with a `.csv` extension, so inspect its contents before processing it.

## Validate the first server before continuing

1. Confirm the parser check returns no errors.
2. Run `-Export Inventory`; compare `ServerAndCAInventory.csv` with the server's installed roles, CA name/type, and CertSvc state.
3. Run `-Export All` and inspect `Warnings.txt` if present. A skipped section is not a successful export.
4. If the server hosts a CA, open `IssuedCertificates_Raw.csv` and verify it contains a real CSV header and request records. Confirm `IssuedCertificates_ByCA.csv` exists, has the expected CA identity, and contains usable Request IDs. Compare counts with an equivalent filtered view in the CA console.
5. If it hosts an enterprise CA, compare `CAPublishedTemplateMapping.csv` with that CA's published-template list. Spot-check attributes and ACLs against the template objects in AD.
6. Repeat on the remaining servers, preserving each run folder separately. Track which servers host a CA and which host only other AD CS role services.

## Troubleshooting

### Parser errors before the script starts

Run the preflight parser check above. Ensure you downloaded the **replacement** script, not the earlier draft containing the invalid `$schema'` token. Missing-quote and missing-brace errors following that token were cascading parser errors. Do not run a file that fails the parser check.

### No local CA is detected

Verify whether this server hosts the Certification Authority role or only Web Enrollment, Online Responder, or another role service. On a CA server, inspect `Warnings.txt` for detection errors and verify the local CertSvc configuration. The script does not remotely query another server's CA database.

### `IssuedCertificates_ByCA.csv` is missing or empty

Inspect `IssuedCertificates_Raw.csv` and `Warnings.txt`. The attributed file depends on a recognized Request ID column and numeric request rows. Verify CA database permissions, the `certutil` command output, and whether issued requests exist. Do not treat raw error output as certificate data.

### Schema or related-table warnings

`certutil` options and output can differ by Windows version. Review the named raw file and warning; an unsupported command may leave text in a `.csv` file. Extension and attribute views are full related tables, not issued-only subsets.

### Template export is missing

Confirm the CA is an **enterprise CA**, the ActiveDirectory module is installed, AD is reachable, and the account can read template objects and ACLs. The script expects exactly one AD enrollment-service object matching the local CA name and host. A standalone CA or non-CA server correctly skips this export.

### Published template counts differ

Compare the CA-to-template mapping with readable template objects in AD. Investigate missing objects, permissions, replication, or publication data before treating the export as complete.

### No `Warnings.txt` exists

That only means the script did not record a warning. Still verify the expected files, headers, row counts, CA identity, and a sample of records against the CA console.

## Security and limitations

- Do **not** upload production CSVs, CA databases, private keys, certificate material, customer names, or unredacted warnings to a public GitHub repository.
- The script does **not** back up the CA database, private keys, CA configuration, CRLs/AIA, or other AD CS services. Keep the separate backup and upgrade runbooks.
- It does **not** enumerate certificates in client or server certificate stores, calculate effective template permissions, merge all four inventories, or validate an in-place OS/AD CS upgrade path.
- Template attributes cover templates **published by the local enterprise CA**, not every template defined in the forest.
- Review every run's output and warnings before using the data for migration planning.

## Publishing this page

Save this file as `Home.md` in your GitHub wiki, or paste its contents into a wiki page named **Home**. Keep the PowerShell script and repository `README.md` in the main code repository; keep actual inventory results in restricted storage, not in the wiki.

## References

- [Microsoft: certutil command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil)
- [Microsoft: CA type enumeration](https://learn.microsoft.com/en-us/windows/win32/api/certsrv/ne-certsrv-enum_catypes)
- [Microsoft: Enterprise CA publication in AD](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-wcce/ad150321-4b89-4802-8713-6c7a51cc0b84)
- [GitHub: adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)

