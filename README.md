# xgo-tmLanguage

TextMate syntax highlighting for [XGo](https://github.com/goplus/xgo) source files.

| Grammar | Root scope | Extension |
| --- | --- | --- |
| [syntaxes/xgo.tmLanguage.json](syntaxes/xgo.tmLanguage.json) | `source.xgo` | `.xgo` |

The grammar highlights XGo command calls and keyword arguments, `for … in` loops
and comprehensions, units (`250ms`), rational literals (`2/3r`), postfix error
handling (`?`, `!`, `?:`), and query selectors. It also recognizes string
interpolation, lambda arrows, block-taking commands, function decorators, and
overload declarations. The JSON loads directly in a TextMate
registry. The [greeting fixture](tests/fixtures/greeting.xgo) is a runnable example.

Highlighting follows lexical context. A bare identifier can refer to a value or a
zero-argument call, depending on declarations in the project.

## Run the tests

With Node.js 20 or newer and npm, run the following from the repository root.

```sh
npm install --no-package-lock --ignore-scripts
npm test
```

The tests use `vscode-textmate` and Oniguruma to check the scopes assigned to
individual tokens across single-line and multiline examples. The generic
declaration and type constraint tests cover Go-style highlighting.

With `xgo` on your path, run the optional example tests. They scan the `.xgo`
files in `demo/` under `xgo env XGOROOT` and report the file and line for each
`invalid.*` scope. They also check token scopes in selected XGo v1.8.0 demos
for query filters, overload declarations, and operators.

```sh
npm run test:examples
```

## Editor completion

This repository provides a TextMate grammar that assigns scopes to tokens in
`.xgo` files. The XGo language server provides method completion, type
inference, hover information, diagnostics, and symbol navigation.

XGo's [`builtin/doc.xgo`](https://github.com/goplus/xgo/blob/main/builtin/doc.xgo)
describes built-in functions and receiver methods such as `string.Len`,
`string.TrimSpace`, and `[]string.Join`. A language server uses project type
information and XGo's built-in declarations to answer completion requests. Use
the XGo VS Code extension with `xgols` when you need suggestions after typing
`name.`. The grammar colors a call such as `name.Len()`.

## Origin and licensing

The starting point is [goplus/vscode-xgo's grammar at commit a91eb3d](https://github.com/goplus/vscode-xgo/blob/a91eb3dfacba864ad86683c660195dc10d054c9c/syntaxes/gop.tmLanguage.json).
The modern Go type and built-in rules draw on [go-syntax v0.8.8](https://github.com/worlpaker/go-syntax/tree/v0.8.8).
The imported rules retain their MIT notices. Original contributions to this
repository use Apache-2.0. See [LICENSE](LICENSE) and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
