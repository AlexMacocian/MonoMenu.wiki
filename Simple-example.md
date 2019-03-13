To use in a project, do the following steps:

Declare a monomenu object globally: 
```C#
MonoMenu m;
```
And initialize it in `LoadContent()` method as follows:
```C#
m = new MonoMenu(GraphicsDevice, Content);
m.Load("test.xml");
```
Then, add the following in `Update(GameTime gameTime)`
```C#
MouseInput.Poll(gameTime);
m.Update(gameTime);
```
And lastly add the following in `Draw(GameTime gameTime)`
```C#
m.Draw(spriteBatch);
```