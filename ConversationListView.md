# ConversationListView

`ConversationListView` is the inbox. It renders a virtualized list of conversations, keeps the
selected conversation in sync, restores selection after a move, and shows an empty state.

## Usage

```xml
<dx:ConversationListView Items="{Binding Conversations}"
                         SelectedConversation="{Binding SelectedConversation, Mode=TwoWay}">
    <dx:ConversationListView.ItemTemplate>
        <DataTemplate x:DataType="vm:Conversation">
            <StackPanel Spacing="2">
                <TextBlock Text="{Binding Name}" FontWeight="SemiBold" />
                <TextBlock Text="{Binding LastMessage}" Opacity="0.65" />
            </StackPanel>
        </DataTemplate>
    </dx:ConversationListView.ItemTemplate>
</dx:ConversationListView>
```

The control does not have an item command. Handle selection changes in your view model through
`SelectedConversation`, or bind a separate action outside the list.

## Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Items` | `IEnumerable?` | `null` | Any enumerable. Live updates need `INotifyCollectionChanged`. |
| `ItemTemplate` | `IDataTemplate?` | `null` | Renders data items. Without it, pass controls as items. |
| `SelectedConversation` | `object?` | `null` | Two-way by default. |
| `EmptyContent` | `object?` | `null` | Shown while `Items` is null or empty. |
| `EmptyContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `EmptyContent`. |
| `IsEmpty` | `bool` | `true` | Read-only. Tracks the collection. |

## Behavior

- Rows use a virtualizing stack panel, so long inboxes stay cheap.
- Selection works with the pointer and the keyboard. The selected row uses the accent palette; the
  keyboard focus ring uses the primary palette.
- Reordering with `ObservableCollection.Move` keeps the selected conversation selected. The control
  re-applies the selection after the list has processed the move.
- Replacing `Items` resets `IsEmpty`; a `null` collection is empty.
- The list owns its scrolling. Give it a bounded height.

## Styling

Rows use `ListBoxItem` with a `DialogixConversationItemTheme`. Override the item theme or target the
parts:

```xml
<Style Selector="ListBox.conversationList ListBoxItem:selected /template/ Border#PART_Root">
    <Setter Property="Background" Value="{DynamicResource DialogixPrimaryBrush}" />
</Style>
```

Pseudo classes on rows: `:pointerover`, `:selected`, `:focus-visible`. Template parts:
`PART_Frame`, `PART_Items`, `PART_Empty`.

The list has the automation name **Conversations**.

## Related

- [MessengerView](MessengerView)
- [Theming](Theming)
- [Accessibility](Accessibility)
