# Configuration

```rust
use rumenx_langid::{DetectorConfig, IndexMode, LanguageDetector, ShareScale};

let config = DetectorConfig::new()
    .with_min_share(6000)?
    .with_min_margin(2000)?
    .with_noise_floor(500)?
    .with_max_languages(4)
    .with_index_mode(IndexMode::Order)
    .with_share_scale(ShareScale::BasisPoints)
    .with_only_languages(&["en", "bg", "fr", "sv"])?;

let detector = LanguageDetector::new(config);
```

The decisive check uses basis points, before percent rounding. The top language must reach `min_share`, and its lead over the second language must reach `min_margin`. Languages under `noise_floor` are removed and the remaining shares are scaled to 10000 basis points before that check.

| Method | Default |
| --- | --- |
| `with_min_share` | 5500 |
| `with_min_margin` | 1500 |
| `with_noise_floor` | 200 |
| `with_max_languages` | 0, meaning no cap |
| `with_chunk_chars` | 280 |
| `with_min_chunk_letters` | 50 |
| `with_min_letters` | 40 |
| `with_max_bytes` | 5242880 |
| `with_max_files` | 5000 |

## Index modes

| Mode | Value |
| --- | --- |
| Language, then share | `Indexed::ByLanguage([("en", 52), ("fr", 48)])` |
| Share, then language | `Indexed::ByShare([(52, "en"), (48, "fr")])` |
| Rank order | `Indexed::ByOrder`, rows expose `code()`, `name()`, and `share()` |

`ShareScale::Percent` sums to 100. `ShareScale::BasisPoints` sums to 10000. `with_max_languages` truncates after scaling.

Numbers outside the allowed range return `Error::InvalidConfig` (`invalid_config`). An unknown code in `with_only_languages` fails at detection time with `unknown_language`.

See [Files](Files) for the file limits.
