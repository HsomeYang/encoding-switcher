# Encoding Auto Switcher (encoding-switcher)

[中文](README.md) | [English](README.en.md)

Automatically detects the encoding of `.c` / `.h` files and opens them with the correct encoding. It also provides one-click **GB2312 ⇄ UTF-8** conversion to prevent garbled Chinese comments, and decodes by the source encoding before saving so content is not corrupted.

Author: **HsomeYang (上了个大笔当)**

## Features

- **Automatic detection and correct opening** (main feature): when a `.c` / `.h` file is opened, detects GB2312/GBK/UTF-8 and displays it correctly, so Chinese comments are not garbled. Other file types are left untouched.
- **Two editor-title buttons** (shown only for `.c` / `.h` files):
  - **Left button = choose scope**: single-file icon = current file only (default) ⇄ folder icon = all `.c` / `.h` files in the containing folder. Click to toggle. The choice is session-only and resets after a batch starts.
  - **Right button = execute**: for GB2312/GBK files it shows "Save as UTF-8"; for UTF-8 files it shows "Save as GB2312". It runs for the scope selected by the left button and is also available from the Command Palette.
- **Reopen without stealing focus**: the close-and-reopen used for automatic correction/conversion restores the original editor groups. Background tabs are opened without focus, so the file you are editing is not switched away. If reopening fails, the target tab and the previous focus are restored.
- **Batch conversion** (after a confirmation dialog): processes only the top-level `.c` / `.h` files in the target folder (no subfolders). Safety rules: files that are already damaged (decoded text contains replacement characters), conversions that would lose characters (lossy round-trip), and files with unsaved changes are skipped.
- **Conversion safety (single-file and batch)**: before writing, the text is encoded and decoded back character by character; if the target encoding cannot represent the text, the conversion is aborted instead of silently writing `?`. Writes are atomic (temporary file + rename), so the original file stays intact if writing fails. After writing, the file is re-read and verified; if the content does not match, the original bytes are restored and the file is reopened with its original encoding.
- **Settings**:
  - `encoding-switcher.autoWorkspaceEncoding` (default `false`): when enabled, writes `files.encoding=gb2312` to the current workspace (modifies `.vscode/settings.json`; skipped if the workspace already has an explicit value).
  - `encoding-switcher.batch.exclude`: top-level file names to skip during batch conversion (file name only, no path; subfolders are not scanned).
- **No persistent encoding-preference changes**: the extension does not modify `files.autoGuessEncoding` / `files.candidateGuessEncodings`. It only temporarily locks `files.encoding` (and, if necessary, temporarily disables auto-guessing) during close-and-reopen, then restores the original values.

## How to use the two buttons

**Button 1: choose scope** (click to toggle)

| Current icon | Meaning |
|---|---|
| Single-file icon | Convert only **the currently open file** (default) |
| Folder icon | Convert **all top-level `.c` / `.h` files in the current file's folder** (no subfolders) |

**Button 2: execute** (text button; its label depends on the current file encoding)

| Current encoding | Button label | Action |
|---|---|---|
| GB2312/GBK | Save as UTF-8 | Convert to UTF-8 |
| UTF-8 | Save as GB2312 | Convert to GB2312 |

**Example**: click the left button to select the folder icon, then click "Save as GB2312". After confirmation, all top-level `.c` / `.h` files in the current file's folder are converted to GB2312.

### What happens if a conversion fails

- **Characters would be lost** (the target encoding cannot represent part of the text): the conversion is aborted, nothing is written, and a warning explains why. Characters are never silently replaced with `?`.
- **Writing fails** (file locked, disk error, etc.): the write is atomic (temporary file + rename), so the original file remains intact.
- **Post-write verification fails** (the re-read content differs from the source text): the original bytes are written back and the file is reopened with its original encoding, restoring the pre-conversion state.
- **Only the view refresh fails**: the file on disk already has the correct new encoding, so no rollback is performed; close and reopen the tab as prompted.

## Diagnostic log

There are two copies of the log:

| Location | Content | Lifetime |
|----------|---------|----------|
| "编码切换器" output channel | Logs for the current session | Disappears when the window closes |
| `%TEMP%\encoding-switcher-diag.log` (on Windows usually `C:\Users\<user>\AppData\Local\Temp\encoding-switcher-diag.log`) | The same log mirrored to disk, useful when the output channel does not persist | See the cleanup rules below |

Cleanup rules:

- **On activation**: if the mirror is older than 24 hours or larger than 256 KB, it is deleted before a new one is created.
- **While running**: a size check runs every 200 log entries; above 256 KB the file is truncated to its last 64 KB (newest content only, never unbounded growth).
- **On extension deactivate / reload / upgrade**: the mirror is deleted immediately.
- **Manual cleanup**: run **"编码切换: 清理诊断日志"** (Clear Diagnostic Log) from the Command Palette to clear both the output channel and the mirror.

> Note: because the mirror is deleted on deactivate, the log **does not survive an IDE restart**. If the problem only reproduces after a restart, copy the log from the output channel first or back up the temporary file before restarting.

## Limitations

- Garbled text caused by a file that is already damaged (for example, content permanently corrupted as "锟斤拷" by a previous bad conversion) cannot be recovered by switching encodings; it must be repaired manually.
- Reopening for conversion and automatic correction locks the kernel decoder to the actual encoding instead of relying on kernel guessing. The reopen preserves the original editor groups and focus; background tabs do not steal focus, and the target tab is restored if reopening fails. In rare cases (the old document model is not released in time) a refresh may still fail; the extension retries only once to avoid focus storms. Close and reopen the file tab to recover manually.
- `files.candidateGuessEncodings` is no longer used. The extension does not modify the user's auto-guess settings; it detects the encoding from the on-disk bytes before reopening.
- GB2312 read/write uses the GBK (CP936) code page (iconv-lite behavior), so GBK is handled correctly. If you need a strict GB2312 character set, validate it separately.
