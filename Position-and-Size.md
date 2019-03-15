Each node has the following properties:
`RelativeX`, `RelativeY`, `Width`, `Height`.

# XML / XAML
## Scaling
In XML, they can be set to values. If the node is supposed to scale to their parent, a `%` is added to the value to signify percentage.
```XML
<Width>50</Width>
```
```XAML
<Node Width="50"/>
```
The above code sets the width to 50 pixels
```XML
<Width>50%</Width>
```
```XAML
<Node Width="50%"/>
```
The above code sets the width to 50% of the parent.

## RelativeX and RelativeY Explained
`RelativeX` and `RelativeY` signify the relative coordinates of the current node in regards to their parent. These values depend on the `VerticalAlignment` and `HorizontalAlignment`.<br/>
If `VerticalAlignment` is `Left`, `RelativeX` will mean the left padding of the node.<br/>
If `VerticalAlignment` is `Right`, `RelativeX` will mean the right padding of the node.<br/>
If `VerticalAlignment` is `Center` or `Stretch`, `RelativeX` will be added to the X coordinate of the center of the parent to form the X coordinate of the child.
<br/> Using these values, one can easily manipulate the layout of the menu.

# C# Implementation
If you want to implement and work on the position and size in C#, there are multiple variables and properties involved.

## Read-Only Properties
* `AbsolutePosition` returns a `Point` containing the position of the node on the screen.
* `RelativePosition` returns a `Point` containing the relative position of the node in regards to its parent.
* `Width` returns the current width of the node.
* `Height` returns the current height of the node.

## Settable Properties
* `DesiredRelativePosition` can be set to ask the node to reposition. In case one of the coordinates set is a percentage value, set its following boolean value to true. Else set it to false.
* `DesiredWidth` can be set to ask the node to reposition. In case the value is a percentage, set its boolean value to true. Else set it to false.
* `DesiredHeight` can be set to ask the node to reposition. In case the value is a percentage, set its boolean value to true. Else set it to false.
* `PercentageX` is a boolean value. If it is true, `DesiredRelativePosition.X` will be taken as a percentage of the parent width.
* `PercentageY` is a boolean value. If it is true, `DesiredRelativePosition.Y` will be taken as a percentage of the parent height.
* `PercentageWidth` is a boolean value. If it is true, `DesiredWidth` will be taken as a percentage of parent width.
* `PercentageHeight` is a boolean value. If it is true, `DesiredHeight` will be taken as a percentage of parent height.