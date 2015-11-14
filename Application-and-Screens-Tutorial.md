# Application and Screens Tutorial.

Knowing how to use Screens is important to make your program function as intended. Some programs will want to draw one thing to the screen and the left monitor, one thing to the right monitor, and another to the top and bottom monitors. For this, Screens are used. If all you want to do is draw to the computer screen, however, very little work is required.

The term 'target' will be used here for something to be drawn to, for example a monitor or the computer screen.

Every Application starts off with one Screen. This is stored under `Application.screen`, and draws to just the computer terminal by default. If all you need is to draw to the computer screen, you just need to use this.

However, multiple Screens can be added to a single Application, so an Application can display different content on different targets, while sharing some content between targets. Every Screen has its own set of elements, and its own `canvas` ([[ScreenCanvas]]) which they draw to. When a change is made, this canvas is updated, then drawn to all the targets of the Screen. This functionality was intended for servers where a single computer might have monitors on different sides and an interactive interface in the computer itself. 

To get started, you need to make an Application.

```lua
local application = Application()
```

The default Application screen can be accessed like this:

```lua
application.screen
```

And custom screens can be added like this:

```lua
local screen_two = Application:addScreen()
```

Monitors can be added to that custom screen (and the default application screen), like this:

```lua
screen_two:addMonitor "left"
application.screen:addMonitor "right"
```

Elements can be added to a Screen just like a Sheet:

```lua
local element = screen_two + Sheet( ... )
local element_two = application.screen:addChild( Sheet( ... ) )
```