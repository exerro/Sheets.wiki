### Downloading Sheets

First of all, you'll want to download Sheets.

If you're using [Annex](https://www.github.com/Exerro/Annex), you'll want to download the `src` folder under the name `sheets`, as well as the [graphics library](https://github.com/Exerro/CC-Graphics-Library) under the name `graphics`. See [[Using Sheets with Annex]].

Otherwise, you'll need to decide whether you want to use it as an API or a library. The only difference here is that if you use the library version, you can keep `sheets` local, rather than having it added to `_G`. Download the respective file from the [builds](https://github.com/Exerro/Sheets/tree/master/builds) folder.

##### API

```lua
os.loadAPI "sheets"
```

##### library

```lua
local sheets = dofile "sheets"
```

### Making an application

The structure of a Sheets program is as follows:

```
Application
    Screen
        Element
```

First, you can create an [[Application]], like this:

```lua
local application = sheets.Application()
```

Application is a class that handles events and screens. If you want to use Sheets, you need to create an Application. Screens contain elements and draw to various terminals and monitors. By default, an Application will have a Screen object that draws to the computer screen, which is accessible as `application.screen`. In short, if you want to make things draw to the screen, add them to `application.screen`.

Now, to add some things. If you've built with Annex, not all elements will be available, which is noted in [[Using Sheets with Annex]]. Otherwise, you can use every element Sheets provides. Let's make a button.

```lua
local button = Button( 0, 0, 20, 5, "Hello world!" )
```

This, however, won't draw. It's floating around in a void, and won't do anything. To add it to the screen, you do this:

```lua
application.screen:addChild( button )
```

As this is fairly verbose, it can be shortened to either of the following lines:

```lua
local button = application.screen:addChild( Button( 0, 0, 20, 5, "Hello world!" ) )
local button = application.screen + Button( 0, 0, 20, 5, "Hello world!" )
```

Now, just to make things fancy, let's give the button an `onClick` callback. Callbacks are just functions that are called when something happens, for example, when the button is clicked. This way, there is no need to constantly poll for events, as the callback is invoked (called) automatically.

```lua
function button:onClick()
    application:stop()
end
```

All that's left now is running the application. This will begin a loop that handles events and rendering, and is just one line:

```lua
application:run()
```

In total, the code is as follows:

```lua
local sheets = dofile "sheets"

local application = sheets.Application()
local button = application.screen + Button( 0, 0, 20, 5, "Hello world!" )

function button:onClick()
    application:stop()
end

application:run()
```

That will make a button at the top, left of the screen which stops the application from running when clicked.

From here, the [[Tutorials]] would be a good place to start, and for a more specific reference, see the [[Documentation]].