# Development

```bash
make quality
make coverage
```

`make quality` checks `cargo fmt`, runs Clippy with warnings denied, and runs the tests. Coverage uses `cargo-tarpaulin`.

`tests/fixtures/samples.json` is shared with [php-langid](https://github.com/RumenDamyanov/php-langid) and [go-langid](https://github.com/RumenDamyanov/go-langid). All three assert the same basis-point rows for those samples.

The trigram tables in `data/` come from public-domain UDHR translations. Regenerate them from the packages workspace with `langid/tools/build_profiles.py`.

Check the wiki pages with:

```bash
wiki/scripts/update-wiki.sh
```

`--push` publishes `wiki/pages` to the GitHub wiki. Turn the wiki on and create one page in the browser before the first push.

Publishing the crate happens from a GitHub Release whose tag matches `Cargo.toml`. See the README.

Back to [Home](Home).
