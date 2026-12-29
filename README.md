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

## Highlighting behavior

Orca renders plugin grammars by mapping TextMate scopes to a fixed set of token categories, so scopes are chosen to land in the categories Orca's editor theme actually styles. The effective editor theme is Monaco's built-in dark palette (Orca's own theme-file syntax colors are only applied to markdown-embedded code), so:

- **Function names and calls** (including template instantiation calls like `make!Args(x)`) are scoped to the `variable.parameter` category and render light blue — the `function` category has no style in the live editor theme, so the conventional `entity.name.function` scope renders white. If Orca starts styling the `function` category, these scopes should move back to `entity.name.function.*`.
- **Identifiers are tiered**: `SCREAMING_CASE` → `constant.other.caps.d` (blue), `PascalCase` → `entity.name.type.d` (teal), everything else → `variable.d` (default foreground). The identifier rule matches single segments, so members after `.` are tiered individually.
- **Control keywords** (`if`, `foreach`, `switch`, `return`, `import`, …) emit `keyword.control.*` and render in the control-flow (pink) family consistently, including at declaration positions the statement rules don't cover.
- **Built-in types** (`int`, `uint`, `void`, `char`, `string`, `size_t`, …) emit `support.type.*` and render in the type (teal) family, matching TS primitives. `auto` and type constructors (`const`, `immutable`, `inout`, `shared`) stay in the keyword family.
- Lowercase locals, fields, and parameters keep the default foreground — the `identifier` and `operator` categories are unstyled in the live editor theme, which a TextMate grammar cannot work around.

## Development

```bash
orca plugin validate . --json
orca plugin inspect . --json
orca plugin dev load . --json
```

## License

MIT — see [`LICENSE`](LICENSE) and [`syntaxes/d-LICENSE.txt`](syntaxes/d-LICENSE.txt).
