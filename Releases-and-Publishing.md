# Releases and Publishing

Dialogix publishes to nuget.org and GitHub Packages. `main` is the release branch; tags create
stable releases and GitHub releases. The current stable version is **1.1.0**.

- NuGet: <https://www.nuget.org/packages/Dialogix.Avalonia>
- GitHub Packages: `https://nuget.pkg.github.com/daniel-skliphosovsky/index.json`
- GitHub releases: <https://github.com/daniel-skliphosovsky/Dialogix/releases>
- Demo: <https://daniel-skliphosovsky.github.io/Dialogix/>

## Version rules

The publish job runs on `main` and on `v*` tags.

| Trigger | Package version | nuget.org | GitHub Packages | GitHub release | Pages |
| --- | --- | --- | --- | --- | --- |
| Tag `v1.2.3` | `1.2.3` | Yes | Yes | Yes | No |
| `main` push, base `1.2.3` | `1.2.3-preview.N` | Yes | Yes | No | Yes |
| `main` push, base `1.2.3-preview.5` | `1.2.3-preview.5.N` | Yes | Yes | No | Yes |

`N` is the GitHub Actions run number. The base version comes from
`<Version>` in `src/Dialogix.Avalonia/Dialogix.Avalonia.csproj`.

- A stable base publishes a preview package on every `main` push.
- A prerelease base appends the run number to the existing prerelease string.
- A tag publishes the exact tag version, without `v`.
- Tags do not deploy Pages. Pages deploys from `main`.

## Package contents

- `Dialogix.Avalonia` assembly for `net8.0` and `net10.0`.
- README and icon.
- MIT license expression.
- Repository URL and tags.
- Dependencies: Avalonia and `Avalonia.Controls.ItemsRepeater`.

## Release checklist

1. Decide the version and update `<Version>` in
   `src/Dialogix.Avalonia/Dialogix.Avalonia.csproj`.
2. Run the local checks:

   ```bash
   dotnet restore Dialogix.slnx
   dotnet format Dialogix.slnx --verify-no-changes --no-restore
   dotnet build Dialogix.slnx -c Release --no-restore
   dotnet test tests/Dialogix.Avalonia.Tests -c Release --no-build
   ```

3. Merge the release work through `develop` into `main`.
4. Wait for the `main` build to publish the preview package and deploy Pages.
5. Tag the release on `main` and push the tag:

   ```bash
   git tag v1.2.3
   git push origin v1.2.3
   ```

6. Wait for the `publish` job. It packs with the tag version, pushes to both feeds, and creates a
   GitHub release with generated notes.
7. Verify the package on nuget.org, the GitHub release, and the live demo.

## Notes

- NuGet versions are immutable. `--skip-duplicate` makes a rerun of the same version safe, but a
  new build must use a new version.
- The publish job needs `contents: write`, `id-token: write`, and `packages: write`; the deploy job
  needs `pages: write` and `id-token: write`.
- The `check` job runs build, test, and pack before `publish`; publish does not run if checks fail.
- The stable tag build still runs the test suite.
- The demo is deployed only from `main`, so a tag alone does not update the live site.

## Related

- [Building and Testing](Building-and-Testing)
- [Demo](Demo)
- [Contributing](Contributing)
