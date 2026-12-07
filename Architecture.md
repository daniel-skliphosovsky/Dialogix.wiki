# Architecture

Dialogix is one package with three layers: controls, themes, and the demo. The controls are
independent of any data layer or MVVM framework; the themes own the look; the demo proves the
composition in desktop and browser targets.

## Project layout

```text
Dialogix/
├─ src/Dialogix.Avalonia/
│  ├─ Controls/
│  │  ├─ Chat/          ChatView, MessageInput, ChatHeader, ConversationListView,
│  │  │                 MessengerView, MessageBubble
│  │  ├─ Profile/       ProfileView, ProfileEditorView
│  │  └─ Primitives/    IconPresenter
│  ├─ Themes/
│  │  ├─ Chat/          ControlThemes for the chat controls
│  │  ├─ Profile/       ControlThemes for the profile controls
│  │  ├─ Primitives/    TextBox, ScrollBar, ScrollViewer themes
│  │  └─ Resources/     Colors.axaml, Icons.axaml
│  └─ Assets/
├─ demo/
│  ├─ Dialogix.Avalonia.Demo/           Desktop demo
│  └─ Dialogix.Avalonia.Demo.Browser/   Browser demo
└─ tests/Dialogix.Avalonia.Tests/       Headless xUnit tests
```

## Controls

- The public controls are `TemplatedControl`s, except `IconPresenter`, which is a `Decorator`.
- Data flows through Avalonia properties. Collections are any `IEnumerable`; live updates use
  `INotifyCollectionChanged`.
- There is no required view model base class and no command type. `ICommand` is the only command
  contract.
- Controls expose user content through `*Content`, `*Template`, and slot properties. `MessageInput`
  and `ChatHeader` have leading/action slots; `MessengerView` forwards header and composer slots.
- Read-only state is exposed directly: `ChatView.IsEmpty`, `ChatHeader.HasContent`,
  `ConversationListView.IsEmpty`, and `MessengerView.HasConversation`.
- `MessageBubble` is intentionally text-centric. Use `Status` for a small trailing badge and
  compose other visuals around the bubble.

## Virtualization and scrolling

`ChatView` uses an `ItemsRepeater` with a `StackLayout` inside its own `ScrollViewer`. That gives
variable-height messages, spacing, and cheap long conversations. It keeps a stick-to-bottom state,
preserves the anchor when paging prepends older messages, and asks for another page when the
loaded content does not fill the viewport.

`ConversationListView` uses a `ListBox` with a `VirtualizingStackPanel` because selection semantics
and keyboard navigation come from `ListBox`. `ProfileView` uses a non-scrolling `ListBox` for rows;
its lists are expected to be short.

The controls own their scrolling. Hosting them in an unconstrained `StackPanel` removes the bound
height they need for virtualization and scroll behavior.

## Templates and palette

`Themes/Generic.axaml` merges the palette and icon resources and includes the control themes. The
DEFAULT palette is a pair of theme dictionaries (`Default` and `Dark`); every Dialogix theme uses
`DynamicResource` for the `Dialogix*` brushes. That is what makes global and scoped palette
overrides work without replacing templates.

Dialogix does not override the host theme. It ships its own `TextBox`, `ScrollBar`, and
`ScrollViewer` themes for the parts it paints, and exposes `DialogixTextBoxTheme` for host fields
that should match.

See [Theming](Theming) for keys and [Controls](Controls) for template parts.

## Demo

The demo has two heads:

- `Dialogix.Avalonia.Demo` is the desktop app shell. It uses FluentAvalonia for the app chrome and
  Dialogix for the chat surface.
- `Dialogix.Avalonia.Demo.Browser` is the WebAssembly target. It publishes with native Skia and is
  deployed to GitHub Pages from `main`.

The demo pages cover bubbles, the composer, `ChatView`, `MessengerView`, conversations, theming, and
profiles. The theming page includes a scoped Ocean palette, per-element styling, and a scoped
Matrix skin.

See [Demo](Demo) and [Building and Testing](Building-and-Testing).

## Package and pipeline

- Package: `Dialogix.Avalonia`, targets `net8.0` and `net10.0`, MIT, README and icon packed.
- Dependencies: Avalonia 12; the demo uses FluentAvalonia.
- CI: restore, format, build, test, pack; browser publish uses `WasmBuildNative=true`; the workflow
  verifies Skia in the native wasm, writes `.nojekyll`, and deploys Pages from `main`.
- Releases: tag `v*` publishes a stable package and GitHub release; `main` pushes publish preview
  versions and deploy Pages.

See [Releases and Publishing](Releases-and-Publishing).

## Design constraints

- Keep the public surface small and composable; avoid a framework inside the library.
- Keep the palette the single source of color; avoid hard-coded colors in templates.
- Keep keyboard and automation names stable.
- Keep the browser demo native-Skia-compatible and deployable as static files.
- Keep the package free of the demo and test projects.
