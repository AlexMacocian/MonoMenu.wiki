### Styles are a way to generalize a menu and to reduce the amount of properties that need to be set for each individual menu.

# Properties
Styles can set the following properties:
* `FontSize`
* `BorderSize`
* `Foreground`
* `Background`
* `BorderColor`
You can also check out the `Features` page for what these properties mean and where they're applied.

# XML/XAML
To declare a style, in XML/XAML do the following:

In between the `<Menu>` brackets, place children named `<Style>` as following:
### XML
```XML
<Style>
	<Name>SomeStyle</Name>
	<BorderColor>Black</BorderColor>
	<BorderSize>0</BorderSize>
	<Foreground>White</Foreground>
	<Background>Red</Background>
	<FontSize>12</FontSize>
</Style>
```
### XAML
```XAML
<Style Name="SomeStyle" BorderColor="Black" BorderSize="0" Foreground="White" Background="Red" FontSize="12"></Style>
```

### The style declaration doesn't need to have all properties defined (it may also have none defined).
<br/>
Then, inside the node you want to apply the style, write
### XML
```XML
<Node>
   <Style>SomeStyle</Style>
</Node>
```
### XAML
```XAML
<Node Style="SomeStyle"/>
```

# C#
To declare and apply styles in C#, you have to create a new instance of the `Style` class:
```C#
Style s = new Style("SomeStyle");
```
Then you set whatever properties you want like:
```C#
s.FontSize = 20;
```
Last step is to set the style to a node like this:
```C#
menu["NodeName"].Style = s;
```