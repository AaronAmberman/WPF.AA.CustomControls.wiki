# WPF.AA.CustomControls.GridSplitterPopupExpander

Behaves like the AvalonDock side auto popup window, except that it cannot be ripped out or pinned.

![image](https://user-images.githubusercontent.com/23512394/224828476-8134783a-138d-4081-b0fe-84d67f8db06b.png)

## Properties
- **CornerRadius** 
    - Gets or sets the corner radius for the expander. (rounded corners)
- **ExpandDirection** 
    - Gets or sets the expand direction for the popup.
- **GridSplitterBackground** 
    - Gets or sets the background for the GridSplitter.
- **GridSplitterShowsPreview** 
    - Gets or sets whether or not the GridSplitter updates the column or row size as the user drags the control. Default is false. See [GridSplitter.ShowsPreview](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.gridsplitter.showspreview?view=windowsdesktop-8.0#system-windows-controls-gridsplitter-showspreview).
- **GridSplitterPreviewStyle** 
    - Gets or sets the style to use when showing the preview for the GridSplitter.
- **IsExpanded** 
    - Gets or sets whether or not the expander is open (true) or closed (false).
- **PopupBoundsElement** 
    - Gets or sets the element used to calculate the size and position of the popup.
- **PopupContentMaximumHeight** 
    - Gets or sets the maximum height for the popup's content. Default is double.PositiveInfinity.
- **PopupContentMaximumWidth** 
    - Gets or sets the maximum width for the popup. Default is double.PositiveInfinity.
- **PopupContentMinimumHeight** 
    - Gets or sets the minimum height for the popup's content. Default is 0.0.
- **PopupContentMinimumWidth** 
    - Gets or sets the minimum width for the popup. Default is 0.0.
- **PopupContentPadding** 
    - Gets or sets the padding for the content in the popup.
- **PopupContentPreferredHeight** 
    - Gets or sets the preferred height when rendering the popup content.
- **PopupContentPreferredWidth** 
    - Gets or sets the preferred width when rendering the popup content.
- **PopupStaysOpen** 
    - Gets or sets whether or not the popup stays open or not. Default is false.

## Methods
There is one protected virtual method called *BuildAndShowPopupWindow*. This is what constructs the popup window and shows it.

## Events
- **PopupClosed** 
    - Occurs when the popup is closed.
- **PopupOpened** 
    - Occurs when the popup is opened.

## Usage
```
<GridSplitterPopupExpander ExpandDirection="Up" PopupContentMinimumHeight="100"
                           PopupBoundsElement="{Binding ElementName=innerMainGrid}"
                           Background="#FF2F2F2F" Foreground="#FFFFFFFF" 
                           GridSplitterBackground="#FF007BFF"
                           Header="{Binding Translations.Warnings, FallbackValue=Warnings}">
```

Fairly simple to implement. ***PopupBoundsElement*** should be some kind of root Grid or Border. This is used for positioning and sizing data. This property is required!

### Translation Curiosity
Curious about what I am doing for translations and how I can bind to translated strings? Check out my WPF transations API, [WPF.Translations](https://github.com/AaronAmberman/WPF.Translations).

### Example
Check out my [MainWindow](https://github.com/AaronAmberman/VTOLVR-MissionAssistant/blob/main/VTOLVR-MissionAssistant/VTOLVR-MissionAssistant/MainWindow.xaml) in my [VTOL VR Mission Assitant](https://github.com/AaronAmberman/VTOLVR-MissionAssistant) for an example.