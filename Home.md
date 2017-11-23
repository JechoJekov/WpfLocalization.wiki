## Table of contents
[Introduction](#Introduction)  
[Getting started](#GettingStarted) 
[Localization](#Localization)  
* [Cheat sheet](#Localization_CheatSheet)
* [Basic](#Localization_Basic)
* [Data types](#Localization_DataTypes)
* [Setting the current culture](#Localization_ChangeCulture)
  * [Bindings](#Localization_ChangeCulture_Bindings)
  * [Events](#Localization_ChangeCulture_Events)
* [Bindings](#Localization_Bindings)
* [Templates](#Localization_Templates)
* [Styles](#Localization_Styles)
* [Multiple resource files and assemblies](#Localization_LocalizationScope_ResourceManager)
* [User controls](#Localization_UserControls)
* [Custom controls](#Localization_CustomControls)
* [Code-behind](#Localization_CodeBehind)
* [Mix multiple languages](#Localization_LocalizationScope_Culture)
* [Multiple UI threads](#Localization_MultipleUIThreads)
* [Performance](#Localization_Performance)
* [Change log](#Localization_ChangeLog)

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

Install the [NuGet](https://www.nuget.org/packages/WpfLocalization) package for the WPF projects that need to be localized. Alternatively, compile the source code and add reference to the WpfLocalization.dll assembly.

<a name="Localization"/>

## Localization

<a name="Localization_CheatSheet"/>

### Cheat sheet

###### Localize text
```XAML
<TextBlock Text="{Loc Text_HelloWorld}"/>
```
###### Localize an image
```XAML
<Image Source="{Loc Image_CapitalPhoto}"/>
```
###### Localize a binding
```XAML
<TextBlock Text="{Loc Text_HelloUser, Binding={Binding UserName}}"/>
<TextBlock Text="{Loc StringFormat='{}{0:d}', Binding={Binding BirthDate}}"/>
```
###### Set the culture
```C#
LocalizationManager.CurrentCulture = CultureInfo.GetCulture("en-US");
LocalizationManager.CurrentUICulture = CultureInfo.GetCulture("en-US");
```
###### Reference a resource file in the same assembly
```XAML
<!-- If located in Properties / My Project -->
<SomeElement ... LocalizationScope.ResourceManager="{LocalResourceManager OtherResources}" ...>
<!-- If located elsewhere -->
<SomeElement ... LocalizationScope.ResourceManager="{LocalResourceManager <Namespace>.OtherResources}" ...>
```
###### Reference a resource file in another assembly
```XAML
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager AssemblyName='SomeAssembly', ResourceFile='SomeAssembly.Properties.SomeResources'}" ...>
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager Type={x:Type resnamespace:SomeResources}}" ...>
```

<a name="Localization_Basic"/>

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

<a name="Localization_DataTypes"/>

### Data types

The `Loc` extension automatically inspects the type of the localized property and converts the resource value if necessary. Text, images, icons, fonts, brushes, numbers, enums, margins, padding, etc. as well as any type there is `TypeConverter` for are supported out of the box. For other, non-standard type you can specify an `IValueConverter` or create and register a `TypeConverter`.

```XAML
<controls:MyControl CustomProperty="{Loc SomeResource, Converter={...}}"/>
```

```C#
TypeDescriptor.AddAttributes(typeof(CustomType), new TypeConverterAttribute(typeof(CustomTypeConverter)));
```

<a name="Localization_ChangeCulture"/>

### Setting the current culture

The 'Loc' extension makes use of both the `Thread.CurrentCulture` and the `Thread.CurrentUICulture` properties. As in any .NET application `Thread.CurrentCulture` is used to format dates and numbers while `Thread.CurrentUICulture` specifies the culture of the localized resources (i.e. the current language).

**WpfLocalization** supports two ways of setting the culture:
* Setting the `LocalizationManager.CurrentCulture` and/or `LocalizationManager.CurrentUICulture` properties (in which case all localized properties are updated automatically)
* Setting `Thread.CurrentCulture` and/or `Thread.CurrentUICulture` and then calling the `LocalizationManager.RefreshValues()` method to update the localized values

Unless there is a specific reason for setting `Thread.CurrentCulture` / `Thread.CurrentUICulture` directly it is recommended to use the `LocalizationManager` properties for simplicity.

```C#
LocalizationManager.CurrentUICulture = CultureInfo.GetCulture("en-US");
```

<a name="Localization_ChangeCulture_Bindings"/>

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

<a name="Localization_ChangeCulture_Events"/>

#### Events

The `LocalizationManager.CurrentCultureChanged` and the `LocalizationManager.CurrentUICultureChanged` events can be used in code-behind to get notification when the culture changes. Note that events are raised only when the culture is set by using some of the `LocalizationManager`' properties and not if the culture is set directly on the `Thread`.

```C#
LocalizationManager.CurrentCulture += ...;
```

**CAUTION** `LocalizationManager` keeps strong references to event handlers that subscribe to events. 
Therefore, if the events are used in a window or a control the window or control should unsubscribe from the event before it is closed / disposed in order to avoid memory leaks.

<a name="Localization_Bindings"/>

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

<a name="Localization_Templates"/>

### Templates

// TODO

<a name="Localization_Styles"/>

### Styles

// TODO

<a name="Localization_LocalizationScope_ResourceManager"/>

### Multiple resource files and assemblies

By default the `Loc` extension uses the default resource file (`Properties/Resources.resx` in C# and `My Project/Resources.resx` in VB.NET) to access resources. The `LocalizationScope.LocalizationManager` attached property 
can be used to specify a different resource file located in the same or a different assembly.

The `LocalizationScope` type can be used anywhere in XAML to specify a different resource file to be used for resources.

```XAML
<SomeElement ... LocalizationScope.ResourceManager="{LocalResourceManager OtherResources}" ...>
...
</SomeElement>
```

The `LocalResourceManager` extension can be used to reference a resource file located in the same assembly. The `ResourceManager` 
extension can be used to reference a resource file located in another assembly.

```XAML
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager AssemblyName='SomeAssembly', ResourceFile='SomeAssembly.Properties.SomeResources'}" ...>
...
</SomeElement>
```

`LocalizationScope` is especially useful when localizing user controls in a library. Please refer to the [Libraries](#Libraries) section for more information.

<a name="Localization_Libraries"/>

### Libraries

Localizing windows and user controls in a library it is convenient to store the resources in the same library. Therefore, by default
the `Loc` extension uses the default resource file inside the library.

#### Windows

Assuming that the default resource file is used no extra steps are required to localize a `Window` in a library.

#### User controls

For performance reasons localizing a user controls requires setting the `LocalizationScope.ResourceManager` property on the `UserControl` tag.
To reference the default resource file simply use the `LocalResourceManager` extension without a parameter as in the example below:

```XAML
<UserControl ... LocalizationScope.ResourceManager="{LocalResourceManager}" ...>
...
</UserControl>
```

<a name="Localization_CustomControls"/>

### Custom controls

The `Loc` extension can be used in control templates in themes.

```XAML
<Style TargetType="{x:Type local:SampleCustomControl}">
  <Setter Property="Template">
    <Setter.Value>
      <ControlTemplate TargetType="{x:Type local:SampleCustomControl}">
        <Border Background="{TemplateBinding Background}"
            BorderBrush="{TemplateBinding BorderBrush}"
            BorderThickness="{TemplateBinding BorderThickness}"
            Padding="{TemplateBinding Padding}">
          <StackPanel Orientation="Horizontal">
            <TextBlock Text="{Loc Text_Header}"/>
            <TextBlock x:Name="labelWelcomeMessage" Margin="5,0,0,0"/>
            <TextBlock x:Name="labelFooter" Margin="5,0,0,0"/>
          </StackPanel>
        </Border>
      </ControlTemplate>
    </Setter.Value>
  </Setter>
</Style>
```

Use the `LocalizationScope` type in the control's constructor to specify the resource manager in code-behind.

```C#
LocalizationScope.SetResourceManager(this, Properties.Resources.ResourceManager);
```

See the [Code-behind](#Localization_CodeBehind) section for information on how to localize properties in code-behind.

<a name="Localization_CodeBehind"/>

### Code-behind

Properties can be localized in code-behind by using extension methods exposed by the `LocalizationExtensions` type.

```C#
var userInfo = new UserInfo(){ ... };
textTitle.Property(TextBlock.TextProperty).Resource("Text_Title");
textUserName.Property(TextBlock.TextProperty).ResourceFormat("Text_UserName", new Binding(nameof(userInfo.UserName)){ Source = userInfo });
textUserBirthDate.Property("Text").Format("{0:d}", new Binding(nameof(userInfo.BirthDate)){ Source = userInfo });
```

The value passed to the `Property` info can be `DependencyProperty`, `PropertyInfo` or a string (property name).

It is also possible to remove the localization from a property by using the `Remove` method:

```C#
textUserName.Property(TextBlock.TextProperty).Remove();
```

<a name="Localization_LocalizationScope_Culture"/>

### Mix multiple languages

In addition to specifying a resource file the `LocalizationScope` type can be used to set the culture of an element
and its children.

```XAML
<Grid x:Name="panelInfo" ... LocalizationScope.UICulture="{CultureInfo fr}" ...>
...
</Grid>
```
```C#
LocalizationScope.SetUICulture(panelInfo, CultureInfo.GetCulture("fr"));
```

This can be used to mix multiple languages in the same application, window, user control, etc.

<a name="Localization_MultipleUIThreads"/>

### Multiple UI threads

// TODO

<a name="Localization_Performance"/>

### Performance

// TODO

<a name="Localization_ChangeLog"/>

## Change log

### 1.0.0

A complete redesign and rewrite of the previous extension published on [Code Project](https://www.codeproject.com/Articles/249369/Advanced-WPF-Localization) in 2009. Backward compatible for simple cases. Non-backward compatible for bindings and code-behind usage.
