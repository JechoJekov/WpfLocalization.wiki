## Table of contents
[Introduction](#Introduction)  
[Getting started](#GettingStarted)  

<a name="Introduction"/>

## Introduction

This project provides a simple, yet powerful and feature-rich way to localize a WPF application. It is focused on simplicity and easy-of-use and is an alternative to the WPF localization method provided by Microsoft.

It utilizes resource (.resx) files and XAML markup extensions in order to provide an intuitive way to localize text, images and basically any data type in your application that can be represented as a string in a resource file.

It also support localizing individual libraries which makes it easy to localize user and custom controls and then distribute them.

### Requirements

* .NET Framework 4.0 or later 
* Supports XAML Designer in Visual Studio 2013/2015/2017. Should work but not tested with other versions of Visual Studio or Expression Blend.

<a name="GettingStarted"/>

## Getting started

Install the [NuGet](https://www.nuget.org/packages/WpfLocalization) package for the WPF projects that you need to localize. Alternatively, compile the source code and add reference to the WpfLocalization.dll assembly.

## Localization

### Basic

The simplest form of localization is to be automatically update text/images/size/colors/fonts/etc. when the culture changes. To do that simply add text and images to the default resource file created by Visual Studio (go to *Solution Explorer - Project -> Properties -> Resources* or open `Properties/Resources.resx` (C#), `My Project/Resources.resx` (VB.NET)) and then refer to the resource key in XAML. For example:

```XAML
<Window ...>
  ...
  <TextBlock Text="{Loc Text_HelloWorld}"/>
  ...
  <Image Source="{Loc Image_CapitalPhoto}"/>
  ...
  <Image Source="{Loc Icon_NationalFlag}"/>
</Window>
```

In the example above `Text_HelloWorld`, `Image_CapitalPhoto` and `Icon_NationalFlag` are resource names and can be any value permitted by Visual Studio.

The `Loc` extension can be used to localize any dependency or non-dependency property of any dependency object.

### Data types

The `Loc` extension automatically inspects the type of the localized property and converts the resource value if necessary. Text, images, icons, fonts, brushes, numbers, enums, margins, padding, etc. as well as any type there is `TypeConverter` for are supported out of the box. For other, non-standard type you can specify an `IValueConverter` or create and register a `TypeConverter`.

```XAML
<controls:MyControl CustomProperty="{Loc SomeResource, Converter={...}}"/>
```

```C#
TypeDescriptor.AddAttributes(typeof(CustomType), new TypeConverterAttribute(typeof(CustomTypeConverter)));
```

### Setting the current culture

The 'Loc' extension makes use of both the `Thread.CurrentCulture` and the `Thread.CurrentUICulture` properties. As in any .NET application `Thread.CurrentCulture` is used to format dates and numbers while `Thread.CurrentUICulture` specifies the culture of the localized resources (i.e. the current language).

**WpfLocalization** supports two ways of setting the culture:
* Setting the `LocalizationManager.CurrentCulture` and/or `LocalizationManager.CurrentUICulture` properties (in which case all localized properties are updated automatically)
* Setting `Thread.CurrentCulture` and/or `Thread.CurrentUICulture` and then calling the `LocalizationManager.RefreshValues()` method to update the localized values

Unless you have a specific reason for setting `Thread.CurrentCulture` / `Thread.CurrentUICulture` directly it is recommended to use the `LocalizationManager` properties for simplicity.

```C#
LocalizationManager.CurrentUICulture = CultureInfo.GetCulture("en-US");
```

#### Bindings

It is also possible to bind to the `CurrentCulture` and the `CurrentUICulture` properties directly in XAML (e.g. in a `ComboBox`) by using the `LocalizationManager.Cultures` property.

```XAML
<ComboBox ... IsReadOnly="True" DisplayMemberPath="NativeName" SelectedValue="{Binding Path=CurrentCulture, Source={x:Static LocalizationManager.Cultures}}">
  <CultureInfo Name="en-US"/>
  <CultureInfo Name="fr-FR"/>
  <CultureInfo Name="ru-Ru"/>
  <CultureInfo Name="bg-BG"/>
</ComboBox>
```

The `CultureInfo` extension (`CultureInfoExtension` type) can be used in XAML to obtain a reference to a `CultureInfo` instance (`{CultureInfo en-US}` or `<CultureInfo Name="en-US"/>`).


#### Events

The `LocalizationManager.CurrentCultureChanged` and the `LocalizationManager.CurrentUICultureChanged` events can be used in code-behind to get notification when the culture changes. Note that events are raised only when the culture is set by using some of the `LocalizationManager`' properties and not if the culture is set directly on the `Thread`.

```C#
LocalizationManager.CurrentCulture += ...;
```

**CAUTION** `LocalizationManager` keeps strong references to event handlers that subscribe to events. Therefore, if you use the events in a window or control you should unsubscribe when the window is closed / the control is disposed in order to avoid memory leaks.


### Bindings

Localizing a binding is as trivial as specifying the binding in the `Loc.Binding` property:

```C#
<TextBlock Text="{Loc Text_HelloUser, Binding={Binding UserName}}"/>
```

In the example above the extension will use the `Text_HelloUser` resource value to format the binding's value (the same way the `Binding.StringFormat` property works). For example, if `Text_HelloUser="Hello {0}!"` and `UserName="John"` the result will be `"Hello John!"`.

Multi-bindings are supported as well. For example,

```C#
  <TextBlock>
    <TextBlock.Text>
      <Loc Key="Text_HelloPersonalName">
        <Binding Path="FirstName"/>
        <Binding Path="LastName"/>
      </Loc>
    </TextBlock.Text>
  </TextBlock>
```

If `Text_HelloPersonalName="Hello {0} {1}!"`, `FirstName="John"`, `LastName="Smith"` then the result will be `"Hello John Smith!"`.

It is also possible to simply format a date or a number without any localized text. For example,

```C#
<TextBlock Text="{Loc Binding={Binding TimeLastChange}}"/>
```
```C#
<TextBlock Text="{Loc StringFormat='{}{0:d}', Binding={Binding BirthDate}}"/>
```


### Templates

### Styles

### Multiple resource files and assemblies

### Multiple languages

### User controls

### Custom controls

### Code-behind

### Multiple UI threads

### Performance

## Change log

### 1.0.0

A complete redesign and rewrite of the previous extension published on [Code Project](https://www.codeproject.com/Articles/249369/Advanced-WPF-Localization) in 2009. Backward compatible for simple cases. Non-backward compatible for bindings and code-behind usage.
