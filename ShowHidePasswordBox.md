# WPF.AA.CustomControls.ShowHidePasswordBox

A custom PasswordBox control that can show and hide the plain text entered by the user.

![image](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/a240f818-6f8e-458a-8a4f-817db5f9b26a)

![image](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/c73f2b79-1a07-4cc8-b18a-7a729658ac6b)

![image](https://github.com/AaronAmberman/WPF.AA.CustomControls/assets/23512394/3f1945f2-fc58-4864-9276-fd5ceca8b8a1)

There is no type of special security on the backend of the control to secure the sensitive data. That is up to you to implement yourself for whatever that means for your application. Our advice is to just make the string you are using with this control have a short life span. Do not keep it in memory unless you are using the value, otherwise clear it from variables. There is also no special work to try to remove it from the .NET runtime. See [SecureString](https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-security-securestring) class to read more about what .NET does with strings under the hood. A small blurb from the page...

"...Consequently, if a [String](https://learn.microsoft.com/en-us/dotnet/api/system.string) object contains sensitive information such as a password, credit card number, or personal data, there is a risk the information could be revealed after it is used because your application cannot delete the data from computer memory."

***If you have a strong concern about sensitive data staying in memory then please google it more and read up on it more!*** From the same page, at the bottom...

"Overall, [SecureString](https://learn.microsoft.com/en-us/dotnet/api/system.security.securestring) is more secure than [String](https://learn.microsoft.com/en-us/dotnet/api/system.string) because it limits the exposure of sensitive string data. However, those strings may still be exposed to any process or operation that has access to raw memory, such as a malicious process running on the host computer, a process dump, or a user-viewable swap file. Instead of using [SecureString](https://learn.microsoft.com/en-us/dotnet/api/system.security.securestring) to protect passwords, the recommended alternative is to use an opaque handle to credentials that are stored outside of the process."

As noted on the page, it is suggested to not use SecureString, do so at your own burden and risk.

## Properties
- **ShowPassword** 
    - Gets or set whether or not to show the password in plain text. Default is false.
- **Watermark** 
    - Gets or sets the watermark.
- **WatermarkTemplate** 
    - Gets or sets the watermark template. (DataTemplate)

## Methods
There are no public or protected methods, only private or inherited methods.

## Events
There are no events other than inherited ones.

## Usage
```
<namespace:ShowHidePasswordBox Watermark="testing" Text="..." />
```

This type extends [TextBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.textbox?view=windowsdesktop-8.0) and behaves similar to a normal TextBox. There are just 2 controls that manage the text, an internal TextBox and a [PasswordBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.passwordbox?view=windowsdesktop-8.0).

*Text* comes from the TextBox class so it can be assigned or bound to.