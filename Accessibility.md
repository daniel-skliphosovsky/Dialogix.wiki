# Accessibility

Dialogix includes automation names, keyboard behavior, visible focus states, and selectable
message text. Use the built-in behavior where it fits, and add names to your own icon-only content.

## Automation names

| Element | Name |
| --- | --- |
| Composer text box | The current `Watermark` value |
| Send button | **Send message** |
| Scroll-to-end button | **Scroll to latest message** |
| Conversation list | **Conversations** |
| Profile details list | **Profile details** |
| Edit profile button | **Edit profile** |
| Save profile button | **Save profile** |
| Cancel editing button | **Cancel editing** |

The composer text box uses `Watermark` as its automation name. Set a meaningful watermark such as
`"Message"` or `"Reply to Alex"`; an empty watermark leaves the text box without a useful name.

`ChatHeader`, `MessageBubble`, and profile rows expose their text content. Icon-only content that
you add through slots is your responsibility:

```xml
<Button AutomationProperties.Name="Attach a file">
    <dx:IconPresenter Source="{StaticResource MyAttachIcon}" />
</Button>
```

## Keyboard

| Area | Keys | Behavior |
| --- | --- | --- |
| Composer | `Enter` | Sends when the text is non-empty and `SendCommand` can execute. |
| Composer | `Shift+Enter` | Inserts a newline. |
| Composer | `Escape` | Clears keyboard focus. Ignored during IME composition. |
| Conversation list | `Tab`, arrow keys | Moves focus into the list and changes the selected conversation. |
| Profile rows | `Tab`, arrow keys | Moves focus and selection through the rows. |
| Profile rows | `Enter`, `Space` | Runs `ItemCommand` for the selected row. |
| Profile editor | `Enter` | Runs `SaveCommand` when `IsSaveOnEnterEnabled` is true. |
| Profile editor | `Escape` | Runs `CancelCommand` when `IsCancelOnEscapeEnabled` is true. |
| Scroll-to-end button | `Tab`, `Enter`, `Space` | Jumps to the latest message. |

The profile editor shortcuts are ignored when the key event is already handled by a child control,
and they honor `CanExecute`. Disable them when a child control needs Enter or Escape:

```xml
<dx:ProfileEditorView IsSaveOnEnterEnabled="False"
                      IsCancelOnEscapeEnabled="False" />
```

## Focus

- The composer shows a focus ring through `MessageInput:focused`.
- Conversation and profile rows show a focus ring only for keyboard focus
  (`:focus-visible`), not after a pointer click.
- The profile editor buttons are normal focusable controls and participate in tab order.
- The scroll-to-end button is a normal button and participates in tab order.

Do not remove focus styles without replacing them with an equally visible state.

## Contrast

The default palette is tuned for readable contrast in both variants. If you provide a custom
palette, check:

- Body text against `DialogixSurfaceBrush` and `DialogixChatBackgroundBrush`.
- Text against `DialogixAccentBrush` and `DialogixPrimaryBrush`.
- Muted status text against its background.
- Focus rings against the surrounding surface.

The palette keys are listed in [Theming](Theming).

## Motion

`ChatView` uses a short smooth scroll when the scroll-to-end button is clicked. Disable it when
motion should be reduced:

```xml
<dx:ChatView SmoothScrolling="False" />
```

## Text and content

- `MessageBubble` uses selectable text, so users can copy message content.
- Author and timestamp are hidden when empty, which keeps the accessible tree clean.
- Set `EmptyContent` text that explains the state, not only "Nothing here".
- Keep profile row labels short; the value is part of the same row.

## Testing checklist

- Tab through the conversation, composer, send button, and profile actions.
- Send with Enter; add a line with Shift+Enter.
- Use the composer with an IME; Enter should not send during composition.
- Open the profile editor and save with Enter, cancel with Escape.
- Check the palette in both light and dark variants.
- Run a screen reader over the conversation and composer; confirm the composer and send button are
  announced.
