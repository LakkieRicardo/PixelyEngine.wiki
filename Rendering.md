# Render pipeline
Pretending that this is as official as something as the _The OpenGL Pipeline_ is a joke, but there is a system behind it all. Here's a diagram to describe it:

![<Insert Diagram Here>](https://image.ibb.co/d17GWR/Diagram.png)

Essentially, the system can be abstracted into two steps, and those are:
1. Submit
2. Draw
To put it in a more clear way, you get your game's rendering engine, and you ask the rendering engine to draw an image to the screen at position _x_ and _y_ in the screen space. The rendering engine does **not** provide a level to draw something in. It **only** provides a way to draw things onto the screen, and as such, it is considered a very low-level part of the library. Things like `Entity#renderer` is a slightly more high-level form of rendering.

***

## Submitting data

There are multiple ways to input ways to a `RenderEngine`. The following list are all the ways and where they get their data from.
1. `Sprite, int, int` - _This way actually where every option goes to, and the parameters are the Sprite being the image to draw, the first `int` meaning the x position, and the second `int` meaning the y position._
2. `Tile` - _This way calls the first method, and it gets its data from the `Tile#sprite` variable, and `Tile#pos` variable. Other than that, it just calls the first method._
3. `Entity` - _This uses the `Entity#renderer` variable and calls that. If you call the `Entity#render(PixelyContext)` is the same as this. This should use the first method, but it is up the entity(If no renderer is put into the `Entity`, the entity's sprite is)._


***

## Drawing

The second step, drawing, is the step that can be forgotten. All you _really_ need to do is submit data to be drawn, and after the end of each render cycle, the calculated image will be sent to the screen.

***
## Actually writing the code

It's easy to forget this part, but it's important. To begin, you first need to select an implementation:
* `RenderEngineBasic` - Used for testing
* `RenderEngineGraphics` - Used for larger-scale applications
* `RenderEngineShaded` - Used for basic lighting