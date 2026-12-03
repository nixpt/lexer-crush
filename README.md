# lexer

Pure-Crush linear-time char-cursor, ASCII classifiers, and string-interner toolkit for parsers and DSLs (zero capabilities).

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "lexer"
git  = "https://github.com/nixpt/lexer-crush"
tag  = "v0.1.0"
```

then `import lexer` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
