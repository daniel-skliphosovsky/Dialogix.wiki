# Controls

Dialogix is eight controls plus one icon primitive. Use the whole messenger or take the pieces you
need.

| Control | Use it for | Details |
| --- | --- | --- |
| `ChatHeader` | Title, status, and leading/action slots over a rounded island. | [ChatHeader](ChatHeader) |
| `ChatView` | A virtualized, scrolling conversation with paging, empty state, and auto-scroll. | [ChatView](ChatView) |
| `ConversationListView` | A virtualized inbox with selection, keyboard support, and an empty state. | [ConversationListView](ConversationListView) |
| `MessengerView` | Inbox, active chat, and composer composed in one control. | [MessengerView](MessengerView) |
| `MessageBubble` | One message with author, text, timestamp, status, and outgoing alignment. | [MessageBubble](MessageBubble) |
| `MessageInput` | A growing composer with Enter to send and Shift+Enter for a new line. | [MessageInput](MessageInput) |
| `ProfileView` | Avatar, display name, clickable rows, and an edit affordance. | [Profiles](Profiles) |
| `ProfileEditorView` | Avatar, title, host-provided fields, Save/Cancel, and Enter/Escape shortcuts. | [Profiles](Profiles) |
| `IconPresenter` | A `Geometry`, `IImage`, or `Control` drawn with a fill and a stroke. | [Icons](Icons) |

## Composition

`MessengerView` is a thin wrapper around the primitives:

```text
MessengerView
├─ ConversationListView
├─ ChatHeader
├─ ChatView
└─ MessageInput
```

Everything inside is still a normal Dialogix control. When the built-in layout is not what you
want, compose the children yourself:

```xml
<Grid RowDefinitions="Auto,*,Auto">
    <dx:ChatHeader Grid.Row="0" Title="Guest" Status="Online" />
    <dx:ChatView Grid.Row="1" x:Name="Chat" />
    <dx:MessageInput Grid.Row="2" x:Name="Input" />
</Grid>
```

## Shared behavior

- **Data is external.** Controls accept any `IEnumerable`; live updates require
  `INotifyCollectionChanged`. No view models are required.
- **Templates are optional.** Pass controls directly or use `*Template` properties with your data.
- **Scrolling needs a bound.** `ChatView`, `ConversationListView`, and `MessengerView` own their
  scrolling. Give them a bounded height instead of putting them in an unconstrained `StackPanel`.
- **Keyboard and automation are built in.** See [Accessibility](Accessibility).
- **Palette, not host theme.** See [Theming](Theming).

## Style hooks

Each templated control has named template parts and pseudo classes; `IconPresenter` is a
`Decorator`. The common ones:

| Control | Pseudo classes | Template parts |
| --- | --- | --- |
| `MessageBubble` | `:outgoing` | `PART_Bubble`, `PART_Author`, `PART_Text`, `PART_Timestamp`, `PART_Status` |
| `MessageInput` | `:focused`, `:toolong` | `PART_Frame`, `PART_TextBox`, `PART_Counter`, `PART_SendButton`, `PART_Leading`, `PART_Action` |
| `ChatHeader` | — | `PART_Island`, `PART_Leading`, `PART_Title`, `PART_Status`, `PART_Action` |
| `ChatView` | — | `PART_Frame`, `PART_Scroll`, `PART_Items`, `PART_Empty`, `PART_LoadingMore`, `PART_LoadingBar`, `PART_LoadingContent`, `PART_ScrollToEnd` |
| `ConversationListView` | item `:selected`, `:focus-visible` | `PART_Frame`, `PART_Items`, `PART_Empty` |
| `MessengerView` | — | `PART_ListHost`, `PART_List`, `PART_Conversation`, `PART_Header`, `PART_Chat`, `PART_Input`, `PART_Placeholder` |
| `ProfileView` | item `:selected`, `:focus-visible` | `PART_Root`, `PART_Avatar`, `PART_Edit`, `PART_Name`, `PART_Items`, `PART_Image`, `PART_Placeholder` |
| `ProfileEditorView` | — | `PART_Root`, `PART_Title`, `PART_Avatar`, `PART_Fields`, `PART_Cancel`, `PART_Save`, `PART_Image`, `PART_Placeholder` |

Use `/template/` selectors only for the parts you actually need. The palette covers most styling;
see [Theming](Theming) for examples.
