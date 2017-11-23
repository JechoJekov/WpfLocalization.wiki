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

The `Loc` extension automatically inspects the type of the localized property and converts the resource value if necessary. Text, images, icons, fonts, brushes, numbers, enums, margins, padding, etc. as well as any type there is 'TypeConverter` for are supported out of the box. For other, non-standard type you can specify an `IValueConverter` or create and register a `TypeConverter`.

```XAML
<controls:MyControl CustomProperty="{Loc SomeResource, Converter={...}}"/>
```

```C#
TypeDescriptor.AddAttributes(typeof(CustomType), new TypeConverterAttribute(typeof(CustomTypeConverter)));
```

### Setting the current culture



There are two ways to set the current culture: by using the static properties exposed by the `LocalizationManager` type or by setting `Thread.CurrentThread.CurrentUICulture`

### Bindings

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
