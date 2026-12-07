# Building and Testing

The repository is a .NET 10 solution with a library, a desktop demo, a browser demo, and a headless
test project.

## Prerequisites

- .NET SDK 10.0.100 or newer. `global.json` pins `10.0.100` with `latestFeature` roll-forward.
- The `wasm-tools` workload for browser builds and publishing.
- Git.

```bash
dotnet --version
dotnet workload install wasm-tools
```

## Restore, format, build, test

```bash
dotnet restore Dialogix.slnx
dotnet format Dialogix.slnx --verify-no-changes --no-restore
dotnet build Dialogix.slnx -c Release --no-restore
dotnet test tests/Dialogix.Avalonia.Tests -c Release --no-build
```

The solution file is `Dialogix.slnx`. If you run `dotnet test` without `--no-build`, build first or
drop `--no-build`.

Package versions are centralized in `Directory.Packages.props`. Add or update versions there, not
in individual projects.

## Pack

```bash
dotnet pack src/Dialogix.Avalonia/Dialogix.Avalonia.csproj \
  -c Release --no-build -o artifacts
```

The package targets `net8.0` and `net10.0`, packs the README and icon, and depends on Avalonia and
`Avalonia.Controls.ItemsRepeater`.

## Run the demos

Desktop:

```bash
dotnet run --project demo/Dialogix.Avalonia.Demo
```

Browser:

```bash
dotnet workload install wasm-tools
dotnet run --project demo/Dialogix.Avalonia.Demo.Browser
```

Local browser runs may use the interpreter. The Pages build uses native Skia:

```bash
dotnet publish demo/Dialogix.Avalonia.Demo.Browser/Dialogix.Avalonia.Demo.Browser.csproj \
  -c Release -o demo-pub -p:WasmBuildNative=true
```

## Publish checks

The Pages build performs two checks that matter for the browser demo:

```bash
native="$(find demo-pub/wwwroot/_framework -name 'dotnet.native.*.wasm' -print -quit)"
test -n "$native"
strings "$native" | grep -q 'SkiaSharp'
touch demo-pub/wwwroot/.nojekyll
```

- The native wasm must contain `SkiaSharp`; without it the browser demo renders blank or fails at
  startup.
- `.nojekyll` lets GitHub Pages serve the `_framework` directory.

No Playwright or browser automation is used. The suite is headless.

## Tests

`tests/Dialogix.Avalonia.Tests` targets `net10.0` and uses `xunit.v3` with
`Avalonia.Headless.XUnit`. It references the Fluent theme and Inter fonts so control templates
render in the headless app.

When you add a test that changes layout or an observable collection, run the dispatcher before
asserting:

```csharp
Dispatcher.UIThread.RunJobs();
```

Prefer asserting control state, automation names, selection, and collection behavior over pixels.
Cover the behavior you changed, including keyboard and edge cases.

## CI

| Event | Restore + format | Build / test / pack | Publish package | Deploy Pages |
| --- | --- | --- | --- | --- |
| PR to `develop` or `main` | Yes | Yes | No | No |
| PR to another branch | Yes | No | No | No |
| Push to `develop` | Yes | Yes | No | No |
| Push to `main` | Yes | Yes | Preview | Yes |
| Push to another branch | Yes | No | No | No |
| Tag `v*` | Yes | Yes | Stable + GitHub release | No |

The workflow uses `ubuntu-24.04` and the .NET 10 SDK. `FULL` is true for `develop`, `main`, PRs
targeting them, and `v*` tags. `MAIN` is true only for `main`, so only `main` builds and deploys the
browser demo.

For release versions and the tag flow, see [Releases and Publishing](Releases-and-Publishing).

## Troubleshooting

- `dotnet: command not found`: install the .NET 10 SDK and reopen the shell.
- `wasm-tools` errors: run `dotnet workload install wasm-tools` and retry.
- Browser demo blank after publish: check the Skia string in `dotnet.native.*.wasm`.
- Format check fails: run `dotnet format Dialogix.slnx` and review the diff.
- NuGet audit reports a vulnerable package: update the central version in
  `Directory.Packages.props` or the affected project; do not disable audit globally to hide the
  warning.
