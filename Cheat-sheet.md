###### Installation

Install the [NuGet](https://www.nuget.org/packages/WpfLocalization) package for the WPF projects that need to be 
localized. Alternatively, compile the source code and add reference to the WpfLocalization.dll assembly.

###### Localized resources

Add localized text, images and other resources to `Properties/Resources.resx` (C#) or `My Project/Resources.resx` (VB.NET) (alternatively go to Project -> Properties -> Resources).

Then use resource names with the `Loc` extension: `<SomeElement Property="{Loc [Resource Name]}"/>` (see below).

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

###### Set the culture for design-time preview

```XAML
<Window ... LocalizationScope.UICulture="{CultureInfo en-US}" LocalizationScope.Culture="{CultureInfo en-US}">
```

###### Reference a resource file

```XAML
<Window ... LocalizationScope.ResourceManager="{ResourceManager AssemblyName='SomeAssembly', ResourceFile='SomeAssembly.Properties.SomeResources'}">
```
```XAML
<Window ... xmlns:properties="clr-namespace:SomeAssembly.Properties" LocalizationScope.ResourceManager="{ResourceManager Type={x:Type properties:SomeResources}}">
```
```XAML
<Window ... LocalizationScope.ResourceManager="{LocalResourceManager SomeResources}">
```