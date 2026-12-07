# Theming

Dialogix paints itself from one palette. The palette has a light and a dark variant and does not
depend on the host theme. Override the brushes once, or override them for a single subtree.

## Palette

The defaults live in
[`Themes/Resources/Colors.axaml`](https://github.com/daniel.skliphosovsky/Dialogix/blob/main/src/Dialogix.Avalonia/Themes/Resources/Colors.axaml).

| Key | Light | Dark | Main use |
| --- | --- | --- | --- |
| `DialogixSurfaceBrush` | `#FFFFFFFF` | `#FF2B2B2B` | Bubbles, header island, scroll button, loading pill. |
| `DialogixSurfaceForegroundBrush` | `#FF111111` | `#FFF2F2F2` | Text and icons on surface. |
| `DialogixAccentBrush` | `#FFD6EEFF` | `#FF1F4E6B` | Outgoing bubbles, selected conversation. |
| `DialogixAccentForegroundBrush` | `#FF111111` | `#FFF2F2F2` | Text on accent. |
| `DialogixBorderBrush` | `#FFE2E2E2` | `#FF3D3D3D` | Outlines and dividers. |
| `DialogixChatBackgroundBrush` | `#FFF5F6F8` | `#FF1C1C1C` | Chat, inbox, and messenger background. |
| `DialogixInputBackgroundBrush` | `#FFFFFFFF` | `#FF2A2A2A` | Composer and hovered rows. |
| `DialogixMutedForegroundBrush` | `#FF5F6B7A` | `#FF9CA3AF` | Status text, placeholder text. |
| `DialogixPrimaryBrush` | `#FF4F46E5` | `#FF4F46E5` | Send button, focus ring, progress bar. |
| `DialogixPrimaryHoverBrush` | `#FF5E55ED` | `#FF5E55ED` | Primary hover. |
| `DialogixPrimaryPressedBrush` | `#FF4338CA` | `#FF4338CA` | Primary pressed. |
| `DialogixPrimaryForegroundBrush` | `#FFFFFFFF` | `#FFFFFFFF` | Content on primary. |
| `DialogixDangerBrush` | `#FFDC2626` | `#FFF87171` | Counter error and danger accents. |

## Global override

Provide both variants with `ThemeDictionaries`. `Default` is the light variant; `Dark` is the dark
variant.

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.ThemeDictionaries>
            <ResourceDictionary x:Key="Default">
                <SolidColorBrush x:Key="DialogixPrimaryBrush" Color="#FF2563EB" />
                <SolidColorBrush x:Key="DialogixPrimaryHoverBrush" Color="#FF3B82F6" />
                <SolidColorBrush x:Key="DialogixPrimaryPressedBrush" Color="#FF1D4ED8" />
                <SolidColorBrush x:Key="DialogixPrimaryForegroundBrush" Color="#FFFFFFFF" />
                <SolidColorBrush x:Key="DialogixAccentBrush" Color="#FFDBEAFE" />
                <SolidColorBrush x:Key="DialogixAccentForegroundBrush" Color="#FF0F172A" />
            </ResourceDictionary>

            <ResourceDictionary x:Key="Dark">
                <SolidColorBrush x:Key="DialogixPrimaryBrush" Color="#FF3B82F6" />
                <SolidColorBrush x:Key="DialogixPrimaryHoverBrush" Color="#FF60A5FA" />
                <SolidColorBrush x:Key="DialogixPrimaryPressedBrush" Color="#FF2563EB" />
                <SolidColorBrush x:Key="DialogixPrimaryForegroundBrush" Color="#FF0B1220" />
                <SolidColorBrush x:Key="DialogixAccentBrush" Color="#FF1E3A8A" />
                <SolidColorBrush x:Key="DialogixAccentForegroundBrush" Color="#FFEFF6FF" />
            </ResourceDictionary>
        </ResourceDictionary.ThemeDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

You only need to override the keys you use. Defining both variants keeps light and dark predictable.

## Scoped override

Put the same theme dictionaries in a container's resources. Descendants use the scoped values; the
rest of the app keeps the global palette.

```xml
<Border>
    <Border.Resources>
        <ResourceDictionary>
            <ResourceDictionary.ThemeDictionaries>
                <ResourceDictionary x:Key="Default">
                    <SolidColorBrush x:Key="DialogixPrimaryBrush" Color="#FF0F766E" />
                    <SolidColorBrush x:Key="DialogixPrimaryHoverBrush" Color="#FF0D9488" />
                    <SolidColorBrush x:Key="DialogixPrimaryPressedBrush" Color="#FF115E59" />
                </ResourceDictionary>
                <ResourceDictionary x:Key="Dark">
                    <SolidColorBrush x:Key="DialogixPrimaryBrush" Color="#FF14B8A6" />
                    <SolidColorBrush x:Key="DialogixPrimaryHoverBrush" Color="#FF2DD4BF" />
                    <SolidColorBrush x:Key="DialogixPrimaryPressedBrush" Color="#FF0F766E" />
                </ResourceDictionary>
            </ResourceDictionary.ThemeDictionaries>
        </ResourceDictionary>
    </Border.Resources>

    <dx:MessengerView />
</Border>
```

The demo uses this pattern for its scoped Ocean and Matrix skins. See [Demo](Demo).

## Element properties

Most controls expose the usual style properties. Prefer these for a one-off look; the palette is
better when several controls should stay consistent.

| Controls | Properties |
| --- | --- |
| Dialogix `TemplatedControl`s | `Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `Padding` |
| `ChatHeader`, `MessageBubble`, `ProfileEditorView` | `BoxShadow` |

```xml
<dx:MessageBubble Background="#FFFDE68A"
                  Foreground="#FF111827"
                  CornerRadius="16" />
```

## Pseudo classes

| Selector | When |
| --- | --- |
| `dx\|MessageBubble:outgoing` | The message is outgoing. |
| `dx\|MessageInput:focused` | The composer text box has focus. |
| `dx\|MessageInput:toolong` | The text is longer than `MaxLength`. |
| `ListBoxItem:selected` | A conversation or profile row is selected. |
| `ListBoxItem:focus-visible` | A row has keyboard focus. |
| `Button:pointerover`, `:pressed`, `:disabled` | Standard button states. |

```xml
<Style Selector="dx|MessageBubble:outgoing">
    <Setter Property="CornerRadius" Value="16,16,4,16" />
</Style>
```

## Template parts

Use `/template/` selectors only for structural tweaks. A few useful parts:

```xml
<Style Selector="dx|ChatView /template/ Border#PART_LoadingMore">
    <Setter Property="Background" Value="Transparent" />
    <Setter Property="BorderThickness" Value="0" />
</Style>

<Style Selector="dx|MessageInput /template/ Border#PART_Frame">
    <Setter Property="BoxShadow" Value="0 2 10 0 #18000000" />
</Style>

<Style Selector="dx|ProfileView /template/ Border#PART_Avatar">
    <Setter Property="CornerRadius" Value="28" />
</Style>
```

See [Controls](Controls) for the full template-part list.

## Dialogix text box and scroll viewer

The library ships a palette-aware `TextBox` theme for your own fields and search boxes:

```xml
<TextBox Theme="{StaticResource DialogixTextBoxTheme}"
         Watermark="Search" />
```

`DialogixScrollViewerTheme` is also available if you need the same scrollbar look outside the
built-in controls:

```xml
<ScrollViewer Theme="{StaticResource DialogixScrollViewerTheme}" />
```

These themes read the same `Dialogix*` brushes, so scoped overrides apply to them too.

## Host theme

Dialogix does not replace the host `FluentTheme` or `FluentAvaloniaTheme`. Keep the host theme for
standard controls, and let Dialogix own its palette. Standard host controls will not automatically
look like Dialogix controls; opt in with `DialogixTextBoxTheme` and the palette brushes where it
matters.

## Related

- [Controls](Controls)
- [Icons](Icons)
- [Demo](Demo)
