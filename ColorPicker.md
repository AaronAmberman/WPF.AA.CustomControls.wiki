## WPF.AA.CustomControls.ColorPicker

![ColorPickerLayout](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/537ecb60-998c-4c48-983c-cf55c3a92e9c)

A ColorPicker control that can be used to allow users to pick colors.

This ColorPicker uses the HSV color space to calculate values. There are lots of online examples of people drawing gradient images and using the technique to turn that into a [RenderTargetBitmap](https://learn.microsoft.com/en-us/dotnet/api/system.windows.media.imaging.rendertargetbitmap?view=windowsdesktop-8.0) and then use a technique to get 1 pixel at the click location via a [CroppedBitmap](https://learn.microsoft.com/en-us/dotnet/api/system.windows.media.imaging.croppedbitmap?view=windowsdesktop-8.0). This is not a very good design practice. Instead this ColorPicker uses math in the HSV color space and converts between RGB and HSV mathematically. We want to be able to set the color as well and the aforementioned technique does not allow for setting the color.

## Properties
- **ColorPickerCursor** 
    - Gets or sets the cursor to show when the user mouses over the square color picker portion of the control.
- **CornerRadius** 
    - Gets or sets the corner radius for the ColorPicker. (rounded corners)
- **HexStringCode** 
    - Gets or sets the color hex code.
- **HueColor** 
    - Gets or sets the hue color (the color for the vertical color slider). Suggested to use SelectedColor.
- **PreviousColor** 
    - Gets or sets the previous color. Suggested to use SelectedColor.
- **SelectedColor** 
    - Gets or sets the selected color.
- **SliderRValue** 
    - Gets or sets the R slider value.
- **SliderGValue** 
    - Gets or sets the G slider value.
- **SliderBValue** 
    - Gets or sets the B slider value.
- **SliderAValue** 
    - Gets or sets the A slider value.

## Methods
There are no public or protected methods, only private or inherited methods.

## Events
- **SelectedColorChanged**
    - Occurs when the selected color changes.

## Usage
![image](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/1605b5e2-c25d-4a3f-a4c2-de8a6f5f4534)

Why do the HueColor and PreviousColor properties suggest use of the SelectedColor property?

As you can see from the picture above, HueColor and PreviousColor really only have an internal use not an external one. They are dependency properties so they can be bound to but it is strongly suggested to not bind to them. Instead bind your color to the SelectedColor property and when the overridden *OnApplyTemplate* method is called the HueColor and PreviousColor will get set as appropriate. 

There is also another reason to not use the HueColor property, we want this color to be set to perfect hue match to the colors available in the vertical ColorSlider. So when the developer sets the SelectedColor property we strip the hue value out of it from the HSV space and that way we can set the appropriate value on the vertical ColorSlider. The vertical ColorSlider looks like this...

![image](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/e65316df-e99d-48ff-b96e-921a7d74eaf6)

So the range colors is limited on the slider but we want to do our best to match them if we can. You don't want to have to manually do this so let the ColorPicker. Just use the SelectedColor property as suggested and ignore HueColor and PreviousColor.

### No Buttons?
Yes there are no button at the bottom of this ColorPicker because it is just a control. If you want it in a dialog then you are going to have to put it in a dialog. It was designed this way so that it could also be included on a main page or something where you would not need a Save/Cancel button. So it is up to you on how you want to use it. Keep that in mind.

### Current State (3/15/2024)
This control is in an alpha development state but is very functional. There are a few areas on the picker portion where the HSV math causes small jumps rather than fluid value transition. Here are the problematic areas visually (more towards white and black)...

![image](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/7d0bcd9b-d982-43ef-95fb-c1d7b0fc9539)

#### Design Note
This UI of this control is subject to change in the future. I am not 100% sure I want to keep the sliders or make more compact like Photoshop's color picker control.

## Known Issues
1. There is a size change issue where the selected color circle doesn't properly calculate is position when the control's size changes. (In fact, this isn't even coded yet but it will be added shortly.)
2. As aforementioned some of the HSV math around the white and black colors cause small value jumps rather than fluid value transition.
3. The RGB sliders and the HEX box are not 100% functional yet in terms of making the appropriate changes to the control visually.