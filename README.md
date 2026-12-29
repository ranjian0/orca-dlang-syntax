# D Language Syntax for Orca

Syntax highlighting, comment toggling, and bracket matching for the [D programming language](https://dlang.org/) in [Orca](https://www.onorca.dev/).

This is a content-only (`execution: "data"`) plugin—it runs no code and asks for no permissions.

## Supported files

| Language | Scope | Extensions |
| --- | --- | --- |
| D | `source.d` | `.d`, `.di`, `.dpp`, `.d++` |

## Install

In Orca, install from GitHub:

```bash
orca plugin install ranjian0/orca-dlang-syntax
```

Or via **Settings → Plugins** by adding `ranjian0/orca-dlang-syntax`.

## Upstream grammar & attribution

The TextMate grammar (`syntaxes/d.tmLanguage.json`) and language configuration (`syntaxes/language-configuration.json`) are adapted from [`Pure-D/code-d`](https://github.com/Pure-D/code-d) at commit `2b6ec2bbacd4c1366cb820b5508ae842ab64b83a` (originally derived from [`ysgard/d-struct`](https://github.com/ysgard/d-struct)).

Adaptations for Orca's validator:

- Converted `surroundingPairs` entries in `syntaxes/language-configuration.json` from tuple arrays to `{ "open", "close" }` objects.
- Removed 7 dangling internal `#include` entries in `syntaxes/d.tmLanguage.json` that do not exist in `repository` (`#add-expression`, `#unit-test`, `#asm-primary-expression`, `#block-statement`, `#deprecated-attribute`, `#decl-defs`, `#no-scope-non-empty-statement`).

See [`syntaxes/d-LICENSE.txt`](syntaxes/d-LICENSE.txt) for upstream MIT notices.

## Development

```bash
orca plugin validate . --json
orca plugin inspect . --json
orca plugin dev load . --json
```

## License

MIT — see [`LICENSE`](LICENSE) and [`syntaxes/d-LICENSE.txt`](syntaxes/d-LICENSE.txt).
