# Demo

The demo shows every public control in a small messenger shell. It runs as a desktop app and as a
browser app on GitHub Pages.

- Live demo: <https://daniel-skliphosovsky.github.io/Dialogix/>
- Desktop project: `demo/Dialogix.Avalonia.Demo`
- Browser project: `demo/Dialogix.Avalonia.Demo.Browser`

## Run locally

Desktop:

```bash
dotnet run --project demo/Dialogix.Avalonia.Demo
```

Browser:

```bash
dotnet workload install wasm-tools
dotnet run --project demo/Dialogix.Avalonia.Demo.Browser
```

For a release build with native Skia, see [Building and Testing](Building-and-Testing).

## What is in the demo

| Page | Shows |
| --- | --- |
| Message Bubble | Incoming/outgoing bubbles, author, timestamp, status, custom colors. |
| Message Input | Growing composer, limit counter, send behavior, slots. |
| Chat View | Auto-scroll, paging, empty state, scroll-to-end button. |
| Messenger | Inbox, selected conversation, header, chat, composer, placeholders. |
| Conversations | Selection, keyboard focus, reorder, empty state. |
| Theming | Scoped Ocean palette, per-element properties, scoped Matrix skin. |
| Profile | `ProfileView` and `ProfileEditorView`, keyboard save/cancel. |

The app shell uses FluentAvalonia for navigation and the host theme. The chat surfaces use
Dialogix. The dark-theme switch lives in the navigation pane footer and is visible while the pane
is open.

## Things to try

- Send with Enter; add a line with Shift+Enter; press Escape to blur.
- Scroll up in Chat View to trigger the older-message page; watch the scroll anchor stay put.
- Reorder conversations and confirm the selection follows the moved row.
- Open Profile, click rows, then edit and press Enter or Escape.
- Switch to the Theming page and compare the scoped Ocean palette, per-element styling, and the
  Matrix skin.

## Browser deployment

The browser demo deploys to GitHub Pages from `main`. Tags publish packages but do not deploy
Pages. The workflow:

1. publishes `Dialogix.Avalonia.Demo.Browser` with `-p:WasmBuildNative=true`;
2. verifies that `SkiaSharp` is present in `dotnet.native.*.wasm`;
3. writes `wwwroot/.nojekyll`;
4. uploads `demo-pub/wwwroot` as the Pages artifact;
5. deploys with `actions/deploy-pages`.

### Stale cache recovery

The browser build fingerprints its assets, so a deploy replaces the JavaScript and WebAssembly
filenames. A cached `index.html` can briefly point at files that no longer exist, which shows a 404
or an integrity error on `dotnet.*.js` and `*.wasm`.

The demo handles this on startup:

- if startup fails before the canvas appears, it adds a cache-busting `reload` query once and
  reloads the page;
- the flag is stored in `sessionStorage` so it does not loop;
- the flag is cleared once the canvas appears.

If you land on a page that predates this recovery script, do one hard refresh. After the new
`index.html` is cached, normal navigation is enough.

This is demo-specific deployment behavior. The library itself has no runtime cache logic.

## Related

- [Theming](Theming)
- [Building and Testing](Building-and-Testing)
- [Releases and Publishing](Releases-and-Publishing)
