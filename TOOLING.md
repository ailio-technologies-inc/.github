# Tooling standard

Maintained repositories use [mise](https://mise.jdx.dev/) as the common entry point. A new contributor should be able to run:

```sh
mise trust
mise run setup   # where dependencies exist
mise run check
```

## Rules

- Pin exact tool versions. Do not commit `stable`, `latest`, or a bare major version. Update pins deliberately and test the change.
- Keep `packageManager` in `package.json` exact and consistent with mise. Use one lockfile and one package manager per workspace.
- `setup` installs locked dependencies: `--frozen-lockfile` for pnpm, `npm ci` for npm, `uv sync --locked` for uv, and `go mod download` for Go.
- `check` runs the same safe, non-destructive checks as CI. Keep deployments, releases, live-service writes, database resets, and long browser suites in separate tasks.
- `test` runs tests; `lint` runs formatting/static checks where that separation is useful. `check` may depend on both.
- CI uses the same tasks and pinned tools. No separate hand-maintained runtime version in workflow YAML.
- Secrets stay in `.env` files ignored by Git or the secret manager. Tool configuration contains no credentials.
- Swift/Xcode projects use task-only mise files; Xcode remains the source of the Apple toolchain.

## Templates

Node/pnpm:

```toml
[tools]
node = "24.22.2"
pnpm = "12.16.1"

[tasks.setup]
run = "pnpm install --frozen-lockfile"

[tasks.test]
run = "pnpm test"

[tasks.check]
run = ["pnpm lint", "pnpm typecheck", "pnpm test"]
```

Rust:

```toml
[tools]
rust = { version = "1.96.0", components = "clippy,rustfmt" }

[tasks.test]
run = "cargo test --workspace"

[tasks.lint]
run = ["cargo fmt --all --check", "cargo clippy --workspace --all-targets -- -D warnings"]

[tasks.check]
depends = ["lint", "test"]
```

Go and Python projects follow the same pattern with their native locked tools. Repositories with no maintained build or test tooling stay unchanged until they are actively worked on; adding a modern toolchain to a historical snapshot is not standardization. A repository graduates by adding a lockfile, exact tool pins, and a real `check` task.

## Exceptions

Do not leave two competing lockfiles. `luigiplr/Places2Stay` and `luigiplr/nsfd-incident-report` need their intended package manager confirmed before migration. Legacy repositories without a lockfile or maintained CI are reviewed but intentionally untouched.
