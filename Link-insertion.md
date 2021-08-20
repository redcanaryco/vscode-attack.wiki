Insert a Markdown link to the MITRE ATT&CK® website.

## Usage

To insert a link, right-click an ATT&CK ID or name and select
**ATT&CK: Insert link to ATT&CK website**.

You can also insert a link by highlighting an ATT&CK ID or name, opening the
Command Palette, and typing "ATT&CK: Insert link to ATT&CK website".

👉 **Note:** Multi-word names must be fully highlighted in order to insert a
link.

## Example

Highlight "Obfuscated Files or Information" and insert a link to produce the following text:

```markdown
[Obfuscated Files or Information](https://attack.mitre.org/techniques/T1027)
```

[[https://github.com/redcanaryco/vscode-attack/blob/main/images/insertlink.gif|alt=insert_link]]

## Configuration

If autocomplete is enabled for groups, mitigations, or software, link insertion
is also enabled. See [Autocomplete: Configuration](https://github.com/redcanaryco/vscode-attack/wiki/Autocomplete#Configuration).
