### Cheat sheet

###### Installation
Install the [NuGet](https://www.nuget.org/packages/WpfLocalization) package for the WPF projects that need to be 
localized. Alternatively, compile the source code and add reference to the WpfLocalization.dll assembly.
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
###### Reference a resource file
```XAML
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager AssemblyName='SomeAssembly', ResourceFile='SomeAssembly.Properties.SomeResources'}" ...>
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager Type={x:Type resnamespace:SomeResources}}" ...>
```