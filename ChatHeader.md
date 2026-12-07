# ChatHeader

`ChatHeader` is the rounded title bar above a conversation. It holds a title, an optional status,
and two slots: one before the title and one after it.

## Usage

```xml
<dx:ChatHeader Title="Guest"
               Status="Online"
               Margin="12,10,12,0">
    <dx:ChatHeader.LeadingContent>
        <Button Content="Back" />
    </dx:ChatHeader.LeadingContent>

    <dx:ChatHeader.ActionContent>
        <Button Content="…" />
    </dx:ChatHeader.ActionContent>
</dx:ChatHeader>
```

Bind `Title` and `Status` to the selected conversation. `MessengerView` forwards its own `Title`,
`Status`, and header slots; it does not derive them from `SelectedConversation`.

## Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Title` | `string?` | `null` | Main label. |
| `Status` | `string?` | `null` | Secondary label, such as online state. |
| `LeadingContent` | `object?` | `null` | Content before the title. |
| `LeadingContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `LeadingContent`. |
| `ActionContent` | `object?` | `null` | Content after the title. |
| `ActionContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `ActionContent`. |
| `HasContent` | `bool` | `false` | Read-only. True when title, status, or either slot has content. |
| `BoxShadow` | `BoxShadows` | theme | Shadow on the island. |

`Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `CornerRadius`, and `Padding` follow
the palette and the control theme.

## Behavior

- The island stretches with the title, status, and slots.
- Missing or empty labels are hidden.
- `HasContent` is true when any of the four content inputs is set. An empty header is just the
  island.
- The header is designed to sit above `ChatView` and share its horizontal margins.

## Styling

```xml
<Style Selector="dx|ChatHeader /template/ Border#PART_Island">
    <Setter Property="CornerRadius" Value="16" />
</Style>
```

Template parts: `PART_Island`, `PART_Leading`, `PART_Title`, `PART_Status`, `PART_Action`.

For palette overrides see [Theming](Theming).

## Related

- [ChatView](ChatView)
- [MessengerView](MessengerView)
