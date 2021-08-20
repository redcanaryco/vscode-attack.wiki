Automatically insert MITRE ATT&CK® IDs, names, and links.

## Usage

On Windows, you can invoke autocomplete by typing **Control-Space**.

On macOS, autocomplete is bound to either **Control-Space** or
**Option-Escape**.

## Example

Type "Deobfusc" and invoke autocomplete to insert information about
[T1140 Deobfuscate/Decode Files or Information](https://attack.mitre.org/techniques/T1140).

[[https://github.com/redcanaryco/vscode-attack/blob/main/images/autocomplete.gif|alt=autocomplete]]

## Configuration

To change what snippets autocomplete inserts by default:

1. Open the Visual Studio Settings.
2. Navigate to **Extensions > MITRE ATT&CK > Completion Format**.
3. Select your preferred format from the drop-down menu.

To enable autocomplete for groups, mitigations, or software:

1. Open the Visual Studio Settings.
2. Navigate to **Extensions > MITRE ATT&CK**.
3. Check the boxes under the settings you want to enable.

   💡 **Tip:** You can also disable autocomplete for tactics and techniques.
