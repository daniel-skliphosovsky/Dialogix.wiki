# MessengerView

`MessengerView` is the ready-made messenger layout: a conversation list on the left, the active
chat in the middle, and the composer at the bottom. It is a composition of
`ConversationListView`, `ChatHeader`, `ChatView`, and `MessageInput`, so the primitives are still
available when you need a different layout.

## Usage

```xml
<dx:MessengerView Grid.Row="1"
                  Conversations="{Binding Conversations}"
                  SelectedConversation="{Binding SelectedConversation, Mode=TwoWay}"
                  ConversationsEmptyContent="No conversations"
                  Title="{Binding SelectedConversation.Name}"
                  Status="{Binding SelectedConversation.Status}"
                  Messages="{Binding Messages}"
                  MessagesEmptyContent="No messages yet"
                  HasMore="{Binding HasOlderMessages}"
                  IsLoadingMore="{Binding IsLoadingOlder}"
                  LoadMoreCommand="{Binding LoadOlderCommand}"
                  SendCommand="{Binding SendCommand}">
    <dx:MessengerView.ConversationTemplate>
        <DataTemplate x:DataType="vm:Conversation">
            <TextBlock Text="{Binding Name}" />
        </DataTemplate>
    </dx:MessengerView.ConversationTemplate>

    <dx:MessengerView.MessageTemplate>
        <DataTemplate x:DataType="vm:Message">
            <dx:MessageBubble Text="{Binding Text}"
                              Author="{Binding Author}"
                              Timestamp="{Binding Time}"
                              IsOutgoing="{Binding IsOutgoing}" />
        </DataTemplate>
    </dx:MessengerView.MessageTemplate>
</dx:MessengerView>
```

Give the control a bounded height.

## Properties

### Layout and state

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `IsListVisible` | `bool` | `true` | Hides the inbox column when false. |
| `ListWidth` | `double` | `280` | Width of the inbox column. |
| `SelectedConversation` | `object?` | `null` | Two-way by default. |
| `HasConversation` | `bool` | `false` | Read-only. True when a conversation is selected. |
| `PlaceholderText` | `string?` | `"Select a conversation"` | Shown when no conversation is selected. |
| `Title` | `string?` | `null` | Forwarded to the header. |
| `Status` | `string?` | `null` | Forwarded to the header. |

### Conversations

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Conversations` | `IEnumerable?` | `null` | Inbox items. |
| `ConversationTemplate` | `IDataTemplate?` | `null` | Inbox item template. |
| `ConversationsEmptyContent` | `object?` | `null` | Inbox empty state. |
| `ConversationsEmptyContentTemplate` | `IDataTemplate?` | `null` | Renders an inbox empty-state view model. |

### Messages and paging

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Messages` | `IEnumerable?` | `null` | Messages for the selected conversation. |
| `MessageTemplate` | `IDataTemplate?` | `null` | Message template. |
| `MessagesEmptyContent` | `object?` | `null` | Chat empty state. |
| `MessagesEmptyContentTemplate` | `IDataTemplate?` | `null` | Renders a chat empty-state view model. |
| `HasMore` | `bool` | `false` | Forwarded to `ChatView`. |
| `IsLoadingMore` | `bool` | `false` | Forwarded to `ChatView`. |
| `LoadMoreCommand` | `ICommand?` | `null` | Forwarded to `ChatView`. |
| `Watermark` | `string?` | `"Message"` | Forwarded to the composer. |
| `SendCommand` | `ICommand?` | `null` | Forwarded to the composer. |

### Slots

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `HeaderLeadingContent` | `object?` | `null` | Header slot before the title. |
| `HeaderLeadingContentTemplate` | `IDataTemplate?` | `null` | Renders a view model slot. |
| `HeaderActionContent` | `object?` | `null` | Header slot after the title. |
| `HeaderActionContentTemplate` | `IDataTemplate?` | `null` | Renders a view model slot. |
| `ComposerLeadingContent` | `object?` | `null` | Composer slot before the text box. |
| `ComposerLeadingContentTemplate` | `IDataTemplate?` | `null` | Renders a view model slot. |
| `ComposerActionContent` | `object?` | `null` | Composer slot before the send button. |
| `ComposerActionContentTemplate` | `IDataTemplate?` | `null` | Renders a view model slot. |

## Behavior

- `SelectedConversation` flows into the inbox and back out. When it is `null`, the chat area shows
  `PlaceholderText`; when it is set, the header, chat, and composer appear.
- `MessengerView` does not read `SelectedConversation` to produce `Title` or `Status`. Bind those
  explicitly if the header should follow the selection.
- The inbox keeps its own empty state; the chat keeps `MessagesEmptyContent`.
- `HasConversation` is read-only and follows `SelectedConversation`.
- Hiding the inbox with `IsListVisible="false"` leaves the chat and composer intact.
- The control owns its layout but not your data. Message paging and sending are forwarded to the
  child controls.

## Styling

Template parts: `PART_ListHost`, `PART_List`, `PART_Conversation`, `PART_Header`, `PART_Chat`,
`PART_Input`, `PART_Placeholder`.

```xml
<Style Selector="dx|MessengerView /template/ Border#PART_ListHost">
    <Setter Property="Background" Value="{DynamicResource DialogixChatBackgroundBrush}" />
</Style>
```

## Related

- [ConversationListView](ConversationListView)
- [ChatHeader](ChatHeader)
- [ChatView](ChatView)
- [MessageInput](MessageInput)
