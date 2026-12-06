---
icon: lucide/download
---

# Install Trigger Designer

!!! warning "Alpha build"

    Trigger Designer `0.1.0-alpha.3` is an **alpha** release for Windows. Expect
    rough edges, and report what you find.

## Download

Go to the [GitHub releases page](https://github.com/AzadKshitij/TriggerEditor/releases)
and open the newest **pre-release** named `v0.1.0-alpha.3`. Download:

- `TriggerDesigner-0.1.0-alpha.3-setup.exe` (the setup program)
- `TriggerDesigner-0.1.0-alpha.3-windows-portable.zip` (the editor and the command line)
- `TriggerDesigner-0.1.0-alpha.3-windows-editor-single-file.zip` (the editor only)
- `SHA256SUMS.txt` (to check the download, see below)

The setup program installs for the current Windows user only and needs no
administrator rights. It asks what to install:

- **Full**: the editor, the command line and the AI tools.
- **Editor only**: just the editor.
- **Command line and AI tools only**.
- **Custom**: choose the parts yourself.

It adds Start menu entries. It can add the `tds` command to your PATH, which is off
by default, and uninstalling removes that PATH entry again.

You can also use one of the two zips instead of the setup program. Unzip it
anywhere you can write to, such as `C:\Tools\TriggerDesigner`, and keep the files
together.

!!! note "What each download holds"

    The portable zip holds the editor (`TriggerEditor.exe`) and the command line
    (`tds.exe`). The single-file zip holds the editor only, as one file, with no
    command line and no AI tools. See [Command line](guide/cli.md) and
    [AI tools (MCP)](guide/mcp-server.md). The short command name is `tds`; the long
    name `trigger-designer-cli` still works.

## Check the download

Open PowerShell in the folder with the files and run this for each file you
downloaded, using its name:

```powershell
Get-FileHash .\TriggerDesigner-0.1.0-alpha.3-windows-portable.zip -Algorithm SHA256
```

The hash it prints must match the line for that file in `SHA256SUMS.txt`. If it does
not match, download the file again.

## First start: the Windows warning

The alpha is **not code-signed**, so Windows may show a warning the first time you
run the setup or start the program.

1. Double-click the setup program, or `TriggerEditor.exe` if you used a zip.
2. If the blue **Windows protected your PC** box appears, click **More info**.
3. Click **Run anyway**.

Windows shows this warning for every unsigned program it has not seen before. It does
not mean the file is known to be harmful. You can check the hash above first.

## Requirements

<div class="grid cards" markdown>

-   :lucide-monitor: **Windows 10 or 11, 64-bit**

    ---

    The alpha ships as a 64-bit Windows build only. There is no Linux or macOS version.

-   :lucide-hard-drive: **About 500 MB free**

    ---

    Space for the program itself. Your data needs its own space, on a drive you can write to.

-   :lucide-memory-stick: **Memory for the files you open**

    ---

    Large files need more memory. See [Limits and performance](guide/limits-and-performance.md).

</div>

## Where your data lives

| What | Where |
|---|---|
| Preferences and themes | `%APPDATA%\Trigger Designer` |
| Log files | `%APPDATA%\Trigger Designer\logs` |
| Run records (audit trail) | Next to each workflow, in a `<name>.runs` folder |
| Optional modules (only if you add any) | `%APPDATA%\Trigger Designer\modules` |

`%APPDATA%` is usually `C:\Users\<you>\AppData\Roaming`. Type `%APPDATA%` into the
Explorer address bar to open it.

The program does not check for updates and does not send data anywhere. The one
exception is an [optional module](guide/optional-modules.md) download that you start
yourself, after a screen that names the source. See
[Security and privacy](guide/security-and-privacy.md).

## Uninstall

If you used the setup program, uninstall Trigger Designer from **Settings > Apps**.
That removes the Start menu entries and takes `tds` off your PATH if you added it.
If you used a zip, delete the program folder.

To remove your settings (and any optional modules) too, delete
`%APPDATA%\Trigger Designer`. Your workflow files and their run records stay
where you saved them. The `.tds` file association may stay after you uninstall;
remove it in **Settings > Apps > Default apps** if you want it gone.

## Known issues

These are current in this alpha. Check the release notes for what has changed.

- **Crash with code `0xC0000409`.** Under some heavy workloads (large files, many
  nodes running at once), the program can close without an error message. Windows
  records the crash as an application fault in Event Viewer. Save your work often and
  note the steps. This is the most important alpha risk.
- **No update check.** Watch the releases page for new versions.
- **No drag of a workflow tab between windows.** Open a second window with
  **File > New Window**, then open the file in it.

Full release notes are on the [GitHub release page](https://github.com/AzadKshitij/TriggerEditor/releases).

## Report a problem

Open an issue with the **Bug report** template:
[new issue](https://github.com/AzadKshitij/TriggerEditor/issues/new/choose).

Give the version, the steps, and the file name of the log in `%APPDATA%\Trigger Designer\logs`.
Do not attach workflow files or data files: they can hold business data. Describe
the shape of the data instead.

For security problems, follow [SECURITY.md](https://github.com/AzadKshitij/TriggerEditor/blob/main/SECURITY.md).
