# tree-sitter-pem

[![CI](https://github.com/grammar-grove/tree-sitter-pem/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-pem/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for PEM files ([RFC 7468](https://www.rfc-editor.org/info/rfc7468)), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-pem](https://github.com/tree-sitter-grammars/tree-sitter-pem) and detached from its fork network. Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- Labels containing a hyphen (`X-509 CERTIFICATE`) give a parse error.
- Header lines between `BEGIN` and the data (`Proc-Type:` and `DEK-Info:` of legacy encrypted keys, OpenPGP armor
  headers and checksums) give parse errors.
- The RFC 4716 form `---- BEGIN SSH2 PUBLIC KEY ----`, with four dashes, is read as comments.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
