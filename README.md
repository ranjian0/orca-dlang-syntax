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

## Highlighting behavior (v1.1.0)

Orca renders plugin grammars by mapping TextMate scopes to a fixed set of token categories, so scopes are chosen to land in the categories Orca's themes actually style:

- **Identifiers are tiered**: `SCREAMING_CASE` → `constant.other.caps.d` (bright blue), `PascalCase` → `entity.name.type.d` (teal), everything else → `variable.d` (default foreground). The identifier rule matches single segments, so members after `.` are tiered individually.
- **Control keywords** (`if`, `foreach`, `switch`, `return`, `import`, …) emit `keyword.control.*` and render in the control-flow (pink) family consistently, including at declaration positions the statement rules don't cover.
- **Built-in types** (`int`, `uint`, `void`, `char`, `string`, `size_t`, …) emit `support.type.*` and render in the type (teal) family, matching TS primitives. `auto` and type constructors (`const`, `immutable`, `inout`, `shared`) stay in the keyword family.
- **Function names and calls** emit `entity.name.function.d` (yellow), carried over from upstream's `#function-prelude`.
- PascalCase enum members render as types; lowercase locals, fields, and parameters keep the default foreground — Orca's `identifier` category has no themed selector in any theme path, which a TextMate grammar cannot work around.

## Development

```bash
orca plugin validate . --json
orca plugin inspect . --json
orca plugin dev load . --json
```

## License

MIT — see [`LICENSE`](LICENSE) and [`syntaxes/d-LICENSE.txt`](syntaxes/d-LICENSE.txt).
