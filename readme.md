# PCREsearch NG

![config](2026-12-09%2022_53_28-PCREsearchConfig64.png)

Current project version: **1.2.2**. All project-built Windows EXEs and DLLs
(including the WDX files) contain file and product version `1.2.2` in their
Windows resources; the numeric version is `1.2.2.0`. Third-party converters
keep their manufacturer's version. The version is maintained centrally in
`CMakeLists.txt` and applied to both architectures and runtime variants.

PCREsearch NG is a content plugin (WDX) for **Total Commander on Windows**.
It uses regular expressions to extract information from files and expose it
as custom columns, plugin search conditions, and file comparison results.

It is a new implementation of PCREsearch using **PCRE2**, with support for
existing PCREsearch INI files and replacement expressions. It includes a
configuration editor for creating fields and testing expressions.

This is a development build. Compatibility has been tested against the original
plugin, but identical results for every legacy expression or document format
are not guaranteed.

## What you can do

- Check whether a pattern occurs in a file, count matches, or count distinct matches.
- Extract the first match or combine matching text using a replacement expression.
- Inspect text encoding or search a filename instead of file contents.
- Compare files by their regex matches in Total Commander's Synchronize directories dialog.
- Extract text from documents through an optional xdoc2txt or Oracle Outside In installation.
- Test fields with sample text or real files and inspect capture groups in the configuration editor.

## Choose the correct download

Choose the architecture of **Total Commander**, not just the architecture of Windows.

| Total Commander | Plugin | Configuration editor |
|---|---|---|
| 64-bit | `PCREsearchNG.wdx64` | `PCREsearchConfig64.exe` |
| 32-bit | `PCREsearchNG.wdx` | `PCREsearchConfig32.exe` |

Two runtime variants are available:

- **Static runtime:** our plugin and tools do not require a separate Microsoft Visual C++ Redistributable.
- **Dynamic runtime:** requires the matching x64 or x86 Microsoft Visual C++ v14 Redistributable.

Both variants have the same features and filenames. External tools such as
xdoc2txt, Oracle libraries, and installed IFilters may have their own runtime
requirements, even when you use the static plugin build.

## Installation

1. Extract the matching Windows build into a dedicated plugin folder.
2. In Total Commander, open **Configuration → Options → Plugins**.
3. Open the configuration for **Content plugins (.WDX)**, choose **Add**, and
   select `PCREsearchNG.wdx64` or `PCREsearchNG.wdx` from that folder.
4. Open the matching configuration editor and set up your fields, or use an
   existing `PCREsearch.ini` as described below.
5. Add the plugin's fields to a custom column view or select them in the
   Plugins tab of Total Commander's file search dialog.

The registered filename must match the DLL you actually installed. An old
registration for `PCREsearch.wdx` does not automatically point to a file named
`PCREsearchNG.wdx`.

Keep these files together as needed:

| File | Purpose |
|---|---|
| `PCREsearchNG.wdx64` or `PCREsearchNG.wdx` | Required plugin for your Total Commander architecture. |
| `PCREsearchConfig64.exe` or `PCREsearchConfig32.exe` | Optional configuration editor. |
| `PCREsearchConfig_preview32.exe` / `PCREsearchConfig_preview64.exe` | Required for previews in the configuration editor; not needed for normal WDX use. |
| `PCREsearchNG_oit32.exe` / `PCREsearchNG_oit64.exe` | Required only when using Oracle Outside In. |
| `PCREsearch.Sample.ini` | Example configuration, also used as a fallback. |
| `PCREsearchNG_default.ini` | Reference containing supported settings and defaults; not loaded automatically by the plugin. |

The editor, preview helper, WDX, and OiT helper must belong to the same
architecture and build. Keep 32-bit and 64-bit tool sets in separate folders:
the helper filenames are identical in both builds.

When updating, close Total Commander and the configuration editor before
replacing binaries. Keep a backup of your existing INI; do not replace it
with the sample configuration unless you intend to start over.

## Configuration and a first example

The plugin looks for its configuration in this order:

1. `PCREsearch.ini` next to the WDX file.
2. The INI path supplied by Total Commander, if the adjacent file is absent.
3. `PCREsearch.Sample.ini` next to the WDX file.

For a first setup, copy the sample to `PCREsearch.ini` and edit that copy, or
create your own configuration with the editor. The plugin does not read
`PCREsearchNG_default.ini` as a runtime fallback.

This minimal configuration extracts numbers:

```ini
[PCREsearch]
regexcount=1
regex1name=Numbers
regex1=(\d+)
regex1type=3
regex1flags=0
regex1replace=$1;
```

For text such as `Invoice 123, item 456`, the result is `123;456;`.
Save the configuration as `PCREsearch.ini` next to the plugin, then restart
Total Commander to load the changed field definitions.

Each field also has an optional **Filename (regex)**. It matches the base
filename including its extension, never the directory path. Leave it empty to
allow every filename. For example, `\.pdf$` limits the field to PDF names;
`^(invoice|receipt).*\.pdf$` restricts it further. Matching follows the global
case-sensitivity setting and permits a match anywhere unless anchored with `^`
and `$`. If the name does not match, the WDX returns an empty field before
opening or converting the document. Invalid expressions are rejected by the
editor; an invalid expression read from an INI produces a WDX file error.
For comparisons both filenames must match. A preview with test text and no
selected file uses the temporary filename `preview.txt`; the Converter text
tab remains available to inspect any selected file independently.

The optional INI key is `regexNfilenamefilter` (default empty). This is an NG
extension; older plugin versions ignore it, so use matching plugin and editor
builds. Existing configurations remain unchanged.

For an optional literal separator between multiple results, enter it under
**Between matches**. For example, use replacement `$1` and separator `, ` to
produce `1, 2, 3` without a trailing comma. The separator is used for result
text fields (type 3); first-result and other field types are unchanged. If the
separator is empty, legacy output stays unchanged. Existing suffixes in the
replacement still appear on every match; remove them if they are not wanted.

The optional INI key `regexNseparator` stores the separator as a quoted string,
for example `regex1separator=", "`. The editor quotes literal backslashes and
double quotes when it saves. Old configurations without the key keep their
original behavior.

Each field uses a numbered group of settings: `regexN`, `regexNname`,
`regexNtype`, `regexNflags`, and `regexNreplace`.
`regexcount` activates slots **1 through N**; higher stored slots remain inactive.
New and duplicated fields in the editor are initially outside the active
range, so increase the active slot count when you want to use them in Total Commander.
Empty expressions are disabled by default.

### Field types

| Type | Result |
|---|---|
| `-1` | Detected text encoding. |
| `0` | Boolean: whether a match exists. |
| `1` | Number of matches. |
| `2` | Number of distinct matches. |
| `3` | Combined result text using the replacement expression. |
| `4` | First result using the replacement expression. |
| `5` | Random string constrained by the expression. |
| `6` | Average match length. |
| `7` | Regex-based file comparison for Synchronize directories. |
| `8` | Legacy average string pitch, retained for compatibility. |

### Field flags

Flags are added together. For example, `17` combines `1` and `16`.

| Value | Meaning |
|---|---|
| `1` | Use the OEM/DOS code page for the applicable non-Unicode input. |
| `2` | Disable Unicode character properties. |
| `4` | Allow empty matches. |
| `8` | Search only the encoding analysis buffer. |
| `16` | Disable the document filter for this field. |
| `32` | Compare match text without case sensitivity; applies to file comparison. |
| `64` | Search the filename instead of file contents. |
| `128` | For result text (type `3`), output each distinct replacement result once. |

`128` is an NG extension. Comparison is exact and case-sensitive after
replacement; the order of first occurrence is retained. For example, results
`1`, `1`, `2` with separator `, ` become `1, 2`. Other field types are
unchanged. Use matching WDX, editor and preview builds.

The editor saves the selected left and right preview files in the current INI
as `LeftFile` and `RightFile` in `[PCREsearchConfig]` when you save it. Clearing
either file selection saves an empty value.

### Replacement expressions

The plugin retains the original PCREsearch replacement syntax, including:

| Expression | Output |
|---|---|
| `$0` | Whole match. |
| `$1` … `$99` | Capture group. |
| `\x20` | A space character. |
| `\xM0` / `\xm0` | Match counter starting at zero / one. |
| `\xL0` / `\xl0` | First / last line number of the match. |
| `\xO0` / `\xo0` | Match byte offset in hexadecimal / decimal. |
| `\xNN` / `\xNn` | Full file path / filename. |

The configuration editor's **Help** tab includes the full replacement reference.
See [the default configuration](PCREsearchNG_default.ini) for global settings,
including case sensitivity, file size limits, caching, and external filters.

## Configuration editor

Run the editor matching your WDX architecture. Use the **English** button to
switch the interface to English if it starts in German. Tabs follow the selected
light/dark theme, including their background and text.
The editor opens centered in the work area of the monitor containing the mouse
pointer. Its outer height is limited to 890 pixels, or the available work-area
height if smaller. Global options rearrange to fit the available height.

- **Fields:** edit the name, expression, replacement, type, flags, and active range.
  The **Tools / reload** menu provides grouping, quoting, font selection,
  field defaults, and reload commands. Field names and replacement expressions
  use single-line editors; hover over a field flag for an explanation. Enter
  sample text or select files, run a preview, and navigate matches and capture
  groups. In a compact window, use **Test view** and **Edit field** to switch
  between testing and editing controls.
- **Global options:** view and change all global settings, including converter paths.
- **Filters & file types:** assign document extensions to a converter. The page
  explains `xdoc`, `xdoc|i`, and `oit`, including IFilter requirements. `i` alone
  is not a converter value. Use **Add file type**, enter an extension without
  the dot, select the converter and click **Apply**. Select an existing rule
  to edit it or use **Delete file type** to remove it. **Save** writes the INI;
  **Undo** can restore a deleted rule. Deleting a rule does not delete files.
- **Converter text:** inspect document text before matching, show whitespace,
  and export UTF-8 text.
- **Diagnostics / INI:** inspect the current configuration text.
- **Help:** read the regex and replacement references, with chapter headings,
  highlighted code/options, and fixed-width syntax columns.

The result/diagnostics pane displays the actual WDX result first, followed by
the WDX type and engine details on separate lines. If a separator is configured
but the preview cannot confirm that the WDX supports it, the pane asks for the
matching WDX and preview helper. Keep the editor, helper and WDX from the same
build together; the editor uses the WDX beside it for preview.

Press **F5** to preview. Without a selected file, the editor uses the test text.
For comparison fields, select both files. Capture results are shown in pages
of 100 matches; use **Next match** at the end of a page to continue.

Previews run in a separate process with a private configuration snapshot.
They use the actual WDX and do not require saving your edited INI first.
The preview helper is started automatically; do not launch it yourself.

Use **Save** or **Save As** to write changes. The editor preserves comments,
unknown settings, inactive fields, and the original encoding where possible.
Saving an existing file creates a uniquely named `.bak.*` backup. If another
program changes the file, reload it or use Save As instead of overwriting it.
Saving requires write permission to the destination folder.

Common shortcuts: **Ctrl+O** open, **Ctrl+S** save, **Ctrl+Shift+S** save as,
**Ctrl+Z / Ctrl+Y** undo / redo, **F5** preview, and **Esc** cancel a running preview.

## Optional document converters

Ordinary text and filename searches do not require a converter. To search the
text inside documents, install a converter separately and add extension rules.

### xdoc2txt and IFilter

Obtain xdoc2txt from its [manufacturer](https://ebstudio.info/home/xdoc2txt.html).
For automatic selection, place the manufacturer's 32-bit executable next to the
plugin as `xdoc2txt32.exe` and the 64-bit executable as `xdoc2txt64.exe`.
Both can share the same plugin directory. Renaming a file does not change its
architecture.

The WDX, preview and Converter text tab use this selection order:

1. A nonempty `Xdoc2txtPath` takes priority, using exactly that executable.
2. With an empty setting, a 32-bit process uses `xdoc2txt32.exe`; a 64-bit
   process uses `xdoc2txt64.exe`, next to the plugin.
3. If the matching filename is absent, `xdoc2txt.exe` in the same directory
   remains available as a compatibility fallback. The opposite architecture's
   numbered filename is never selected automatically.

If an explicitly selected executable or an existing numbered executable fails,
no other converter executable is tried. The existing document-filter failure
setting still controls whether WDX searches the raw document instead.
A shared nonempty `Xdoc2txtPath` applies to both architectures; leave it empty
for automatic selection. Alternatively, set an explicit path:

```ini
[PCREsearch]
Xdoc2txtPath=C:\Tools\xdoc2txt\xdoc2txt.exe

[PCREsearch_filters]
docx=xdoc
pdf=xdoc
rtf=xdoc
```

These sections can be added to your existing INI. Use `xdoc|i` instead of
`xdoc` to request IFilter processing when an appropriate IFilter is available.
An IFilter must match the architecture of the xdoc2txt process that loads it.
Install any Visual C++ runtime required by your xdoc2txt version; our static
build does not remove xdoc2txt's dependencies.

The editor and WDX select their helper by process architecture. Both architectures
can share one directory. When upgrading, deploy the newly named helpers together
with the matching editor and WDX. The old unsuffixed preview/OiT helpers are no
longer used; only xdoc2txt retains its legacy filename fallback.

### Oracle Outside In

Install a separately licensed Oracle Outside In Content Access runtime.
Place our matching `PCREsearchNG_oit32.exe` / `PCREsearchNG_oit64.exe` next to the WDX and point the plugin
to the Oracle runtime directory:

```ini
[PCREsearch]
OitDllPath64=C:\Tools\OracleOutsideIn\redist64
OitDllPath32=C:\Tools\OracleOutsideIn\redist32

[PCREsearch_filters]
docx=oit
pdf=oit
```

Only the path matching the plugin architecture is used. The helper isolates
Oracle conversion from Total Commander and allows the plugin to stop timed-out
conversions. It does not contain the Oracle runtime itself.
Oracle full-text search is available when the runtime is detected and Total
Commander supports the required WDX interface.

`NormalSearchForFilterFail=true` allows a raw-file search when conversion fails.
Set it to `false` while checking a converter setup to make conversion failures
visible instead of silently falling back to the document's binary contents.
The `16` field flag bypasses converters for that field.

## Inspecting converted document text

In **Fields**, select the field whose converter rules
and flags you want to inspect, then click **Converter text…**. Alternatively,
open the **Converter text** tab. Choose a document and use **Load left** or
**Load right**. This reads the text before regex matching, so the expression
can still be incomplete or invalid. Loading uses the current editor settings
without saving the INI.

**Show whitespace markers** reveals spaces, tabs and line endings. Other control
characters, including NUL and form feed, appear as symbols. **Save text…** exports
the inspected text as UTF-8 with the actual characters and line endings,
independent of the display markers. The original document cannot be overwritten
by this export.

Press **Ctrl+F** to search the displayed text without regard to case; **F3**
finds the next occurrence and wraps to the beginning. The text's context menu
also provides search, find next, copy and select all. Searching covers the
displayed text, including any visible whitespace markers.

The view shows at most the first 4 MiB of UTF-8 text. Inspection is limited to
64 MiB, with the configured file/converter limits also applying; export includes
all successfully inspected text. Conversion failures appear as errors rather
than raw binary text, even when normal WDX searches allow raw fallback.
Disabled filters, filename-only fields and analysis-buffer limits follow the
selected field. For comparisons, both sides use the left file's converter rule;
xdoc2txt is bypassed there, matching the original comparison behavior.

PDF extraction can produce different reading order, spacing and line breaks
from the page layout. Use this view to adapt expressions to the converter's
actual output. A scanned PDF requires OCR support from the converter or IFilter.

## Troubleshooting

- **The plugin cannot be loaded:** check the registered DLL filename, Total
  Commander architecture, and runtime variant. Dynamic builds require the
  matching Visual C++ Redistributable.
- **Fields are missing or unexpected:** check which INI takes precedence and
  whether `regexcount` includes the intended slots. Restart Total Commander
  after changing the configuration.
- **Preview does not start:** keep the matching editor, preview helper, and WDX
  together. Check the result/diagnostic area for errors.
- **A document gives no useful text:** verify the converter path and extension
  rule, and test with `NormalSearchForFilterFail=false`. Check the converter's
  supported formats and, for `xdoc|i`, installed IFilters.
- **A regex fails to compile:** inspect the editor's expression status. With
  `LogErrors=true`, compile errors are also written to `PCREsearch_error.log`
  next to the plugin when that folder is writable.
- **A large or complex search fails:** check `GlobalFileSizeLimit` and the
  expression. Matching, conversion, memory, and timeout limits apply; not every
  failure is a missing match.

Existing PCREsearch configurations retain their historical setting names and
meanings. PCRE2 and document converter versions can nevertheless affect results.
Keep a backup and test important expressions when migrating.

## License and further information

The repository is licensed under the
[PolyForm Noncommercial License 1.0.0](LICENSE.MD).
PCRE2 and external converters have their own licenses. xdoc2txt and Oracle
runtime binaries are not included in this repository.

For build instructions, implementation history, and detailed test reports, see
[the developer documentation](README_dev.md).
