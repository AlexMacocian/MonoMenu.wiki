You need to define the menu using `<Menu>` tags:
```XAML
<Menu>
</Menu>
```
In between these tags you can insert the nodes, each node having the attributes enumerated both in `Features` page and below:
```XAML
<Rectangle Name="" Width="" Height="" RelativeX="" RelativeY="" Style="" Font=""
           Background="" Foreground="" VerticalAlignment="" HorizontalAlignment=""
           VerticalTextAlignment="" HorizontalTextAlignment="" Text="" FontSize=""
           BorderSize="" BorderColor="" Visibility="" AutoArrange="" Orientation=""
           Source="" Radius="">
```

If the node has events or children, they have to be inserted between `<Events>` and `<Children>` tags as following:
```XAML
<Rectangle>
   <Children>
   </Children>
   <Events>
   </Events>
<Rectangle>
```
To learn more about events and their attributes, go the `Features` page and the `Events` page.