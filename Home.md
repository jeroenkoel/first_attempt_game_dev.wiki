# Week 1

## What did I learn this week
- How to make C# project and how to install the OpenTK package
- How to create a window with OpenTK by creating a class and adding `: GameWindow` after it. Something akin to below

```CSharp
namespace OpenTK_Basics
{
    class Game : GameWindow
    {
        public Game(int width, int height, string title) 
            : base(GameWindowSettings.Default, new NativeWindowSettings() 
            {
                // add window settings here
            })
        {
        }
    }
}
```
- I learned a tiny bit about shaders. Not enough to conclude anything though
- I learned about VertexBufferObjects (VBO) and VertexArrayObjects (VAO)

## Stuff that I wanna learn based on what I learned
- I want to learn more about how to make your own shader
- I want to learn more deeply about VBOs and VAOs
