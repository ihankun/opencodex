# OpenCodex Desktop

The OpenCodex Desktop app, built with Electron.

## Development

```bash
bun install
bun dev
```

## Build

`bun run build` prepares `resources/` (icons, metainfo and the bundled CLI) and builds the app into `out/`.
`bun run pack` then packages it, unsigned, for the release workflow to sign: a `.app` tarball on macOS,
the unpacked app on Windows, and AppImage/deb/rpm on Linux. `bun run package` runs both and builds the platform
installer instead: an NSIS `.exe` on Windows, `.dmg` + `.zip` on macOS, and AppImage/deb/rpm on Linux, all in
`dist/desktop/` at the repository root. `bun run package` defaults to the prod channel (OpenCodex identity and
icon); set `OPENCODE_CHANNEL=dev` or `beta` for the other identities.

```bash
# Signed-app inputs for the release workflow (unsigned here).
bun run build && bun run pack

# Local installers, unsigned.
bun run package
```

Local macOS installers are ad-hoc signed unless `OPENCODE_DESKTOP_SIGN_IDENTITY` names a code-signing
identity, for example a self-signed certificate created in Keychain Access (Certificate Assistant → Create
a Certificate, Code Signing) and trusted for code signing:

```bash
OPENCODE_DESKTOP_SIGN_IDENTITY="OpenCodex Local Signing" bun run package
```

A stable identity keeps the app's macOS Keychain and Files-and-Folders grants across rebuilds; ad-hoc builds
get a new identity each time and ask again. A self-signed identity is trusted only for the user who created
it, so local-signed installers are for that machine: distribute the release workflow's notarized builds
instead.

Packaging bundles `packages/cli/dist/<target>`. A prod build whose CLI version differs from the app version is
rebuilt automatically for the `latest` channel; build it yourself when it is missing. A `local` channel build
registers `service-local.json`, which the desktop does not read:

```bash
OPENCODE_CHANNEL=latest OPENCODE_VERSION=2.3.0 bun run --cwd packages/cli build --single --baseline
```

Both read the same environment as every other release package:

| Variable           | Meaning                                                                                                         |
| ------------------ | --------------------------------------------------------------------------------------------------------------- |
| `OPENCODE_CHANNEL` | `dev` (default), `beta`, or `latest`/`prod`. Picks the app identity, icons and bundled CLI.                     |
| `OPENCODE_VERSION` | Version stamped into the app and its packages.                                                                  |
| `OPENCODE_TARGET`  | `darwin-arm64`, `darwin-x64`, `windows-arm64`, `windows-x64`, `linux-x64`, `linux-arm64`. Defaults to the host. |

The CLI is placed outside `app.asar` in the application's resources directory, and packaging fails if it is missing.
`bun run build` uses `packages/cli/dist` when that holds the target's CLI. Otherwise `dev` (and `local`, unset or unrecognized)
downloads the published dev CLI, `beta` downloads the beta CLI, and `prod`/`latest` fail.

`bun dev` is separate from packaging: it uses local renderer/server mode, the dev app identity, and the CLI source by
default. `bun dev --download-server <version>` instead downloads that CLI version for local development.

## Beta channel

Every push to the `beta` branch publishes OpenCodex Beta (`ai.opencodex.desktop.beta`) as version `0.0.0-beta-<run>` to
the `beta` update channel. Beta publishes only the desktop app; the CLI and SDK packages ship
from `dev`. Packaged builds update from the GitHub Releases feed at `ihankun/opencodex`, for example
`opencodex-mac-arm64.dmg` or `opencodex-win-x64.exe`. Installed builds update in place on every platform.

## Startup benchmark

`perf/startup.bench.ts` times a launch with [strobe](https://github.com/anomalyco/strobe), from process spawn to what a
person waits for, in pairs of launches of two builds with an interval per case. Every launch runs in a private home
(its own `%APPDATA%`, XDG folders, database, config and service registration, the developer's `OPENCODE_*`, `OTEL_*`
and `SENTRY_*` environment removed), so it never touches the developer's app, profile or live service.

| Case                            | Launch                                                                              | Ends on      |
| ------------------------------- | ----------------------------------------------------------------------------------- | ------------ |
| launch to Home                  | Profile kept from earlier launches; the service already runs, from the bundled CLI. | Home         |
| launch to a restored tab        | Profile kept; the first launch's onboarding draft is restored.                      | The composer |
| launch to Home, service stopped | Profile kept; the desktop spawns its service.                                       | Home         |
| first launch                    | No profile or GPU shader caches: right after an install, onboarding opens a draft.  | The composer |
| dev start to Home               | `bun dev:desktop` with Vite's caches and `out` deleted.                             | Home         |

```bash
# A returning user's launches of two packaged builds (pack each with OPENCODE_CHANNEL=beta or prod), or two installed
# channels.
strobe bench perf/startup.bench.ts --target desktop --base exe:<old>/OpenCodex.exe --head exe:<new>/OpenCodex.exe
strobe bench perf/startup.bench.ts --target desktop --base app:opencodex --head app:opencodex-beta

# The first launch after an install.
strobe bench perf/startup.bench.ts --target install --base app:opencodex --head app:opencodex-beta

# The dev loop's cold start, dev against this checkout.
strobe bench perf/startup.bench.ts --target dev --base origin/dev --head .
```

strobe runs on Windows, macOS and Linux. Windows measures the most; on macOS a packaged launch needs a build whose bundle
id this account has never run (`packages/app/perf/README.md` lists what each OS gives).

Besides `launch.ready`, each launch reports its milestones as `launch.<name>` in ms since spawn: the main process's own
marks from its log (`entry`, `electron`, `window`, `served`, `bundle`, `logging`, `storage`, `init`, `layers`,
`visible`, `service.starting`, `service.ready`; `src/main/lifecycle/marks.ts`), or each step of the dev command's
output. `launch.painted` and `launch.settled` are when the window's pixels first and last changed, `cpu.work` is the CPU
every process used until ready, and `launch.node.*` is Node's bootstrap timing in builds that accept `--inspect`. The
first launch of each build is discarded, because a new binary pays the antivirus scan. The packaged
returning-user cases keep the GPU shader caches their build compiled in earlier launches, as a person's machine has
them; `first launch` starts each launch without them. `--why always` adds a profiled
launch per build: the main process and the renderer, both from their first statement.

A packaged beta or prod build registers itself as the `opencodex://` handler when it starts, even from the bench; the
installed app takes the registration back on its next launch. Those channels run with `HTTPS_PROXY` pointed at a
closed port (`--offline` forces it for dev) so the updater's first check fails fast instead of reaching GitHub.
