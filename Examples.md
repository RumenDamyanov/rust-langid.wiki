# Examples

These snippets follow the same thresholds as [php-langid](https://github.com/RumenDamyanov/php-langid) and [go-langid](https://github.com/RumenDamyanov/go-langid). A decisive call is `Outcome::Language`. A close split is `Outcome::Distribution`.

## Read the result three ways

```rust
use rumenx_langid::{
    DetectorConfig, IndexMode, Indexed, LanguageDetector, Outcome, ShareScale,
};

let text = std::fs::read_to_string("/notes/bilingual.txt")?;

let by_language = LanguageDetector::new(
    DetectorConfig::new().with_index_mode(IndexMode::Language),
);
let by_share = LanguageDetector::new(
    DetectorConfig::new().with_index_mode(IndexMode::Share),
);
let by_order = LanguageDetector::new(
    DetectorConfig::new()
        .with_index_mode(IndexMode::Order)
        .with_share_scale(ShareScale::BasisPoints),
);

let language = by_language.detect(&text)?;
let share = by_share.detect(&text)?;
let order = by_order.detect(&text)?;

// Decisive: Outcome::Language("en").
// Inconclusive: Outcome::Distribution(ByLanguage([("en", 52), ("fr", 48)])).
let _outcome: Outcome = language.outcome();

// ByShare([(52, "en"), (48, "fr")])
let _indexed: Indexed = share.indexed();

// Basis points, highest share first. Each row has code(), name(), and share().
let Indexed::ByOrder(rows) = order.indexed() else {
    unreachable!("order mode");
};
let _english_points = rows[0].share();
```

Percent values are rounded and sum to 100. Basis points sum to 10000 and are the numbers the decisive check uses. Store basis points when a later job needs the exact split.

## A label for a catalog

```rust
use rumenx_langid::Detection;

fn language_label(result: &Detection) -> String {
    if result.is_decisive() {
        return result.language().expect("decisive").code().to_owned();
    }
    result
        .languages()
        .iter()
        .map(|language| language.code())
        .collect::<Vec<_>>()
        .join("+")
}
```

A clear English file becomes `en`. A half-and-half English and French file becomes `en+fr`. `primary()` is the largest share when a single best guess is required:

```rust
let best_guess = result.primary().code();
let confident = result.is_decisive();
```

## Inventory a directory

```rust
use rumenx_langid::{Indexed, LanguageDetector};

#[derive(serde::Serialize)]
struct OwnedRow {
    path: String,
    status: String,
    language: Option<String>,
    share: Option<u32>,
    distribution: Vec<(String, u32)>,
}

let detector = LanguageDetector::default();
let batch = detector.detect_directory("/documents", true)?;
let mut report = Vec::new();
for file in batch.files() {
    if let Some(error) = file.error() {
        report.push(OwnedRow {
            path: file.path().display().to_string(),
            status: error.reason().to_owned(),
            language: None,
            share: None,
            distribution: Vec::new(),
        });
        continue;
    }
    let detection = file.detection().expect("detection");
    let distribution = match detection.indexed() {
        Indexed::ByLanguage(rows) => rows,
        Indexed::ByShare(rows) => rows
            .into_iter()
            .map(|(share, code)| (code, share))
            .collect(),
        Indexed::ByOrder(rows) => rows
            .into_iter()
            .map(|row| (row.code().to_owned(), row.share()))
            .collect(),
    };
    report.push(OwnedRow {
        path: file.path().display().to_string(),
        status: if detection.is_decisive() {
            "language".to_owned()
        } else {
            "mixed".to_owned()
        },
        language: Some(detection.primary().code().to_owned()),
        share: Some(detection.primary().share()),
        distribution,
    });
}

std::fs::write("/tmp/languages.json", serde_json::to_string_pretty(&report)?)?;
```

`detect_directory("/documents", false)` stays in that folder. Text files are scored. `report.pdf` and `brief.docx` use the reason `binary_document`. A one-line note is `text_too_short`. Dotfiles and symbolic links are left out of the batch.

```rust
for file in batch.detected() {
    let detection = file.detection().expect("detected");
    println!("{} {}", file.path().display(), detection.primary().code());
}
for file in batch.errors() {
    let error = file.error().expect("error");
    println!("{} {}", file.path().display(), error.reason());
}
```

`serde_json` in the snippet is the caller's dependency. This crate does not depend on it.

## Several paths, including ones that fail

```rust
let batch = detector.detect_paths(&[
    "/documents/en.txt",
    "/documents/missing.txt",
    "/documents/scan.pdf",
]);

for file in batch.files() {
    match file.detection() {
        Some(detection) => println!("{} {:?}", file.path().display(), detection.outcome()),
        None => println!(
            "{} {}",
            file.path().display(),
            file.error().expect("error").reason()
        ),
    }
}
```

One missing file does not stop the others. `detect_file` returns the error to the caller, so use it when a missing path should abort.

## HTML, with a script in another language

`detect` strips scripts, styles, and tags when the string looks like HTML. A French script does not change an English page:

```rust
let html = r#"<!DOCTYPE html>
<html>
  <head>
    <script>
      Ceci est une phrase française assez longue pour dominer le document.
      Ceci est une phrase française assez longue pour dominer le document.
    </script>
  </head>
  <body>
    <p>The library reads each file and estimates which language the text is written in.
    A short quotation should not change the result when the rest of the page is consistent.
    This paragraph is about files, directories, and the language of the visible text.</p>
  </body>
</html>"#;

let result = LanguageDetector::default().detect(html)?;
assert!(result.is_decisive());
assert_eq!(result.language().expect("language").code(), "en");
```

`detect_file("page.html")` does the same strip because of the extension. XML is stripped too. Pass extracted PDF text to `detect`. A `.pdf` path is `binary_document`.

## Only the languages you ship

```rust
let detector = LanguageDetector::new(
    DetectorConfig::new().with_only_languages(&["EN", "bg", "fr", "sv"])?,
);

let _catalog = detector.languages(); // the full 52, unchanged
let result = detector.detect(&text)?;
```

Codes are matched in lowercase. `zz` fails with reason `unknown_language`. English compared only with Bulgarian fails with `no_classifiable_text`, because that writing system has no selected language.

## Keep a quotation in the distribution

The default margin is 15 points, so a page that is about 75% English and 25% French is still English. Widen the margin when that quotation should stay visible as a split:

```rust
let strict = LanguageDetector::new(DetectorConfig::new().with_min_margin(6_000)?);
let result = strict.detect(&page_with_a_french_quote)?;
assert!(!result.is_decisive());
// Indexed::ByLanguage([("en", 75), ("fr", 25)])
let _split = result.indexed();
```

`with_min_share(8_000)` requires the winner to reach 80% as well. Both checks run on basis points after the noise floor is applied.

## Drop small shares

```rust
let detector = LanguageDetector::new(
    DetectorConfig::new()
        .with_noise_floor(2_000)?
        .with_share_scale(ShareScale::BasisPoints),
);
let result = detector.detect(&mostly_swedish)?;
assert_eq!(result.share_of("sv"), 10_000);
assert_eq!(result.share_of("nb"), 0);
```

Languages under the floor are removed, and the remaining shares are scaled to 100% before the decisive check. `with_max_languages(2)` then keeps the first two rows of `indexed()` and does not scale them again.

## UTF-16 and a size limit

```rust
let detector = LanguageDetector::new(DetectorConfig::new().with_max_bytes(262_144)?);
let result = detector.detect_file("/imports/legacy-utf16.txt")?;
```

A leading `FF FE` or `FE FF` BOM is read as UTF-16. A UTF-8 BOM is skipped. A file over the byte limit is `file_too_large`.

See [Configuration](Configuration), [Files](Files), and [Quick start](Quick-Start).
