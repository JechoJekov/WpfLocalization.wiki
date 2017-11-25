* [Getting started](#GettingStarted)  
* [Text & images](#Text)
* [Data types](#DataTypes)
* [Bindings](#Bindings)
* [Setting the current culture](#ChangeCulture)
  * [Bindings](#ChangeCulture_Bindings)
  * [Events](#ChangeCulture_Events)

<a name="GettingStarted"/>

### Getting started

Install the [NuGet](https://www.nuget.org/packages/WpfLocalization) package for the WPF projects that need to be 
localized. Alternatively, compile the source code and add reference to the WpfLocalization.dll assembly.

<a name="Text"/>

### Text & images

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

<a name="DataTypes"/>

### Data types

The `Loc` extension automatically inspects the type of the localized property and converts the resource value if necessary. Text, images, icons, fonts, brushes, numbers, enums, margins, padding, etc. as well as any type there is `TypeConverter` for are supported out of the box. For other, non-standard type you can specify an `IValueConverter` or create and register a `TypeConverter`.

```XAML
<controls:MyControl CustomProperty="{Loc SomeResource, Converter={...}}"/>
```

```C#
TypeDescriptor.AddAttributes(typeof(CustomType), new TypeConverterAttribute(typeof(CustomTypeConverter)));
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

<a name="Bindings"/>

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

**CAUTION** Bindings are supported on dependency properties only - same as in WPF.

<a name="ChangeCulture"/>

### Setting the current culture

The 'Loc' extension makes use of both the `Thread.CurrentCulture` and the `Thread.CurrentUICulture` properties. As in any .NET application `Thread.CurrentCulture` is used to format dates and numbers while `Thread.CurrentUICulture` specifies the culture of the localized resources (i.e. the current language).

**WpfLocalization** supports two ways of setting the culture:
* Setting the `LocalizationManager.CurrentCulture` and/or `LocalizationManager.CurrentUICulture` properties (in which case all localized properties are updated automatically)
* Setting `Thread.CurrentCulture` and/or `Thread.CurrentUICulture` and then calling the `LocalizationManager.RefreshValues()` method to update the localized values

Unless there is a specific reason for setting `Thread.CurrentCulture` / `Thread.CurrentUICulture` directly it is recommended to use the `LocalizationManager` properties for simplicity.

```C#
LocalizationManager.CurrentUICulture = CultureInfo.GetCulture("en-US");
```

<a name="ChangeCulture_Bindings"/>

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

<a name="ChangeCulture_Events"/>

#### Events

The `LocalizationManager.CurrentCultureChanged` and the `LocalizationManager.CurrentUICultureChanged` events can be used in code-behind to get notification when the culture changes. Note that events are raised only when the culture is set by using some of the `LocalizationManager`' properties and not if the culture is set directly on the `Thread`.

```C#
LocalizationManager.CurrentCulture += ...;
```

**CAUTION** `LocalizationManager` keeps strong references to event handlers that subscribe to events. 
Therefore, if the events are used in a window or a control the window or control should unsubscribe from the event before it is closed / disposed in order to avoid memory leaks.

**Next:** [Advanced localization](../Advanced-Localization)