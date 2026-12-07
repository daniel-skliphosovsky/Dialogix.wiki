# Dialogix

**Chat controls for Avalonia.** Build messenger interfaces without rebuilding the same bubbles.

[![NuGet](https://img.shields.io/nuget/v/Dialogix.Avalonia.svg)](https://www.nuget.org/packages/Dialogix.Avalonia)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/daniel.skliphosovsky/Dialogix/blob/main/LICENSE)
[![.NET](https://img.shields.io/badge/.NET-8%20%7C%2010-512BD4)](https://dotnet.microsoft.com/)
[![Avalonia](https://img.shields.io/badge/Avalonia-12-8B44F7)](https://avaloniaui.net/)

Dialogix is a focused set of Avalonia controls: a conversation, a composer, a header, message
bubbles, a conversation list, a ready messenger layout, and a profile screen with an editor. You
place the controls, keep the data, and keep your app's navigation and storage.

The controls ship with one palette and do not depend on the host theme. Override the palette once
and every Dialogix control follows it in light and dark themes.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install the package, include the styles, and render your first chat. |
| [Controls](Controls) | The full control map and where to go next. |
| [ChatView](ChatView) | Messages, templates, paging, auto-scroll, and empty states. |
| [MessageInput](MessageInput) | The growing composer, send behavior, and limits. |
| [MessengerView](MessengerView) | Inbox, active chat, and composer in one control. |
| [Theming](Theming) | Palette keys, scoped overrides, pseudo classes, and template parts. |
| [Demo](Demo) | The live demo, desktop/browser runs, and deployment notes. |
| [Troubleshooting](Troubleshooting) | Common setup, data, keyboard, and browser issues. |
| [Accessibility](Accessibility) | Automation names, keyboard behavior, focus, and contrast. |
| [Architecture](Architecture) | Project layout, virtualization choices, palette design, and CI. |

More: [ChatHeader](ChatHeader), [ConversationListView](ConversationListView),
[MessageBubble](MessageBubble), [Profiles](Profiles), [Icons](Icons),
[Building and Testing](Building-and-Testing), [Releases and Publishing](Releases-and-Publishing),
[Contributing](Contributing).

## Install

```bash
dotnet add package Dialogix.Avalonia
```

Requirements:

- Avalonia 12
- .NET 8 or .NET 10
- A desktop or browser Avalonia target

The package targets `net8.0` and `net10.0`. The demo is built for .NET 10.

## Include the styles

```xml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Application.Styles>
        <FluentTheme />
        <StyleInclude Source="avares://Dialogix.Avalonia/Themes/Generic.axaml" />
    </Application.Styles>
</Application>
```

Any host theme works. Dialogix supplies its own control themes, text box theme, and scrollbars, so
you do not have to repair Fluent parts in your application.

## Live demo

- Browser demo: <https://daniel-skliphosovsky.github.io/Dialogix/>
- Package: <https://www.nuget.org/packages/Dialogix.Avalonia>
- Source: <https://github.com/daniel.skliphosovsky/Dialogix>

## Design principles

- **Small pieces, not a framework.** Use one control or the whole messenger layout. Every part is
  still a normal Dialogix control.
- **Your data stays yours.** Bind any `IEnumerable`; live updates need
  `INotifyCollectionChanged`. View models are rendered through `DataTemplate`s.
- **One palette.** The library paints itself from `Dialogix*` brushes. A scoped override recolors a
  subtree without replacing templates.
- **Keyboard and automation first.** Actions have stable automation names and the built-in
  interactions work with the keyboard.

## What Dialogix does not do

- It does not send, store, or synchronize messages.
- It does not provide routing, authentication, or a data layer.
- It does not force a window layout. `MessengerView` is a convenience; the primitives remain
  available for a different composition.

## License

MIT. See [LICENSE](https://github.com/daniel.skliphosovsky/Dialogix/blob/main/LICENSE).
