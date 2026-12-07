# Getting Started

This page takes you from a new Avalonia app to a working header, conversation, and composer.

## 1. Install

```bash
dotnet add package Dialogix.Avalonia
```

Dialogix targets `net8.0` and `net10.0` and requires Avalonia 12. Use it from a desktop or browser
Avalonia project.

## 2. Include the library styles

Add the Dialogix style dictionary to your application styles. The host theme can be Fluent,
FluentAvalonia, or your own.

```xml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             x:Class="MyApp.App">
    <Application.Styles>
        <FluentTheme />
        <StyleInclude Source="avares://Dialogix.Avalonia/Themes/Generic.axaml" />
    </Application.Styles>
</Application>
```

Without `Generic.axaml` the controls have no templates and render as empty boxes.

## 3. Add the namespace

```xml
xmlns:dx="using:Dialogix.Avalonia.Controls"
```

Use the same prefix in the rest of this wiki.

## 4. Compose a conversation

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:dx="using:Dialogix.Avalonia.Controls"
        x:Class="MyApp.MainWindow"
        Width="720"
        Height="640">

    <Grid RowDefinitions="Auto,*,Auto" Height="520">
        <dx:ChatHeader Grid.Row="0"
                       Title="Guest"
                       Status="Online" />

        <dx:ChatView Grid.Row="1"
                     x:Name="Chat" />

        <dx:MessageInput Grid.Row="2"
                         x:Name="Input"
                         Watermark="Message"
                         MaxLength="500"
                         MaxLines="5" />
    </Grid>
</Window>
```

Give `ChatView` a bounded height: a `*` grid row, a `DockPanel` fill area, or an explicit
`Height`. The control owns its scrolling.

## 5. Wire the messages

`ChatView.Messages` takes any `IEnumerable`. For live updates use a collection that implements
`INotifyCollectionChanged`, such as `ObservableCollection<T>`.

```csharp
using System.Collections.ObjectModel;
using Avalonia.Controls;
using Dialogix.Avalonia.Controls;

namespace MyApp;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        ObservableCollection<MessageBubble> messages = [];

        Chat.Messages = messages;
        Chat.HasMore = true;
        Chat.LoadMoreCommand = new RelayCommand(_ => LoadOlder(messages));

        Input.SendCommand = new RelayCommand(parameter =>
        {
            if (parameter is not string text || string.IsNullOrWhiteSpace(text))
                return;

            messages.Add(new MessageBubble
            {
                Text = text,
                Author = "You",
                IsOutgoing = true
            });

            Chat.ScrollToEnd();
        });
    }

    private static void LoadOlder(ObservableCollection<MessageBubble> messages)
    {
        // Add older messages at index 0. ChatView keeps the scroll anchor.
    }
}
```

`RelayCommand` above stands for any `ICommand` implementation, for example the one from your MVVM
toolkit. Dialogix does not ship a command type.

`SendCommand` receives the trimmed text as its parameter. The composer clears itself and keeps
focus after a successful send. `ChatView.ScrollToEnd()` jumps to the latest message.

## 6. Use view models instead of controls

For a real app, keep your own message model and let `ChatView` build the bubbles:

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

Inserting an older page at index `0` through the load-more flow preserves the scroll position.
New messages scroll to the bottom only when the user is already at the bottom.

## Next steps

- [ChatView](ChatView) for paging, empty states, and scrolling.
- [MessageInput](MessageInput) for send behavior and slots.
- [MessengerView](MessengerView) for a complete inbox and chat layout.
- [Theming](Theming) for palette overrides.
- [Troubleshooting](Troubleshooting) if the controls render unstyled.
