# Installation

Rust 1.85 or newer.

```toml
[dependencies]
rumenx-langid = "0.1.0-beta.1"
```

`cargo add rumenx-langid` will not select a prerelease. Pin the beta above.

```rust
use rumenx_langid::LanguageDetector;

let detector = LanguageDetector::default();
```

See [Quick start](Quick-Start).
