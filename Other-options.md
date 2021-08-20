Additional configuration for VSCode-ATT&CK.

## Enable support for other file types

VSCode-ATT&CK is enabled for YAML and Markdown files by default. You enable
support for other file types by adding [DocumentFilters](https://code.visualstudio.com/api/references/vscode-api#DocumentFilter).

To enable support for additional files:

1. Open the Visual Studio Code Settings.
2. Navigate to **Vscode-attack: Applicable Files**.
3. Click **Edit in settings.json** and add your DocumentFilters.
4. Restart Visual Studio Code to apply the changes.

For example, to add support for all Python scripts, for files ending in
`_reports.txt`, and for all unsaved files, add the following DocumentFilters:

```json
{ "language": "python" },
{ "pattern": "*_reports.txt" },
{ "scheme": "untitled" }
```

## Updates to MITRE ATT&CK®

VSCode-ATT&CK automatically uses the latest versions of the [MITRE ATT&CK and CAPEC™](https://github.com/mitre/cti)
datasets. The version number is displayed in the Visual Studio Code Activity
Bar.
