# Quick start

```rust
use rumenx_langid::{LanguageDetector, Outcome};

let detector = LanguageDetector::default();
let result = detector.detect(text)?;

match result.outcome() {
    Outcome::Language(code) => {
        println!("{code} {}", result.language().expect("decisive").name());
    }
    Outcome::Distribution(indexed) => {
        println!("{indexed:?}");
    }
}
```

`primary()` is the largest share even when the result is inconclusive. `share_of("fr")` reads one share in the configured scale. `languages()` is the catalog of 52 shipped languages.

A near-even English and French sample is inconclusive and, in the default percent scale, looks like:

```text
ByLanguage([("en", 52), ("fr", 48)])
```

The decisive check uses basis points. See [Configuration](Configuration) and [Examples](Examples).
