# Delivery and release

Use the operation the user authorized. Read the actual manifest, `.vscodeignore` and relevant workflow before acting. Paths are relative to this repository.

## Product checks

Plain CommonJS runs without a build step, lint configuration or npm script layer.

```sh
node --test test/usage.test.js
node --test --test-name-pattern 'pace' test/usage.test.js
node --test test/*.test.js
node --test test/packaging.js
```

The packaging check uses the available vsce installation or npm cache. Inspect the exact VSIX file list for runtime assets and exclusion of repository-only instructions. A missing packaging tool leaves that check unverified.

## Same-version installation

Finished product-code changes require local packaging and installation at the existing version. Instruction-only work is exempt. Build from the intended working tree. Preserve other edits and check exactly what the archive contains. Put it outside the repository in a task-owned scratch path.

```sh
npx @vscode/vsce package --no-dependencies -o "${scratch:?}/current.vsix"
code --install-extension "${scratch:?}/current.vsix"
```

Set `scratch` to an existing task-owned directory before running the commands. Use the no-dependencies recipe only while the extension has no runtime dependencies. Verify the installed profile, version and changed files. The host can still be running earlier code. Tell the user when a reload is needed and never reload their window. Do not force, uninstall or delete stale versions without applicable authorization. Preserve the index and limits history in `globalStorage`. An older installation test from 2026-08-12 cannot establish today's active version.

## Dependencies

Reuse project code or a runtime built-in first. Add a dependency only when it saves real work. Check the current package, license, maintenance, dependency tree and footprint, for example with `npm view <pkg> version time.modified license dependencies dist.unpackedSize`. Prefer a small dependency tree. If adding a runtime package, use `npm i <pkg>`, check that packaging includes it, exercise the installed extension and account for the dependency in the authorized commit.

## Documentation and versions

Use [writing-docs](../../.agents/skills/writing-docs/SKILL.md) for README and CHANGELOG. Record visible changes under `## [Unreleased]` with the change. Keep the reason in the commit or code comment. A release stamps the version and date. Ordinary edits leave the version unchanged.

Use [release](../../.agents/skills/release/SKILL.md) for version choice, verified Git attribution and delivery. Fixes and internals normally use a patch. A new or visibly different capability uses a minor. Even minors are stable and odd minors are pre-release. Only Grigory chooses a major. Match the package, plugin and tag. A tag can publish automatically, so confirm the exact release grant before pushing. A local installation grants no publication or Git authority.
