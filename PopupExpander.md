# WPF.AA.CustomControls.PopupExpander

![PopupExpander](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/45806609-add8-4966-873b-c42e532b886e)

An [Expander](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.expander?view=windowsdesktop-8.0) that shows its content in a [Popup](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.primitives.popup?view=windowsdesktop-8.0).

## Properties
- **CornerRadius** 
    - Gets or sets the corner radius for the expander.
- **PopupHorizontalOffset** 
    - Gets or sets the horizontal offset for the popup.
- **PopupPlacementRectangle** 
    - Gets or sets the placement rectangle for the popup portion of the control.
- **PopupStaysOpen** 
    - Gets or sets whether or not the popup stays open or not. Default is false.
- **PopupVerticalOffset** 
    - Gets or sets the vertical offset for the popup.

## Methods
There are no public or protected methods, only private or inherited methods.

## Events
There are no events other than inherited ones.

## Usage
```
<namespace:PopupExpander ExpandDirection="Right">
    <namespace:PopupExpander.Header>
        <TextBlock Text="Expander w/ Popup">
            <TextBlock.LayoutTransform>
                <RotateTransform Angle="90" />
            </TextBlock.LayoutTransform>
        </TextBlock>
    </namespace:PopupExpander.Header>
    <Border Background="#FFDDDDDD" BorderBrush="#FF707070" BorderThickness="1">
        <Grid Margin="5">
            <TextBlock Text="Some simple content" />
        </Grid>
    </Border>
</namespace:PopupExpander>
```

Fairly easy to implement and can hold any kind of content. This type extends [Expander](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.expander?view=windowsdesktop-8.0) so be sure to check it out for what properties, methods and events are available on the type.