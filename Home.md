## rumenx-langid

`rumenx-langid` identifies the language of a text. A clear document returns one language code. A close split returns each language with its share.

Repository: [RumenDamyanov/rust-langid](https://github.com/RumenDamyanov/rust-langid)

Crate: [rumenx-langid](https://crates.io/crates/rumenx-langid)

The PHP package with the same profiles and thresholds is [php-langid](https://github.com/RumenDamyanov/php-langid).

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Configuration](Configuration)
- [Files](Files)
- [Examples](Examples)
- [Development](Development)

### How this crate differs

- Names are snake case. `detect_directory` takes the recursive flag because Rust has no default arguments. `true` walks subdirectories.
- Invalid configuration returns `Result`. The PHP package throws.
- `outcome()` is `Outcome::Language` or `Outcome::Distribution`. The PHP package returns a string or an array.
- `0.1.0-beta.1` is a prerelease. Pin that version in `Cargo.toml`.
