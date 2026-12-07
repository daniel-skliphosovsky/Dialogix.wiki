# Troubleshooting

## Controls render as empty boxes

The library styles are missing. Add the Dialogix style dictionary after the host theme:

```xml
<Application.Styles>
    <FluentTheme />
    <StyleInclude Source="avares://Dialogix.Avalonia/Themes/Generic.axaml" />
</Application.Styles>
```

## The `dx` namespace is not found

Add the package and the namespace:

```xml
xmlns:dx="using:Dialogix.Avalonia.Controls"
```

If the package is installed but the namespace still fails, restore and rebuild the project.

## `ChatView` does not scroll or virtualize

Give it a bounded height: a `*` grid row, a `DockPanel` fill area, or an explicit `Height`. Do not
put `ChatView`, `ConversationListView`, or `MessengerView` inside an unconstrained `StackPanel`, and
do not wrap `ChatView` in another `ScrollViewer`. The controls own their scrolling.

## Messages do not appear or update

- `Messages` needs any `IEnumerable`; an empty or `null` collection shows the empty state.
- For live updates, use a collection that implements `INotifyCollectionChanged`:
  `ObservableCollection<T>` is the usual choice.
- If you use `MessageTemplate`, the item is the data context. Bind `Text`, `Author`, `Timestamp`,
  `IsOutgoing`, and `Status` from that item.
- If you mutate the collection from a background thread, marshal to the UI thread.

## New messages do not scroll to the bottom

By design, `ChatView` only follows new messages when the user is already at the bottom. If the user
is reading history, the view stays put. Call `Chat.ScrollToEnd()` from code after adding a message
when you want to force it.

Prefer adding to the existing collection so the view can preserve its scroll behavior and
anchors.

## Older messages load repeatedly

Check all three inputs:

- `HasMore` must be `false` when there is nothing older.
- `IsLoadingMore` must be `true` while the request is running.
- `LoadMoreCommand.CanExecute` must return `false` when a load is already running or there is no
  more data.

The view asks for another page when the content does not fill the viewport, so a short page can
trigger another request. That is expected until the viewport is filled or `HasMore` becomes
`false`. Apart from that fill-the-viewport case, it does not call again after a load until the user
scrolls away or the collection is replaced.

## The conversation selection disappears after a reorder

Use `ObservableCollection.Move` rather than remove-and-insert. The control restores selection after
a move. Keep item identity stable; replacing the item instance can lose the selection.

## A profile row click does not run `ItemCommand`

- `ItemCommand` must be set and `CanExecute` must return `true` for the item.
- A left-button click with more than 4 px of movement is treated as a drag, not a click.
- Child buttons handle their own clicks; the row command is not raised.
- For keyboard, select the row and press Enter or Space.

## `ProfileEditorView` Enter/Escape does nothing

- `SaveCommand` or `CancelCommand` must be set and `CanExecute(null)` must be true.
- `IsSaveOnEnterEnabled` and `IsCancelOnEscapeEnabled` must be true.
- The key event must reach the editor; a focused child that handles Enter or Escape will consume it
  first.

## A theme override does not apply

- Use `ResourceDictionary.ThemeDictionaries` with `Default` and `Dark`; `Default` is the light
  variant.
- Keep the `Dialogix` prefix and the exact key names from [Theming](Theming).
- Put a global override in `Application.Resources`; put a scoped override in the resources of a
  container above the controls.
- Do not replace a control theme unless you also preserve `DynamicResource` palette lookups.
- If you use a custom theme variant, provide a matching dictionary key.

## Dialogix controls do not match my host theme

That is intentional. Dialogix owns its palette so it looks the same under Fluent, FluentAvalonia,
or a custom host theme. Override the `Dialogix*` brushes for the colors you want. Use
`DialogixTextBoxTheme` on host text boxes that should match:

```xml
<TextBox Theme="{StaticResource DialogixTextBoxTheme}" Watermark="Search" />
```

## The send button is disabled or does nothing

The composer sends only when:

- `SendCommand` is set;
- the trimmed text is not empty;
- the text is not longer than `MaxLength`;
- `SendCommand.CanExecute(text)` returns `true`.

If Enter inserts a newline, check whether Shift is held or an IME composition is active.

## The browser demo shows a 404 or an integrity error

A cached `index.html` is pointing at asset names from a previous deploy. Do one hard refresh. The
current demo also reloads itself once with a cache-busting query if startup fails before the canvas
appears. See [Demo](Demo).

## The browser demo is blank or fails at startup

The native wasm is probably missing Skia:

```bash
dotnet workload install wasm-tools
dotnet publish demo/Dialogix.Avalonia.Demo.Browser/Dialogix.Avalonia.Demo.Browser.csproj \
  -c Release -o demo-pub -p:WasmBuildNative=true

native="$(find demo-pub/wwwroot/_framework -name 'dotnet.native.*.wasm' -print -quit)"
strings "$native" | grep -q SkiaSharp
```

CI runs the same check. Without `SkiaSharp`, the browser demo does not render.

## Headless tests fail after a collection or layout change

Run the dispatcher before asserting:

```csharp
Dispatcher.UIThread.RunJobs();
```

Use `Avalonia.Headless.XUnit`, build the control in the headless app, and avoid real timers. Assert
state and automation names rather than pixels.

## `dotnet restore` cannot find the package

The stable package is `Dialogix.Avalonia` version `1.1.0`. Previews are published from `main` and
use `1.1.0-preview.N`. Check the configured feed and whether prerelease versions are enabled.

## Profile lists do not scroll

`ProfileView` and `ProfileEditorView` do not scroll their row/field areas; they expect short
content. Host them in a `ScrollViewer` when the profile or form is long.

## Still stuck?

Open an issue with a minimal XAML/code sample, the package version, the target framework, the host
theme, and the steps to reproduce:

<https://github.com/daniel-skliphosovsky/Dialogix/issues>
