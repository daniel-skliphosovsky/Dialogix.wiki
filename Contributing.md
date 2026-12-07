# Contributing

Thanks for improving Dialogix. Keep changes small, test behavior, and keep the public surface
composable.

## Branch flow

`develop` is the integration branch; `main` is the release branch.

```bash
git switch develop
git pull --ff-only
git switch -c feature/my-change

# work, commit, push
git push -u origin feature/my-change
gh pr create --base develop
```

After the change is in `develop`, merge `develop` into `main` with a pull request. Keep `develop`;
do not delete it when promoting to `main`.

> Keep `develop`. Do not pass `--delete-branch` when merging `develop` into `main`; GitHub would
> delete the head branch.

## Commits

Use an imperative subject and grouped body sections:

```text
Add message status template

Lib:
- Add StatusTemplate to MessageBubble.

Tests:
- Cover text and view-model status rendering.

Demo:
- Show a delivery status in the bubble page.
```

Common sections: `Lib`, `Tests`, `Demo`, `Docs`, `CI`, `Release`. Keep one logical change per
commit.

## Checks

Run these before opening a PR:

```bash
dotnet restore Dialogix.slnx
dotnet format Dialogix.slnx --verify-no-changes --no-restore
dotnet build Dialogix.slnx -c Release --no-restore
dotnet test tests/Dialogix.Avalonia.Tests -c Release --no-build
```

CI runs the same format check on every PR. PRs to `develop` and `main` also build, test, and pack.
Other PRs only restore and format.

## Tests

- Add headless tests for behavior changes: selection, paging, keyboard handling, send rules, empty
  states, palette application, automation names.
- Use `Avalonia.Headless.XUnit`; run `Dispatcher.UIThread.RunJobs()` after layout or collection
  changes.
- Prefer stable assertions over timing. The suite has no browser automation.
- If a browser-only change needs verification, include the manual steps in the PR and keep the CI
  native-asset check green.

## Code style

- `.editorconfig` is the source of truth; `.cs` files have no final newline.
- Keep UI text in English.
- Follow the existing `TemplatedControl` pattern: styled properties with sensible defaults, template
  parts, palette resources, and no view-model dependency.
- Use `DynamicResource` for `Dialogix*` brushes; do not hard-code theme colors in templates.
- Keep automation names and keyboard behavior stable unless the change is intentional and tested.
- Avoid new dependencies. Package versions live in `Directory.Packages.props`; Dependabot proposes
  updates.

## Documentation

- User-facing documentation lives in this wiki.
- `README.md` is packed into the NuGet package; keep it accurate for installation, controls, and
  theming.
- Do not add generated files, build output, or local tool caches to the repository.
- If you add or rename a public property, update the relevant control page and the wiki sidebar.

## Pull request checklist

- [ ] The change is focused and described.
- [ ] Format, build, and tests pass locally.
- [ ] New behavior has a headless test.
- [ ] Public API changes are documented.
- [ ] Palette/template changes work in light and dark variants.
- [ ] Browser-facing changes keep the native Skia check green.
- [ ] No generated artifacts or secrets are included.
- [ ] `develop` is intact.

## Related

- [Building and Testing](Building-and-Testing)
- [Releases and Publishing](Releases-and-Publishing)
- [Architecture](Architecture)
