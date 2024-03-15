# WPF.AA.CustomControls.ZoomableListBox

A [ListBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.listbox?view=windowsdesktop-8.0) that has built in zooming capabilities.

![ZoomableListBox](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/080a2413-514c-4db3-8837-317e4fcb8542)

## Properties
- **ZoomFactor** 
    - Gets or sets the zoom factor for the ListBox. Default is 1.0.
- **ZoomMax** 
    - Gets or sets the max zoom factor. Default is 2.0
- **ZoomMin** 
    - Gets or sets the min zoom factor. Default is 0.5.

## Methods
There are no public or protected methods, only private or inherited methods.

## Events
There are no events other than inherited ones.

## Usage
Usage is the exact same as it is for a native WPF [ListBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.listbox?view=windowsdesktop-8.0). You can just specify some zoom values...

```
<cc:ZoomableListBox ZoomFactor="1" ZoomMin="0.5" ZoomMax="4.0">
    ...
</cc:ZoomableListBox>
```