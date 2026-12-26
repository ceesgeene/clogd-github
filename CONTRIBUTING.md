# Contributing to CLOGD

Thanks for helping. CLOGD is a specification with implementations in several languages, so
where a change goes depends on what it changes.

## Where a change goes

- **Syntax or behaviour** (what a variable means, which records pass): open an issue in
  [clogd-spec](https://github.com/clogd/clogd-spec/issues) first. A change lands in the spec and
  its conformance vectors before the implementations follow.
- **A bug in one implementation:** open an issue or a pull request in that implementation's
  repository. If the spec is unclear about the case, say so: the fix may belong in the spec.
- **A conformance vector that looks wrong:** open an issue in clogd-spec with the vector's file
  and name, what it expects, and the part of the spec that says otherwise.
- **A security problem:** do not open an issue; see [SECURITY.md](SECURITY.md).

## Commits and pull requests

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  `type(scope): summary`, in the imperative and without a final period, such as
  `feat(spec): allow sink families` or `fix(core): clamp record severities to 1-24`. Types are
  `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci` and `chore`; a breaking change
  adds `!` after the type and scope.
- One commit is one considered step. Tidy a branch before the review rather than adding fixup
  commits after it.
- A pull request says what changes and why, and links the issue it settles.

## Checks

Every repository runs its checks in CI; run them locally before you push.

| Repository | Checks |
| --- | --- |
| clogd-spec | `uv run conformance/build.py --check` after editing the YAML vectors; commit the YAML and the JSON together |
| clogd-php, clogd-monolog | `composer test`, and `composer cs` for PER Coding Style 3.0 (`composer cs-fix` applies it) |
| clogd-rust | `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo fmt --all --check` |

Every repository also checks its files against its `.editorconfig`.

## License

Contributions are licensed under the MIT License, the license of every CLOGD repository.
