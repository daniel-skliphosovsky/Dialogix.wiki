# ChatView

`ChatView` is the scrolling conversation. It renders messages with an `ItemsRepeater`, keeps the
view pinned to the latest message when appropriate, loads older pages near the top, and shows an
empty state until the first message arrives.

## Minimal usage

```xml
<dx:ChatView x:Name="Chat"
             Messages="{Binding Messages}"
             HasMore="{Binding HasOlderMessages}"
             IsLoadingMore="{Binding IsLoadingOlder}"
             LoadMoreCommand="{Binding LoadOlderCommand}" />
```

Give the control a bounded height. It owns its `ScrollViewer`.

## Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Messages` | `IEnumerable?` | `null` | Any enumerable. Live updates need `INotifyCollectionChanged`. |
| `MessageTemplate` | `IDataTemplate?` | `null` | Renders data items. Without it, pass controls as messages. |
| `EmptyContent` | `object?` | `null` | Shown while `Messages` is null or empty. |
| `EmptyContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `EmptyContent`. |
| `IsEmpty` | `bool` | `true` | Read-only. Tracks the collection. |
| `HasMore` | `bool` | `false` | Set while older messages exist. |
| `IsLoadingMore` | `bool` | `false` | Blocks paging and shows the loading pill. |
| `LoadingContent` | `object?` | `null` | Replaces the default loading bar. |
| `LoadingContentTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `LoadingContent`. |
| `LoadMoreCommand` | `ICommand?` | `null` | Runs when the user reaches the top threshold. |
| `MessageSpacing` | `double` | `8` | Gap between messages, in device-independent pixels. |
| `LoadMoreThreshold` | `double` | `48` | Distance from the top that triggers paging. |
| `ScrollToEndIcon` | `object?` | scroll-down geometry | Anything `IconPresenter` accepts. |
| `SmoothScrolling` | `bool` | `true` | Smooth scroll when the scroll-to-end button is clicked. |

## Messages and templates

You can put controls in `Messages`:

```csharp
ObservableCollection<MessageBubble> messages = [];
Chat.Messages = messages;

messages.Add(new MessageBubble
{
    Text = "Hello",
    Author = "Guest",
    Timestamp = "12:41",
    IsOutgoing = false
});
```

Or keep view models and render them:

```xml
<dx:ChatView Messages="{Binding Messages}">
    <dx:ChatView.MessageTemplate>
        <DataTemplate x:DataType="vm:Message">
            <dx:MessageBubble Text="{Binding Text}"
                              Author="{Binding Author}"
                              Timestamp="{Binding Time}"
                              IsOutgoing="{Binding IsOutgoing}" />
        </DataTemplate>
    </dx:ChatView.MessageTemplate>
</dx:ChatView>
```

`MessageTemplate` can render any control, not only `MessageBubble`.

## Scrolling

- The view opens at the latest message.
- New messages scroll to the bottom only when the user is already at the bottom. If the user is
  reading history, the view leaves the position alone.
- Inserting an older page at index `0` through the `LoadMoreCommand` flow preserves the scroll
  anchor: the view stays on the message the user was reading.
- `ChatView.ScrollToEnd()` jumps to the latest message from code.
- The built-in scroll-to-end button appears when the view is not at the bottom. Clicking it uses a
  short smooth scroll when `SmoothScrolling` is `true`.

## Paging

Set `HasMore` while older messages exist, handle `LoadMoreCommand`, and keep `IsLoadingMore` true
while the page is loading.

```xml
<dx:ChatView HasMore="{Binding HasMore}"
             IsLoadingMore="{Binding IsLoading}"
             LoadMoreCommand="{Binding LoadOlderCommand}" />
```

The command runs when the user gets within `LoadMoreThreshold` of the top. The view also asks for
another page when the loaded content does not fill the viewport, so a short first page does not
leave an empty screen. Apart from that fill-the-viewport case, it does not call the command again
until the user scrolls away or the collection is replaced.

The default loading pill is a flat progress bar. Replace it with your own content:

```xml
<dx:ChatView IsLoadingMore="{Binding IsLoading}">
    <dx:ChatView.LoadingContent>
        <TextBlock Text="Loading older messages…" />
    </dx:ChatView.LoadingContent>
</dx:ChatView>
```

`LoadingContentTemplate` works for a bound view model.

## Empty state

`EmptyContent` fills the view until the first message arrives. `IsEmpty` is read-only and follows
the collection, including a `null` collection.

```xml
<dx:ChatView Messages="{Binding Messages}">
    <dx:ChatView.EmptyContent>
        <StackPanel Spacing="4" HorizontalAlignment="Center">
            <TextBlock Text="No messages yet" FontWeight="SemiBold" />
            <TextBlock Text="Say hello to start." Opacity="0.6" />
        </StackPanel>
    </dx:ChatView.EmptyContent>
</dx:ChatView>
```

## Styling

The loading pill is a normal template part:

```xml
<Style Selector="dx|ChatView /template/ Border#PART_LoadingMore">
    <Setter Property="Background" Value="Transparent" />
    <Setter Property="BorderThickness" Value="0" />
</Style>
```

The scroll-to-end button uses `PART_ScrollToEnd`; the empty presenter uses `PART_Empty`. See
[Theming](Theming) for the palette and template-part guide.

## Related

- [MessageBubble](MessageBubble)
- [MessageInput](MessageInput)
- [ConversationListView](ConversationListView)
- [MessengerView](MessengerView)
