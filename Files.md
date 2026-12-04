# Files

```rust
let one = detector.detect_file("/notes/sofia.txt")?;
let many = detector.detect_paths(&["/notes/a.txt", "/notes/missing.txt"]);
let tree = detector.detect_directory("/notes", true)?;
let here = detector.detect_directory("/notes", false)?;
```

`detect_paths` and `detect_directory` store `Error` on the entry that failed. `detect_file` returns the error to the caller.

Text extensions: `txt`, `md`, `markdown`, `html`, `htm`, `xhtml`, `xml`, `csv`, `json`, `rst`, `log`, `text`.

`pdf`, `doc`, `docx`, `rtf`, `odt`, `ppt`, `pptx`, `xls`, and `xlsx` are `binary_document`. Other extensions, dotfiles, and symbolic links are omitted.

UTF-8 is the default. A UTF-8 BOM is skipped. UTF-16 LE and UTF-16 BE are accepted when the file starts with a BOM. HTML and XML lose tags, comments, scripts, and styles before scoring.

A file over `max_bytes` is `file_too_large`. A directory listing over `max_files` is `too_many_files` for the whole call. An empty path or a path containing a NUL byte is `invalid_path`.

Pass extracted PDF text to `detect`. The crate does not decode PDF streams.

See [Examples](Examples).
