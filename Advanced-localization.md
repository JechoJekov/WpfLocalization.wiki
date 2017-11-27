* [[Callbacks|Advanced-Localization#Callbacks]]
* [[Templates|Advanced-Localization#Templates]]
* [[Style setters|Advanced-Localization#Styles]]
* [[Multiple resource files and assemblies|Advanced-Localization#LocalizationScope_ResourceManager]]
* [[User controls|Advanced-Localization#UserControls]]
* [[Custom controls|Advanced-Localization#CustomControls]]
* [[Libraries|Advanced-Localization#Libraries]]
  * [[User controls|Advanced-Localization#Libraries_UserControls]]
  * [[Custom controls|Advanced-Localization#Libraries_CustomControls]]
* [[Code-behind|Advanced-Localization#CodeBehind]]
  * [[Accessing localized resources directly|Advanced-Localization#GetResource]]
* [[Mix multiple languages|Advanced-Localization#LocalizationScope_Culture]]
* [[Multiple UI threads|Advanced-Localization#MultipleUIThreads]]

<a name="Callbacks"/>

### Callbacks

The `Loc` extension supports advanced scenarios, for example, when a localized value is calculated. For example,

```XAML
<TextBlock Text="{Loc Text_Age, Binding={Binding Path=BirthDate}, Callback=CalculateAge}"/>
```

```C#
object CalculateAge(CultureInfo culture, CultureInfo uiCulture, object parameter, object dataBindingValue)
{
    var birthDate = (DateTime)dataBindingValue;
    return (int)(DateTime.Now - birthDate).TotalDays;
}
```

If `Text_Age="You are {0} years old."` and the user is 24 years old then the result will be:
`"You are 24 years old."`

This works when there is no localized resource as well:

```XAML
<TextBlock Text="{Loc StringFormat='{}{0:C}', Callback=GetAccountBalance}"/>
```

```C#
object GetAccountBalance(CultureInfo culture, CultureInfo uiCulture, object parameter, object dataBindingValue)
{
    ...
}
```

<a name="Templates"/>

### Templates

// TODO

<a name="Styles"/>

### Style setters

// TODO

<a name="LocalizationScope_ResourceManager"/>

### Multiple resource files and assemblies

By default the `Loc` extension uses the default resource file (`Properties/Resources.resx` in C# 
and `My Project/Resources.resx` in VB.NET) to access resources. The `LocalizationScope.LocalizationManager` 
attached property can be used to specify a different resource file located in the same or another assembly.

```XAML
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager AssemblyName='SomeAssembly', ResourceFile='SomeAssembly.Properties.SomeResources'}" ...>
...
</SomeElement>
```

The `ResourceManager` extension can be used to reference a resource file located in any assembly. It has two forms:

*Specify assembly name and resource file path*
```XAML
<SomeElement ... LocalizationScope.ResourceManager="{ResourceManager AssemblyName='SomeAssembly', ResourceFile='SomeAssembly.Properties.SomeResources'}" ...>
...
</SomeElement>
```

*Specify type reference*

```XAML
<SomeElement ...  xmlns:properties="clr-namespace:SomeAssembly.Properties" LocalizationScope.ResourceManager="{ResourceManager Type={x:Type properties:SomeResources}" ...>
...
</SomeElement>
```

The value of `ResourceFile` can be either a full path to the file (e.g. `SomeAssembly.Properties.SomeResources`) or a partial path (e.g. `SomeResources`)
in which case the extension assumes the resource file is located in the `Properties`/`My Project` folder.

`LocalizationScope.ResourceManager` can be applied on any element and will affect the localization of the element
and its descendants.

**CAUTION** Specifying an invalid assembly name or an invalid resource file path causes an error at design-time and at runtime.
The reason for this is that since the neutral culture of a resource file is stored in the main assembly typically such errors 
are caused by misspelling assembly or resource file name.

<a name="UserControls"/>

### User controls

User controls are localized the same way as windows - there is no difference.

<a name="CustomControls"/>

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

See the [Code-behind](#CodeBehind) section for information on how to localize properties from code-behind.

<a name="Libraries"/>

### Libraries

When localizing windows and user controls in a library it is convenient to store the resources in the same library.
For this reason by default the `Loc` extension uses the default resource file of the library (e.g. `SomeLibrary/Properties/Resources.resx`).

Windows located in a library are localized in the same way as windows in the main assembly. There is a 
slight difference on how user controls and custom controls are localized.

<a name="Libraries_UserControls"/>

#### User controls

Since a user control can be used inside a window or another user control it can inherit the resource manager set via 
`LocalizationScope.ResourceManager` on some of its ancestors. To avoid that it is necessary to explicitly specify
which resource manager should be used for the control.

```XAML
<UserControl ... LocalizationScope.ResourceManager="{LocalResourceManager}" ...>
...
</UserControl>
```

The `LocalResourceManager` extension provides a shorter form for specifying a resource file located in the same assembly.
When used without any parameters (e.g. `{LocalResourceManager}`) it references the default resource file of the
assembly. A resource file name can also be specified as its parameter:

```XAML
<UserControl ... LocalizationScope.ResourceManager="{LocalResourceManager SomeResources}" ...>
...
</UserControl>
```

```XAML
<UserControl ... LocalizationScope.ResourceManager="{LocalResourceManager SomeAssembly.Properties.SomeResources}" ...>
...
</UserControl>
```

The parameter can be either a simple name (e.g. `SomeResources`) or a full path (e.g. `SomeAssembly.Properties.SomeResources`).
When a simple name is specified the extension looks for the resource file in the `Properties`/`My Project` folder of the
project.

**CAUTION** The `LocalResourceManager` can be applied only on `Window` and `UserControl` elements. An error occurs
if it is applied on a different element.

<a name="Libraries_CustomControls"/>

#### Custom controls

Localizing a custom control located in a library requires specifying the resource file in the constructor
of the control. For example, to specify the default resource file the following can be used:

```C#
public CustomControl()
{
    LocalizationScope.SetResourceManager(this, Properties.Resources.ResourceManager);
}
```

<a name="CodeBehind"/>

### Code-behind

Properties can be localized in code-behind by using the extension methods exposed by the `LocalizationExtensions` type.
The `Property` extension method is used to obtain a reference to a dependency or a non-dependency property.
Then one of the extension methods of the returned value can be used to specify how the property is localized.

```C#
var userInfo = new UserInfo(){ ... };
textTitle.Property(TextBlock.TextProperty).Resource("Text_Title");
textUserName.Property(TextBlock.TextProperty).ResourceFormat("Text_UserName", new Binding(nameof(UserInfo.UserName)){ Source = userInfo });
textUserBirthDate.Property("Text").Format("{0:d}", new Binding(nameof(UserInfo.BirthDate)){ Source = userInfo });
textUserAccountBalance.Property(Text).CallbackResourceFormat(GetAccountBalance, null, "Text_AccountBalance", new Binding(nameof(UserInfo.UserID)){ Source = userInfo });
```

The value passed to the `Property` extension method can be `DependencyProperty`, `PropertyInfo` 
or a string (property name).

It is also possible to remove the localization from a property by using the `Remove` method:

```C#
textUserName.Property(TextBlock.TextProperty).Remove();
```

<a name="GetResource"/>

#### Accessing localized resources directly

Localized resources can be loaded directly in code-behind by simply using the corresponding class generated
by Visual Studio. For example,

```C#
var text = Properties.Resources.Text_HelloWorld;
```

However, this approach does not take into an account cases when the culture of an element is affected
by the `LocalizationScope.UICulture` attached property. To load a resource within the scope of a
particular element (respecting `LocalizationScope.UICulture` and `LocalizationScope.ResourceManager`)
use the `GetResource` attached method:

```C#
var text = someElement.GetResource("Text_HelloWorld");
```
```C#
var text = someElement.GetResource(nameof(Properties.Resources.Text_HelloWorld));
```

<a name="LocalizationScope_Culture"/>

### Mix multiple languages

The `LocalizationScope.UICulture` and the `LocalizationScope.Culture` attached properties can be used to set the cultures
of an element and its descendants. This makes it possible to mix multiple languages and formatting cultures in the same
application/window/user control. This is also a convenient way to preview the localization in different languages at design-time.

*XAML*
```XAML
<Grid x:Name="panelInfo" ... LocalizationScope.UICulture="{CultureInfo fr}" ...>
...
</Grid>
```
*Code-behind*
```C#
LocalizationScope.SetUICulture(panelInfo, CultureInfo.GetCulture("fr"));
```

<a name="MultipleUIThreads"/>

### Multiple UI threads

The `Loc` extension works with multiple UI threads out of the box. `LocalizationManager` provides several properties and
methods to support multiple UI threads.

###### GlobalUICulture & GlobalCulture properties

Sets the culture of all UI threads. Can be accessed from any thread, including a non-UI thread. 
In contrast `CurrentUICulture` and `CurrentCulture` sets the culture of the current UI thread only.

###### GlobalUICultureChanged & GlobalCultureChanged events

Raised when the culture is changed by using some of the properties above.

###### SpawnUIThread(...)

Spawns a new UI thread and automatically sets the culture of the thread to the global culture.

**Next:** [[Demo project]]