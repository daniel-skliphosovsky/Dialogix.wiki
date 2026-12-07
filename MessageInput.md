# MessageInput

`MessageInput` is the composer. It grows as the user types, caps its height at `MaxLines`, sends
on Enter, inserts a newline on Shift+Enter, and gives you slots before and after the text box.

## Usage

```xml
<dx:MessageInput x:Name="Input"
                 Watermark="Message"
                 MaxLength="500"
                 MaxLines="5"
                 SendCommand="{Binding SendCommand}" />
```

`SendCommand` is required for sending. Enter only sends when the command is set and
`CanExecute` returns `true`.

## Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Text` | `string?` | `null` | Two-way by default. |
| `Watermark` | `string?` | `"Message"` | Placeholder shown while the composer is empty. |
| `MaxLength` | `int` | `0` | `0` means no limit. A positive value shows the counter and disables sending when exceeded. |
| `MaxLines` | `int` | `5` | The text box stops growing after this many lines. `0` or less means unlimited. |
| `CharacterCount` | `int` | `0` | Read-only. Current length. |
| `IsTextTooLong` | `bool` | `false` | Read-only. True when `MaxLength > 0` and the text is longer. |
| `CanSend` | `bool` | `false` | Read-only. True when the trimmed text is non-empty and not too long. |
| `SendCommand` | `ICommand?` | `null` | Executes with the trimmed text. |
| `SendIcon` | `object?` | send arrow | Anything `IconPresenter` accepts. |
| `LeadingContent` | `object?` | `null` | Shown before the text box, such as an attach button. |
| `LeadingContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `LeadingContent`. |
| `ActionContent` | `object?` | `null` | Shown between the counter and the send button. |
| `ActionContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `ActionContent`. |
| `Sent` | `event EventHandler` | — | Raised after a successful send. |

`Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `CornerRadius`, and `Padding` are
available on the control and follow the palette.

## Send behavior

- Enter sends only when the key comes from the text box and the text is not whitespace.
- Shift+Enter inserts a newline.
- Escape clears keyboard focus.
- Enter is ignored while an IME composition is active.
- On a successful send, the command receives the trimmed text, the composer clears, focus stays in
  the text box, and `Sent` is raised.
- The send button is enabled by `CanSend`; an actual send also requires
  `SendCommand.CanExecute`.

```csharp
Input.SendCommand = new RelayCommand(parameter =>
{
    if (parameter is not string text)
        return;

    Messages.Add(new MessageBubble { Text = text, IsOutgoing = true });
});
```

Prefer binding `Text` and `SendCommand` from your view model. The control does not own the message
list.

## Slots

```xml
<dx:MessageInput>
    <dx:MessageInput.LeadingContent>
        <Button Content="Attach" />
    </dx:MessageInput.LeadingContent>

    <dx:MessageInput.ActionContent>
        <Button Content="Emoji" />
    </dx:MessageInput.ActionContent>
</dx:MessageInput>
```

`LeadingContentTemplate` and `ActionContentTemplate` work for bound view models, not only controls.

## Limits and height

`MaxLength` is enforced at send time; it does not truncate typing. The counter shows
`CharacterCount/MaxLength` and turns into the danger color when the text is longer. The send button
disables and Enter does nothing until the text is short enough. `CharacterCount` and
`IsTextTooLong` are exposed for bindings.

An empty composer is one line. It grows with the text up to `MaxLines`, then scrolls inside the
text box. Set `MaxLines="0"` for unlimited growth.

## Styling

```xml
<Style Selector="dx|MessageInput /template/ Border#PART_Frame">
    <Setter Property="BoxShadow" Value="0 2 10 0 #18000000" />
</Style>

<Style Selector="dx|MessageInput:toolong /template/ TextBlock#PART_Counter">
    <Setter Property="Foreground" Value="{DynamicResource DialogixDangerBrush}" />
</Style>
```

Pseudo classes: `:focused` while the text box has focus, `:toolong` when `IsTextTooLong` is true.
Template parts: `PART_Frame`, `PART_TextBox`, `PART_Counter`, `PART_SendButton`, `PART_Leading`,
`PART_Action`.

The send button has the automation name **Send message**. See [Accessibility](Accessibility).

## Related

- [ChatView](ChatView)
- [MessageBubble](MessageBubble)
- [Theming](Theming)
