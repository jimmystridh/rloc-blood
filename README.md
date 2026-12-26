# rloc (Blood)

A port of [rloc](https://github.com/jimmystridh/rloc) to [Blood](https://github.com/anomalyco/blood) 0.0.24: counts lines of code, comments and blanks.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood build rloc.main -o rloc
./rloc --help
```

`language_table.blood` was converted by script from [languages.rs](https://github.com/jimmystridh/rloc/blob/main/src/languages.rs).

## Differences from the Rust version

- `--strip-comments` keeps a block comment that shares its line with code.
- Languages with equal counts are sorted by name, and the first of several identical files is the one counted.
- There is no progress bar, and tables do not wrap to the terminal width.

## License

MIT
