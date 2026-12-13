# Agents Guide for `@atharvdange/toolchain`

The global CLAUDE.md covers how to work with Atharv. This file covers the codebase.

## Project Overview

A CLI that sets up a dev toolchain (oxlint, Prettier, Husky, lint-staged, commitlint, strict TypeScript 7) in a JS/TS project, or scaffolds a new project with it.

- Published as `@atharvdange/toolchain` on npm
- `pnpm dlx @atharvdange/toolchain init` sets up an existing project
- `pnpm dlx @atharvdange/toolchain doctor` checks tracked declarations and hook sources without writes or network access
- `pnpm dlx @atharvdange/toolchain update` applies generator changes while keeping local edits
- `pnpm dlx @atharvdange/toolchain scaffold <name> --template <type>` creates a new one
- Supported stacks: Next.js, Vite + React, Expo / React Native, Express, plain TS, pnpm and Turbo monorepos. Vue, Nuxt, Svelte, SvelteKit, Astro and Angular are refused, because their checkers need the TypeScript compiler API that TS 7 no longer ships.

v2 replaced ESLint with oxlint, because typescript-eslint pinned TypeScript below 7. Release notes live in `CHANGELOG.md`, which is the record of what each version changed and why.

## Architecture

```
src/
├── index.ts                    # CLI entry point (Commander): init, scaffold, doctor, update
├── commands/
│   ├── init.ts                 # Sets up the toolchain in an existing project
│   ├── scaffold.ts             # Creates a project from a template, then runs init
│   ├── doctor.ts               # Read-only comparison and CI exit code
│   ├── update.ts               # Decisions, writes, optional install, manifest
│   └── update-prompts.ts       # File-grouped conflict choices and TTY checks
├── detectors/
│   └── project.ts              # Framework, package manager, monorepo, tsconfig, unsupported stacks, TS file scan
├── generators/
│   ├── entry.ts                # Entry/Plan types, init writer, shared JSON mutations, effectiveScripts
│   ├── plan.ts                 # buildPlan: every entry init would write, written nowhere
│   ├── oxlint.ts               # .oxlintrc.json per framework
│   ├── husky.ts                # .husky/pre-commit and .husky/commit-msg
│   ├── package-json.ts         # Scripts, lint-staged, devDependencies
│   ├── static-configs.ts       # .editorconfig, .prettierrc, .prettierignore, commitlint
│   ├── tsconfig.ts             # Strict tsconfig: flat or Node app
│   └── templates/              # One file per scaffold template
├── manifest/
│   ├── manifest.ts             # Paths, normalized hashes, parsing and serialization
│   ├── classify.ts             # Ordered comparison states and doctor action predicate
│   ├── project.ts              # Validated snapshots, offline plan and tracked entries
│   ├── decide.ts               # Actions and the next manifest
│   ├── report.ts               # Comparison output shared by doctor and update prompts
│   └── write.ts                # Prepared mutations, backups and atomic writes
└── utils/
    ├── fs.ts                   # readJson, writeFile (creates parent dirs), shared read helpers
    ├── logger.ts               # Clack terminal messages and static output for scripts
    ├── process.ts              # Async commands, signal handling and bounded capture
    ├── progress.ts             # Terminal progress and task logs
    └── versions.ts             # Resolves dependency versions from the npm registry
scripts/
└── smoke.sh                    # Packs the CLI and scaffolds every template from the tarball
```

## Module Responsibilities

### `src/index.ts`

Registers `init` (`--yes`, `--pm`), `scaffold <project-name>` (`--template`, `--pm`, `--yes`), `doctor` (`--pm`) and `update` (`--yes`, `--pm`). Doctor and update return codes set `process.exitCode`. Reads the version from `package.json` at runtime. Uses `parseAsync` to report rejected actions. A cancellation exits 130.

### `src/commands/init.ts`

Flow: detect, refuse unsupported stacks, warn when nothing would be linted, prompt, await dependency versions with progress, `buildPlan`, print the plan's messages, uninstall removed ESLint packages first (npm with a lockfile only, #11; a failure warns and continues, a cancel stops before init writes any config), move other configs aside, `applyEntries`, record `.toolchain.json`, install, `husky`. No generator writes to disk; init finishes version lookups before planning or writing, so a failed or cancelled lookup leaves the project untouched.

- Refuses Vue, Nuxt, Svelte, SvelteKit, Astro and Angular before writing anything (`refuseUnsupported`), because those checkers embed the TS compiler API that TypeScript 7 does not ship, so the generated `typecheck` would pass while checking no component files.
- Warns, but still writes, when the project has no `.ts`/`.tsx`/`.mts`/`.cts` file: the config ignores `.js` and `lint-staged` matches only `.ts`/`.tsx`/`.mts`/`.cts`, so a green run would check nothing. Expo is exempt.
- Warns, without weakening the config, when a workspace package imports another whose types resolve neither through a tsconfig `references` entry nor through a built `.d.ts`. Those imports report under `no-unsafe-*` until they resolve, and `typecheck` fails on the same tree, so the warning names them instead of writing rules that check less. `unresolvedWorkspaceTypes` supplies the list.
- Moves other configs aside (renames to `.bak`) instead of deleting them, so the user keeps custom rules: every ESLint config, an existing `.oxlintrc.json`, and every commitlint config other than `commitlint.config.mjs`.
- Writes `.gitattributes` only when none exists, since an existing one may carry LFS filters.
- Keeps an existing `tsconfig.json`. A monorepo with no root tsconfig gets none, because an empty root config makes tsc check every package with the wrong options.
- The hooks follow the planned scripts (`effectiveScripts`: disk scripts with the planned ones applied), not the disk.
- In a monorepo, warns about workspace packages still on ESLint or on TypeScript below 7. It warns rather than rewrites, since package scripts and deps belong to the user.
- Ends by naming the supported stacks, so the boundary is visible without the README.

### `src/commands/scaffold.ts`

Validates the name and template, picks the package manager (`pnpm-monorepo` and `turbo` require pnpm), and runs the template's generator. `react` and `nextjs` await `create-vite` and `create-next-app` through `pmDlx()` and `runTask`; the rest write files directly. `create-vite` always gets `--no-immediate --no-interactive`, since the template is already chosen. `create-next-app` without `--yes` runs `interactive`, inheriting the terminal so its questions stay visible. Then it runs `git init` if needed, calls `init({ yes: true })`, and runs `lint:fix` and `format` so the new project passes its own checks. A failed Git, lint or format step warns and continues; a failed scaffolder stops the command, and cancellation stops it at any step with no ready message.

### `src/commands/doctor.ts` and `src/commands/update.ts`

- Both use the validated offline snapshot and root-only plan from `manifest/project.ts`. They share unsupported-stack checks and `--pm` validation with the existing commands. No workspace package is rewritten.
- Doctor compares hooks generated from current disk scripts. It performs no writes, registry lookups, install or Husky setup. Stale, conflict, unknown-origin and missing entries fail, as do absent required devDependencies and hook sources. Other local deletions, edits and obsolete entries pass. An `.oxlintrc.json` rule the user set stricter than the generated one (`error` over `warn`) counts as a local edit and passes, with a note that keeping it is safe. Declarations and hook sources do not prove installation or Git hook activation.
- `doctor --json` writes one document (`manifest`, `needsAction`, `next`, `rows`) to stdout in place of the report and lines, with the same exit code. Rows carry `disk`/`want` content as `null` when absent, plus `needsAction` and `stricter`; `base` is left out since it is only a hash. Errors still go to stderr with nothing on stdout.
- Update decides non-hook entries first, then generates hook wants from the scripts those decisions keep or write. It finishes both prompt stages and resolves only missing required dependencies before writes. Intentional script and hook deletions stay deleted; missing required dependencies are restored. Existing ranges and dependencies the generator dropped stay untouched.
- Interactive keep records the current generator hash; `--yes` keeps conflicts and unknown origins without a recorded choice, so doctor can still fail, and prints a `Next:` command that records them. Cancellation or a required prompt without a terminal aborts before writes.
- `--keep`/`--overwrite` patterns (`manifest/choices.ts`) are checked by `assertPattern` before `loadProject`: `*` only after `#`, so one pattern reaches at most one file. Each prompt stage applies `flagChoices` first, then fails on that stage's unused patterns (hook paths belong to the hook stage), then prompts or, with no terminal, throws a retry command. The retry carries every flag from the original call plus a `--keep` for each open row, so a hook-stage retry keeps first-stage overwrites. Flag checks run under `--yes` too.
- Update backs up whole files before conflict overwrites, prepares atomic writes and preserves modes. It runs `<pm> install` only after adding required devDependencies, then saves the applied-content manifest even if install failed. A failed install exits 1 and a cancelled one exits 130; both need the printed manual retry, and rerunning update will not retry it. Update runs no separate Husky setup command, though install can run the project's existing `prepare` lifecycle.
- Doctor ends with `Next: <cmd>` from `nextCommand` (`report.ts`): a `--keep` for every conflict and unknown-origin row, the bare command for any other actionable row or a missing manifest, and nothing otherwise. A `removed-locally` hook alone gets no command, since its repair line covers it.
- A missing tracked hook fails doctor with its repair: restore it from Git or remove that path from the manifest and run update. Update does not reverse intentional hook deletions on its own.

### `src/manifest/`

- `manifest.ts` validates the allowed paths, lowercase SHA-256 hashes and the optional `packageManager`, normalizes whole-file CRLF to LF, and hashes JSON with recursively sorted object keys and preserved array order. Serialization sorts manifest paths, writes `packageManager` before `entries` when known, uses two-space indentation and ends in LF. Missing differs from literal JSON null; required dependency presence hashes `true` rather than a version. It also owns `HOOK_FILES` and `isHookPath`, the single predicate for the two tracked hooks.
- `classify.ts` compares base, disk and generated hashes in the spec's order. `isStricterRule` compares plain severities on `.oxlintrc.json#rules.*` (array forms with options are not judged); when it holds, an unknown-origin or conflict becomes a local-edit, while a stale rule still updates, since the user never chose its value; `decide.ts` maps states and prompt choices to actions and the next base. Compare generated paths plus manifest paths, leaving untracked disk content alone.
- `report.ts` renders compared rows for doctor's report and update's per-file prompts: one group per state, a diff for stale, conflict and unknown-origin, a "keeping it is safe" note under a stricter local rule, an optional project footer, and a hook repair phrased for whether a manifest exists.
- `project.ts` validates JSON containers, snapshots inputs, injects offline dependency placeholders into `buildPlan`, and expands the plan into tracked entries. Track six whole files, oxlint keys/rules/string-array items, generated package scripts, `lint-staged` and required devDependency presence. `assertEntryPath` still accepts `config.commitizen`, which 2.2 manifests track, so update can remove it; removing the last `config` key drops `config`. Create-only `.gitattributes`/`tsconfig.json` and init's ESLint removals are excluded.
- `loadProject` resolves the package manager as `--pm`, then a lockfile or `devEngines`, then the manager recorded in `.toolchain.json`, then npm. The tree outranks the record, so a manager migration reports stale hooks instead of passing.
- `write.ts` prepares mutations without writes, preserves untracked values and existing key/item order, rechecks inputs, refuses unsafe targets and symlinks, and completes collision-safe backups before replacing content. The symlink walk covers only segments from the project root down, so a nested project pays nothing for its own ancestors. Content failure reports completed writes and leaves the old manifest intact. There is no cross-file rollback or concurrent-writer guarantee.

### `src/detectors/project.ts`

- `detect()` returns `ProjectInfo`: `framework`, `hasReact`, `hasProjectReferences`, `hasRootTsconfig`, `hasTypeScriptFiles`, `isMonorepo`, `packageManager`, `unresolvedWorkspaceTypes`, and `unsupported` when a refused stack is present.
- `detectPackageManager()` also returns the signal that chose the manager (`user-agent`, `lockfile`, `devEngines` or `default`). `detect()` reads `npm_config_user_agent` first, then lockfiles (`pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, `package-lock.json`), then `devEngines.packageManager`, then npm. Doctor and update pass `useUserAgent: false`, so the shell that invoked the CLI never decides the hooks; init keeps it, since a fresh project has no lockfile yet.
- `DetectionFiles` injects the file reads, so doctor and update detect from their validated snapshot instead of touching disk after the fact.
- Framework: `expo`, then `next`, then `express`, then `react`/`react-dom`, else `plain`. Expo wins because an Expo app depends on react too.
- Unsupported: `@angular/core`, `vue`, `nuxt`, `svelte`, `@sveltejs/kit` and `astro` (first match in that order).
- `hasTypeScriptFiles` walks up to six levels, capped at 5000 entries, skipping `node_modules`, build output and `.git`.
- Monorepo: a `workspaces` key, or a `packages:` list in `pnpm-workspace.yaml`.
- `pmExec()` gives `bun run`, `npm exec --` (so flags reach the command), or `<pm> exec`. `pmDlx()` gives `bunx`, `npx --yes`, `pnpm dlx` or `yarn dlx`.
- `workspacePackageDirs()` handles exact paths and one-level `dir/*` patterns only.
- `unresolvedWorkspaceTypes()` lists `package -> dependency` for every workspace import that resolves to neither a tsconfig `references` entry in the importing package nor the dependency's built `.d.ts`. It reads tsconfig references by regex, compares resolved paths case-insensitively on Windows, and skips a package with no tsconfig of its own, since the root config then decides.

### `src/generators/entry.ts`

- `Entry` is `{ path, want }`. A plain path is a whole file and `want` its content. `package.json#<top>` or `package.json#<top>.<key>` is one JSON key: `want` is its `JSON.stringify`'d value and `null` deletes it. The key splits at the first dot after `#`, so dependency names with dots work.
- `applyEntries` writes file entries, then reads `package.json` once, applies key entries in order and writes it back. An existing key keeps its position; a new one appends. A file entry with `want: null` throws, since nothing plans a file removal yet.

### `src/generators/plan.ts`

`buildPlan(targetDir, info, pm, deps, pkg?)` returns `{ entries, messages }`: static configs, `.gitattributes` when absent, commitlint, `.oxlintrc.json`, `tsconfig.json` (or an `info` message for each skip case), the `planPackageJson` entries and warnings, then the two hooks. It reads `package.json` once unless supplied and writes nothing. Dependencies are required: init supplies resolved versions; doctor/update supply offline placeholders and the validated package snapshot. Planning performs no registry lookup.

### `src/generators/oxlint.ts`

- `generateOxlintConfig` is `serializeOxlintConfig(buildOxlintConfig(info))`. `serializeOxlintConfig` needs no `ProjectInfo`, so a merged config can be serialized too.
- Plugins: `typescript`, `unicorn`, `import`; React adds `react` and `jsx-a11y`; Next.js adds `nextjs`.
- `correctness` category on as `error`, plus the typescript-eslint recommended and type-checked rules oxlint doesn't turn on by default, so v2 enforces what v1 did.
- `import/no-cycle` and `import/no-duplicates` warn, `import/no-self-import` errors.
- Express relaxes four `no-unsafe-*` rules to `warn`.
- `options.typeAware` is on for every project, monorepos included: tsgolint follows a tsconfig reference to a workspace package's source with nothing built, and a built `.d.ts` resolves without one. `init` warns, and lists the imports, when neither holds, rather than writing weaker rules. The lint scripts don't pass `--type-aware`, so this setting decides.
- Expo drops `**/*.{js,mjs,cjs}` from `ignorePatterns` (config plugins and Metro config are `.js`, and so are some sources), turns `typescript/no-require-imports` off, sets the 14 React Compiler rules to `warn`, and adds an `overrides` entry dropping `react/rules-of-hooks` to `warn` in `**/*.test.{ts,tsx}`. Every other framework keeps the `.js` ignore and has no `overrides`.
- The plugins array and Expo's `files` glob are inlined by string replacement after `JSON.stringify`, because Prettier joins short arrays and a fresh `init` must pass its own `prettier --check`. Only arrays that fit inside print width are inlined, so `update` can serialize a merged user config without emitting a line Prettier would rewrap.

### `src/generators/husky.ts`

- `generateHuskyHooks(scripts, pm)` returns `{ preCommit, commitMsg }` from the scripts it's given; it reads no file.
- `withHookWants(entries, scripts, pm)` re-wants the two hook entries from those scripts, and `isHookPath` names them. Doctor and update both use it, so the re-want lives in one place.
- `pre-commit`: `next typegen` when the final `lint` script starts with it (Next.js 15.5+, since lint-staged calls oxlint directly), then `lint-staged`, then `typecheck` if the script exists, then `test` if the script exists and isn't npm's "no test specified" placeholder.
- `commit-msg`: `commitlint --edit "$1"`, quoted so paths with spaces work.

### `src/generators/package-json.ts`

- `planPackageJson(pkg, info, toolchainDeps)` returns key entries (scripts, `lint-staged`, removed and added devDependencies) and its warnings as messages. It reads and writes nothing.
- Scripts: `format`, `format:check`, `lint`, `lint:fix`, `lint:strict`, `prepare`, `typecheck` (`tsc -b` when the root tsconfig has project references; Next.js 15.5 and later prefix `next typegen &&` to `typecheck`, `lint`, `lint:fix` and `lint:strict`, so tsc and type-aware oxlint see the generated route types). A monorepo with no root tsconfig keeps its own `typecheck`.
- lint-staged: `oxlint --fix`, then a plain `oxlint`, then Prettier, so a fix that leaves an error fails the hook. Both oxlint steps pass `--no-error-on-unmatched-pattern`, because the glob matches ignored files (`*.config.*`, `components/ui`) and oxlint exits 1 when every file it gets is ignored (#7). The code glob is `*.{js,jsx,cjs,mjs,ts,tsx,mts,cts}` for Expo and `*.{ts,tsx,mts,cts}` otherwise; `*.{json,md,css}` runs Prettier.
- Removes ESLint devDependencies (`ESLINT_DEP` regex) and warns when TypeScript moves up to 7.
- Caps `typescript` at `^5.9.3` (`CAPPED_TYPESCRIPT_RANGE`, gate `nextCapsTypeScript` beside `hasNextTypegen`) instead of upgrading to 7 when the framework is next and the range's first numbers are below 16.5 (#19): Next before 16.5 transpiles `next.config.ts` through the TS 5 `ts.sys` shape TS 7 removed. The cap warning replaces the TS 7 upgrade warning, and only applies when `typescript` is among the toolchain deps. `update.ts` applies the same cap when restoring a missing `typescript`; existing ranges stay untouched.

### `src/generators/static-configs.ts`

- `GITATTRIBUTES` (`* text=auto eol=lf`, `*.sh text eol=lf`), plus `.editorconfig`, `.prettierrc`, `.prettierignore` and the commitlint config. `init` writes `.gitattributes` only when the project has none.

### `src/generators/tsconfig.ts`

Strict, ES2022, bundler resolution, `verbatimModuleSyntax`. `nodeApp` switches to NodeNext with `src` to `dist` (plain and express templates). There is no monorepo variant: `init` writes no root tsconfig in a monorepo that lacks one, and the monorepo templates write their own solution-style root config. Emits nothing TypeScript 7 dropped (`baseUrl`, `moduleResolution: node`, `target: es5`).

### `src/utils/process.ts` and `src/utils/progress.ts`

- `runCommand` runs the CLI's own command strings in capture, stream, or inherited-terminal mode. It caps captured stdout at 1 MiB and shares signal listeners across running commands. Pass user directory paths as `cwd`.
- `withProgress` wraps registry lookups. `runTask` streams output off a terminal and shows compact Clack output on a terminal, with the full log path on failures or when it truncates diagnostics. Interactive tasks inherit the terminal.
- `@clack/prompts` is pinned because the spinner needs a workaround for raw stdin on Windows. Verify Ctrl+C in a real Windows terminal when bumping it.

### `src/utils/versions.ts`

Asks npm asynchronously for the newest stable release at least a day old (`pickSettledVersion`), so pnpm 11's default `minimumReleaseAge` doesn't add exclude lines. Registry metadata is validated before use, and only successful results are cached. `getVersions(names, signal?)` runs lookups concurrently through `runCommand` in capture mode; a failed batch aborts and awaits its remaining children before rejecting. Cancellation stays typed rather than becoming a network error. TypeScript remains synchronous and fixed at `^7.0.2`; the Next <16.5 cap (#19) overrides that range in `planPackageJson` and in update's missing-dependency restore, while `getTypescriptVersion()` itself stays at `^7.0.2`. `TOOLCHAIN_DEP_NAMES` supports offline planning; `getToolchainDeps(names?, signal?)` resolves only the selected missing packages for update, or all packages for init. Express and monorepo template factories await their registry versions; shared monorepo file generation stays synchronous with one supplied Node types range.

## Key Design Decisions

1. ESM throughout (`"type": "module"`, `.js` import extensions).
2. One linter, no ESLint fallback. perfectionist, react-you-might-not-need-an-effect and `import/no-useless-path-segments` have no oxlint port, so v2 dropped them.
3. Move aside, never delete, any config the user already has.
4. Warn about workspace packages instead of rewriting them; `init` only touches the root.
5. Refuse frameworks whose checker needs the TS compiler API instead of warning, because `tsc --noEmit` exits 0 on them and the user would see a green check that means nothing. A `.js`-only project gets a warning and the configs, since it can grow into TypeScript.
6. `.js` stays in the lint run only for Expo, where config plugins and Metro config are plain JavaScript.
7. Type-aware lint is on in monorepos too, since `oxlint-tsgolint` follows tsconfig references to source and needs no build. A workspace import that resolves to neither a reference nor a built `.d.ts` got a config with the rules off at first, and that lost: the check read `dist/` on the machine running `init`, so a dev machine with a recent build wrote the rules on for CI and teammates too. The config is now the same everywhere and `init` names the imports that won't resolve.
8. Commit `.toolchain.json` as the shared generator base. Use doctor/update for an existing setup; rerunning init replaces generated configs. Do not infer a base from a package version or stamp unknown disk content without a choice.

## Build & Development

```bash
pnpm run build        # Compile TypeScript to dist/
pnpm run dev          # Watch mode
pnpm run lint         # oxlint
pnpm run lint:fix     # oxlint --fix
pnpm run lint:strict  # oxlint --deny-warnings
pnpm run typecheck    # tsc --noEmit
pnpm run format       # Prettier
pnpm run format:check # Prettier, check only
pnpm test             # Vitest
pnpm run smoke        # Scaffold every template from the packed CLI and check it (slow, needs network)
node bin/index.js doctor --pm pnpm # Check this repo's generated entries after build
```

This repo uses its own toolchain. `.oxlintrc.json`, `.husky/pre-commit` and `.husky/commit-msg` are what `generateOxlintConfig` and `generateHuskyHooks` produce for this repo (a plain pnpm project), byte for byte, so they double as a check on the generators. Don't hand-edit them: when you change `oxlint.ts` or `husky.ts`, update these files to the new output in the same commit. The pre-commit hook runs lint-staged, typecheck and tests. Running `pnpm run format` reflows unrelated files; revert those before committing.

The repo's `.toolchain.json` was adopted through the built update command after comparing generator bytes. Keep it with generator changes and check doctor afterward. Smoke runs doctor with an explicit per-case package manager after lint/typecheck/format/build, recording `logs/doctor.log`; the explicit manager prevents the parent pnpm environment from selecting hooks for an npm case.

CI is `.github/workflows/ci.yml`: lint, typecheck, test and build on Node 20 and 22 for every push to `main` and every PR. Its `node-floor` job builds on 22, then installs the packed CLI with `--engine-strict` on exactly Node 20.12.0 and runs `doctor` and `init` there, since the test job's Node 20 is the newest 20.x and Vitest and pnpm aren't checked at the floor. `.github/workflows/smoke.yml` runs `pnpm run smoke` on pnpm 11 and 12 weekly and on demand, because `versions.ts` installs each dependency's latest release, so a new major can break users with no change here.

Entry point: `bin/index.js` imports `dist/index.js`, built from `src/index.ts`.

## Generated Output (by `init`)

| File                     | Source                                                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| `.editorconfig`          | `static-configs.ts`                                                                       |
| `.prettierrc`            | `static-configs.ts`                                                                       |
| `.prettierignore`        | `static-configs.ts`                                                                       |
| `.gitattributes`         | `static-configs.ts`, only when the project has none                                       |
| `commitlint.config.mjs`  | `static-configs.ts`                                                                       |
| `.oxlintrc.json`         | `generators/oxlint.ts`, per framework                                                     |
| `tsconfig.json`          | `generators/tsconfig.ts`, only when none exists                                           |
| `.husky/pre-commit`      | `generators/husky.ts`                                                                     |
| `.husky/commit-msg`      | `generators/husky.ts`                                                                     |
| `package.json` (updated) | `generators/package-json.ts`: scripts, deps, lint-staged                                  |
| `.toolchain.json`        | `manifest/project.ts` tracked entries and `manifest/manifest.ts` hashes, recorded by init |

## Releasing

Versions are tagged `vX.Y.Z` and published with `pnpm publish`. `prepublishOnly` runs the build. Before tagging, run lint, typecheck, tests, build and `pnpm run smoke`, and add the version's section to `CHANGELOG.md`.
