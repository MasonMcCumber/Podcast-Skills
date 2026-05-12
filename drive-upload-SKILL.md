---
name: drive-upload
description: >
  Uploads one or more local files from /home/claude or /mnt/user-data/outputs to
  Google Drive. Use this skill ANY TIME files need to be uploaded to Drive —
  after generating DOCXs, images, PDFs, or any other output files. Also triggers
  on: "upload to Drive", "save to Drive", "put this in Drive", "upload the
  DOCX to the folder", "add to the podcast folder", or any phrase indicating
  the user wants files saved to Google Drive.

  This skill exists because naive base64 uploads are extremely slow (the model
  has to stream thousands of tokens of base64 text). This skill uses a fast
  bash pipeline to read and encode the file, then passes the result directly
  to the Drive tool — keeping generation time minimal and preventing timeouts.
---

# Drive Upload Skill

## Purpose

Upload local files to Google Drive **quickly and reliably**, without the model
having to stream large base64 strings as output tokens.

## Step 0 — Gather inputs

Before uploading, confirm:
1. **File path(s)** — absolute path(s) on the container filesystem
   (usually `/home/claude/*.docx` or `/mnt/user-data/outputs/*`)
2. **Parent folder ID** — the Drive folder ID to upload into.
   If not known, use `Google Drive:search_files` to find it:
   ```
   query: "title = 'Unscripted Podcasts' and mimeType = 'application/vnd.google-apps.folder'"
   ```
   For guest subfolders:
   ```
   query: "title contains '[Guest Name]' and mimeType = 'application/vnd.google-apps.folder'"
   ```
3. **File title** — the filename to use in Drive (default: same as local filename)
4. **MIME type** — detect from extension if not specified (see table below)

## Step 1 — Detect MIME type

| Extension | MIME type |
|-----------|-----------|
| `.docx`   | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
| `.xlsx`   | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` |
| `.pptx`   | `application/vnd.openxmlformats-officedocument.presentationml.presentation` |
| `.pdf`    | `application/pdf` |
| `.jpg` / `.jpeg` | `image/jpeg` |
| `.png`    | `image/png` |
| `.txt`    | `text/plain` |
| `.mp3`    | `audio/mpeg` |
| `.mp4`    | `video/mp4` |

## Step 2 — Encode and upload each file

**Critical pattern:** Read the file with bash and capture the base64 string into
a shell variable. Then pass that variable to the Drive tool. Do NOT print the
base64 string as model output — that is what causes slowness.

```bash
# Read file and encode — capture silently, do not echo
B64=$(base64 -w 0 /path/to/file.docx)
echo "encoded_length=${#B64}"
echo "$B64"
```

Then immediately use `Google Drive:create_file` with:
- `content` = the base64 string from the bash output
- `mimeType` = detected MIME type
- `parentId` = the target folder ID
- `title` = the filename
- `disableConversionToGoogleType` = `true` (always, for binary files)

## Step 3 — Upload multiple files

For batches, loop through each file in sequence. Do not try to upload all at
once — the Drive tool is one-call-per-file.

```bash
for f in /home/claude/*.docx; do
  echo "=== $f ==="
  base64 -w 0 "$f"
  echo ""
  echo "---END---"
done
```

Then make one `Google Drive:create_file` call per file.

## Step 4 — Confirm and report

After all uploads, report a clean table:

| File | Drive | Link |
|------|-------|------|
| filename.docx | ✓ | [view](https://drive.google.com/...) |

If any upload fails, note the file and reason. Do not silently skip failures.

---

## Common folder IDs (Jeremy's Drive)

| Folder | ID |
|--------|----|
| Unscripted Podcasts (root) | `1Xdu-rNkDW3Zke7aTn-R0QMimkDH7JRVj` |

For guest subfolders, always search by name rather than hardcoding.

---

## Error handling

- If `disableConversionToGoogleType` is omitted on a DOCX, Drive may convert
  it to Google Docs format — always set it to `true` for binary files.
- If the base64 string is empty, check that the file path is correct and the
  file is non-zero size: `ls -lh /path/to/file`
- If Drive returns an auth error, tell the user to reconnect the Drive MCP
  connector in Claude settings.
- If a folder ID is unknown, always search rather than guessing.
