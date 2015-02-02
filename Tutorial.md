#LibGdx In-Game Console Tutorial
This guide will concisely explain how to use the Console so that you can get right into the swift development environment that the Console provides.

**Notes**  
* This guide assumes you already know how to make a basic game with either Scene2D or basic Gdx inputs.

---

## Creating the Console
Creating a console for your game could not get any simpler! All you have to do is instantiate a Console object:

`Console console = new Console();`

Then add a CommandExecutor to it:

`console.setCommandExecutor(new MyCommandExecutor());`.

Make sure to remember to draw the console in your draw phase!

`console.draw()`.

You should draw the console **last** to ensure that it is always visible. Also, the console does not need to be drawn within your game's batch beginning and end; it uses its own batch.

##Creating the CommandExecutor
The CommandExecutor is the class that contains all the methods that you will be able to use in the Console's window. It is also mandatory to add one to the console otherwise it will not function!

To create the CommandExecutor simply create a new class (it can be an inner class, if you want, but it **cannot** be `private`) that extends the base class, `CommandExecutor`:

`public class MyCommandExecutor extends CommandExecutor`

Then, all you have to do is start creating **public** methods within that class! Remember to add it to your console!

## Input Detection
If your game uses Stages, then just look at [[Input Processing]].

Otherwise, what you will have to do is check whether or not any touches that occurred hit the console and only have your game react if they did not. This can be easily done by calling:

`console.hitsConsole(screenX, screenY)`

Make sure to give the console the **screen coordinates** and not any adjusted coordinates.