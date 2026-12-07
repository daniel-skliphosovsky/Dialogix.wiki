# Icons

`IconPresenter` draws an icon from a `Geometry`, an `IImage`, or a `Control`. Dialogix uses it for
the send arrow, the scroll-to-end button, the profile placeholder, the edit pencil, and the
composer slots.

## Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Source` | `object?` | `null` | A `Geometry`, `IImage`, `Control`, or other object. |
| `Fill` | `IBrush?` | `null` | Geometry fill. |
| `Stroke` | `IBrush?` | `null` | Geometry stroke. |
| `StrokeThickness` | `double` | `0` | Geometry stroke width. |
| `Stretch` | `Stretch` | `Uniform` | Applies to geometry and images. |

`IconPresenter` is a `Decorator`, not a `TemplatedControl`. It does not need the Dialogix styles to
render.

## Sources

| Source | Result |
| --- | --- |
| `Geometry` (`StreamGeometry`, `PathGeometry`, `GeometryGroup`, …) | A `Path` filled/stroked by the presenter. |
| `IImage` (`Bitmap`, `DrawingImage`, …) | An `Image` with `Stretch`. |
| `Control` | The control itself, unchanged. |
| Any other object | A `ContentControl` showing the object. |
| `null` | Nothing. |

`Fill`, `Stroke`, and `StrokeThickness` only affect geometry sources. `Stretch` affects geometry
and image sources, not arbitrary controls.

## Built-in geometries

The library exposes its icon geometries as resources:

| Resource key | Shape | Default use |
| --- | --- | --- |
| `DialogixSendIconGeometry` | Up arrow | `MessageInput.SendIcon` |
| `DialogixScrollDownIconGeometry` | Chevron down | `ChatView.ScrollToEndIcon` |
| `DialogixPaperPlaneIconGeometry` | Paper plane | Available for custom send buttons |
| `DialogixUserIconGeometry` | User silhouette | Profile placeholder |
| `DialogixPencilIconGeometry` | Pencil | `ProfileView.EditIcon` |

## Examples

Use a built-in geometry:

```xml
<dx:IconPresenter Width="18"
                  Height="18"
                  Source="{DynamicResource DialogixPaperPlaneIconGeometry}"
                  Fill="{DynamicResource DialogixPrimaryBrush}" />
```

Draw with a stroke:

```xml
<dx:IconPresenter Width="20"
                  Height="20"
                  Stroke="{DynamicResource DialogixSurfaceForegroundBrush}"
                  StrokeThickness="2">
    <dx:IconPresenter.Source>
        <StreamGeometry>M4 10 L10 4 L16 10</StreamGeometry>
    </dx:IconPresenter.Source>
</dx:IconPresenter>
```

Use an image:

```xml
<dx:IconPresenter Width="20"
                  Height="20"
                  Source="{Binding Avatar}" />
```

Use a control inside `Source`:

```xml
<dx:IconPresenter Width="16" Height="16">
    <dx:IconPresenter.Source>
        <Path Data="M2 4 L14 4 L14 12 L2 12 Z"
              Fill="{DynamicResource DialogixPrimaryBrush}" />
    </dx:IconPresenter.Source>
</dx:IconPresenter>
```

## Replace a control icon

The icon properties accept anything `IconPresenter` accepts:

```xml
<dx:MessageInput>
    <dx:MessageInput.SendIcon>
        <dx:IconPresenter Source="{DynamicResource DialogixPaperPlaneIconGeometry}"
                          Fill="{DynamicResource DialogixPrimaryForegroundBrush}" />
    </dx:MessageInput.SendIcon>
</dx:MessageInput>

<dx:ChatView>
    <dx:ChatView.ScrollToEndIcon>
        <dx:IconPresenter Source="{DynamicResource DialogixPencilIconGeometry}"
                          Stroke="{DynamicResource DialogixSurfaceForegroundBrush}"
                          StrokeThickness="2" />
    </dx:ChatView.ScrollToEndIcon>
</dx:ChatView>
```

The property already wraps its value in an `IconPresenter` in the default template, so a plain
`Geometry` or `IImage` also works:

```xml
<dx:MessageInput SendIcon="{DynamicResource DialogixPaperPlaneIconGeometry}" />
```

`ProfileView.PlaceholderIcon`, `ProfileView.EditIcon`, and `ProfileEditorView.PlaceholderIcon` work
the same way.

## Sizing and color

- Set `Width` and `Height` on the presenter. The chat icons are 18 px; the edit pencil is
  13 px; the editor placeholder is 34 px; the profile placeholder is 42 px.
- Geometry icons use `Fill` or `Stroke`. If both are set, both are applied.
- For theme-aware color, use `{DynamicResource Dialogix...Brush}`.
- The built-in `StrokeThickness` is `0`, so filled geometries look solid; set a thickness for
  outline icons.

## Related

- [Theming](Theming)
- [Profiles](Profiles)
