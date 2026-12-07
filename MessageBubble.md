# MessageBubble

`MessageBubble` is one message: author, text, timestamp, an optional status, and incoming/outgoing
alignment. Its text is selectable.

## Usage

```xml
<dx:MessageBubble Text="The build is green."
                  Author="Guest"
                  Timestamp="12:41"
                  IsOutgoing="False" />

<dx:MessageBubble Text="Nice."
                  Author="You"
                  Timestamp="12:42"
                  IsOutgoing="True"
                  Status="Sent" />
```

In a conversation, render bubbles from your message view models:

```xml
<dx:ChatView Messages="{Binding Messages}">
    <dx:ChatView.MessageTemplate>
        <DataTemplate x:DataType="vm:Message">
            <dx:MessageBubble Text="{Binding Text}"
                              Author="{Binding Author}"
                              Timestamp="{Binding Time}"
                              IsOutgoing="{Binding IsOutgoing}"
                              Status="{Binding Status}" />
        </DataTemplate>
    </dx:ChatView.MessageTemplate>
</dx:ChatView>
```

## Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Text` | `string?` | `null` | Message body. Selectable and wrapped. |
| `Author` | `string?` | `null` | Hidden when null or empty. |
| `Timestamp` | `string?` | `null` | Hidden when null or empty. |
| `IsOutgoing` | `bool` | `false` | Aligns right and switches to the accent palette. |
| `Status` | `object?` | `null` | Optional content next to the timestamp. Hidden when null. |
| `StatusTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `Status`. |
| `MinBubbleWidth` | `double` | `0` | Minimum bubble width. |
| `MaxBubbleWidth` | `double` | `520` | Maximum bubble width. |
| `BoxShadow` | `BoxShadows` | none | Shadow on the bubble. |

`Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `CornerRadius`, and `Padding` follow
the palette and theme. The default padding is `12,8`, corner radius `12`.

## Status

`Status` can be text, a control, or a view model rendered by `StatusTemplate`:

```xml
<dx:MessageBubble Text="See you at 6"
                  IsOutgoing="True"
                  Timestamp="12:42">
    <dx:MessageBubble.Status>
        <TextBlock Text="✓✓" FontSize="11" />
    </dx:MessageBubble.Status>
</dx:MessageBubble>
```

For a view model status:

```xml
<dx:MessageBubble Status="{Binding DeliveryStatus}">
    <dx:MessageBubble.StatusTemplate>
        <DataTemplate x:DataType="vm:DeliveryStatus">
            <TextBlock Text="{Binding Glyph}"
                       ToolTip.Tip="{Binding Description}" />
        </DataTemplate>
    </dx:MessageBubble.StatusTemplate>
</dx:MessageBubble>
```

## Behavior

- Incoming bubbles align left with `DialogixSurfaceBrush`; outgoing bubbles align right with
  `DialogixAccentBrush` and `DialogixAccentForegroundBrush`.
- The author and timestamp rows collapse when their values are null or empty.
- The status presenter collapses when `Status` is null.
- Long text wraps inside `MaxBubbleWidth`. Lower it for narrow panes.
- `MessageBubble` is a `TemplatedControl`; it has no arbitrary content property. Use `Status` for a
  small trailing badge, or put custom content around the bubble.

## Styling

```xml
<Style Selector="dx|MessageBubble">
    <Setter Property="CornerRadius" Value="16" />
</Style>

<Style Selector="dx|MessageBubble:outgoing /template/ Border#PART_Bubble">
    <Setter Property="BoxShadow" Value="0 2 8 0 #22000000" />
</Style>
```

Pseudo class: `:outgoing`. Template parts: `PART_Bubble`, `PART_Author`, `PART_Text`,
`PART_Timestamp`, `PART_Status`.

See [Theming](Theming) for the palette keys.

## Related

- [ChatView](ChatView)
- [MessageInput](MessageInput)
