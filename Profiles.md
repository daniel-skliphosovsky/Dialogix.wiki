# Profiles

`ProfileView` shows an avatar, a display name, a set of clickable rows, and an edit affordance.
`ProfileEditorView` is the matching editor with host-provided fields and Save/Cancel.

## ProfileView

### Usage

```xml
<dx:ProfileView DisplayName="Guest"
                Avatar="{Binding Avatar}"
                Items="{Binding Rows}"
                SelectedItem="{Binding SelectedRow, Mode=TwoWay}"
                EditCommand="{Binding EditCommand}"
                ItemCommand="{Binding OpenRowCommand}">
    <dx:ProfileView.ItemTemplate>
        <DataTemplate x:DataType="vm:ProfileRow">
            <Grid ColumnDefinitions="*,Auto">
                <TextBlock Text="{Binding Label}" />
                <TextBlock Grid.Column="1" Text="{Binding Value}" Opacity="0.65" />
            </Grid>
        </DataTemplate>
    </dx:ProfileView.ItemTemplate>
</dx:ProfileView>
```

### Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Avatar` | `IImage?` | `null` | Falls back to `PlaceholderIcon`. |
| `PlaceholderIcon` | `object?` | user icon | Shown when there is no avatar. |
| `DisplayName` | `string?` | `null` | Name under the avatar. |
| `Items` | `IEnumerable?` | `null` | Rows under the name. |
| `ItemTemplate` | `IDataTemplate?` | `null` | Row template. |
| `SelectedItem` | `object?` | `null` | Two-way by default. |
| `ItemCommand` | `ICommand?` | `null` | Runs for a row click or Enter/Space on the selected row. |
| `EditCommand` | `ICommand?` | `null` | Runs when the edit button is clicked. |
| `EditIcon` | `object?` | pencil icon | Anything `IconPresenter` accepts. |
| `IsEditVisible` | `bool` | `true` | Shows or hides the edit button. |

### Behavior and keyboard

- `ItemCommand` runs on a left-button click with up to 4 px of movement. Pressing a child button or
  dragging beyond the slop does not run it.
- With the keyboard, focus a row, then press Enter or Space. The item must be selected and the
  command's `CanExecute` must return true.
- `EditCommand` runs from the edit button. Hide it with `IsEditVisible="false"` when the profile is
  read-only.
- Rows use a `ListBox` with scrolling disabled. Keep the list short, or host the profile in a
  scrollable page.
- The edit button has the automation name **Edit profile**; the row list is **Profile details**.

## ProfileEditorView

### Usage

```xml
<dx:ProfileEditorView Title="Edit profile"
                      Avatar="{Binding Avatar}"
                      Fields="{Binding Form}"
                      SaveCommand="{Binding SaveCommand}"
                      CancelCommand="{Binding CancelCommand}"
                      SaveText="Save"
                      CancelText="Cancel">
    <dx:ProfileEditorView.FieldsTemplate>
        <DataTemplate x:DataType="vm:ProfileForm">
            <StackPanel Spacing="10">
                <TextBox Text="{Binding DisplayName}" Watermark="Name" />
                <TextBox Text="{Binding Status}" Watermark="Status" />
            </StackPanel>
        </DataTemplate>
    </dx:ProfileEditorView.FieldsTemplate>
</dx:ProfileEditorView>
```

`Fields` is one content object, not a collection. Use a panel or a view model with a template.

### Properties

| Property | Type | Default | Notes |
| --- | --- | --- | --- |
| `Avatar` | `IImage?` | `null` | Falls back to `PlaceholderIcon`. |
| `PlaceholderIcon` | `object?` | user icon | Shown when there is no avatar. |
| `Title` | `string?` | `"Edit profile"` | Editor heading. |
| `Fields` | `object?` | `null` | Host-provided fields. |
| `FieldsTemplate` | `IDataTemplate?` | `null` | Renders a view model used as `Fields`. |
| `SaveCommand` | `ICommand?` | `null` | Runs from the button or Enter. |
| `CancelCommand` | `ICommand?` | `null` | Runs from the button or Escape. |
| `SaveText` | `string?` | `"Save"` | Save button label. |
| `CancelText` | `string?` | `"Cancel"` | Cancel button label. |
| `IsSaveOnEnterEnabled` | `bool` | `true` | Enter runs Save when enabled. |
| `IsCancelOnEscapeEnabled` | `bool` | `true` | Escape runs Cancel when enabled. |
| `BoxShadow` | `BoxShadows` | theme | Editor shadow. |

### Behavior and keyboard

- Enter runs `SaveCommand`; Escape runs `CancelCommand`. Both honor `CanExecute` and receive `null`
  as the parameter.
- The shortcuts are disabled with `IsSaveOnEnterEnabled="false"` or
  `IsCancelOnEscapeEnabled="false"`.
- The shortcuts do not fire when the event is already handled by a child control.
- Save and Cancel have the automation names **Save profile** and **Cancel editing**.
- The fields area is not scrollable. Host long forms in a `ScrollViewer`.

## Styling

Both controls use the Dialogix palette. `ProfileEditorView` accepts a `BoxShadow`; both expose the
usual background, foreground, border, corner radius, and padding properties.

```xml
<Style Selector="dx|ProfileView /template/ Border#PART_Avatar">
    <Setter Property="CornerRadius" Value="28" />
</Style>
```

`ProfileView` parts: `PART_Avatar`, `PART_Edit`, `PART_Name`, `PART_Items`, `PART_Image`,
`PART_Placeholder`; `PART_Root` is the row root in `DialogixProfileItemTheme`. `ProfileEditorView`
parts: `PART_Root`, `PART_Title`, `PART_Avatar`, `PART_Fields`, `PART_Cancel`, `PART_Save`,
`PART_Image`, `PART_Placeholder`.

## Related

- [Icons](Icons)
- [Theming](Theming)
- [Accessibility](Accessibility)
