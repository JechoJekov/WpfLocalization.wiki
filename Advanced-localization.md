## Advanced localization

* [Callbacks](#Callbacks)
* [Templates](#Templates)
* [Styles](#Styles)
* [Multiple resource files and assemblies](#LocalizationScope_ResourceManager)
* [Libraries](#Libraries)
  * [Windows](#Libraries_Windows)
  * [User controls](#Libraries_UserControls)
  * [Custom controls](#Libraries_CustomControls)
* [Code-behind](#CodeBehind)
* [Mix multiple languages](#LocalizationScope_Culture)
* [Multiple UI threads](#MultipleUIThreads)


<a name="Callbacks"/>

### Callbacks

// TODO

<a name="Templates"/>

### Templates

// TODO

<a name="Styles"/>

### Styles

// TODO

<a name="LocalizationScope_ResourceManager"/>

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

<a name="Libraries"/>

### Libraries

Localizing windows and user controls in a library it is convenient to store the resources in the same library. Therefore, by default
the `Loc` extension uses the default resource file inside the library.

<a name="Libraries_Windows"/>

#### Windows

Assuming that the default resource file is used no extra steps are required to localize a `Window` in a library.

<a name="Libraries_UserControls"/>

#### User controls

For performance reasons localizing a user controls requires setting the `LocalizationScope.ResourceManager` property on the `UserControl` tag.
To reference the default resource file simply use the `LocalResourceManager` extension without a parameter as in the example below:

```XAML
<UserControl ... LocalizationScope.ResourceManager="{LocalResourceManager}" ...>
...
</UserControl>
```

<a name="Libraries_CustomControls"/>

#### Custom controls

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

<a name="CodeBehind"/>

### Code-behind

Properties can be localized in code-behind by using extension methods exposed by the `LocalizationExtensions` type.

```C#
var userInfo = new UserInfo(){ ... };
textTitle.Property(TextBlock.TextProperty).Resource("Text_Title");
textUserName.Property(TextBlock.TextProperty).ResourceFormat("Text_UserName", new Binding(nameof(UserInfo.UserName)){ Source = userInfo });
textUserBirthDate.Property("Text").Format("{0:d}", new Binding(nameof(UserInfo.BirthDate)){ Source = userInfo });
```

The value passed to the `Property` info can be `DependencyProperty`, `PropertyInfo` or a string (property name).

It is also possible to remove the localization from a property by using the `Remove` method:

```C#
textUserName.Property(TextBlock.TextProperty).Remove();
```

<a name="LocalizationScope_Culture"/>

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

<a name="MultipleUIThreads"/>

### Multiple UI threads

// TODO