Why use Sheets?

* [Powerful inbuilt elements.](#powerful)
* [Quick development time for graphical applications.](#quick)
* [Efficient, flicker free rendering.](#efficient)
* [Extendible with support for advanced graphics manipulation.](#extendible)
* [Easy to use internal API when creating custom elements.](#custom)
* [Compatibility with CraftOS 2.0 planned.](#compatibility)

# Powerful

Sheets is powerful. With just the inbuilt elements, you can make buttons, scrollbars, text input fields, beautiful animations, and advanced styling options. In the near future, an XML-like language/format will be added, allowing entire applications to be loaded without a single line of Lua code!

# Quick

Sheets will cut down the development time of any graphical application drastically. By letting the developer focus simply on the end-user experience, all the internals of event handling, rendering, and updating, are completely cut out from the project. Even when creating custom elements, the easy to use internal API abstracts the complexity from the developer.

# Efficient

Sheets is designed to run quickly. By using an extensive buffering/caching system and only drawing changes to the screen, it's lightning fast.

# Extendible

Sheets is designed to be extended. It is easy to subclass classes such as `Sheet` and more specialised ones like `Button`, add default styling options, add custom exceptions, and have direct access to the rendering system, which allows complex games and visual effects to be achieved with small portions of code.

# Custom

Sheets is designed to be modified. It will never be possible to create an element that does _everything_ the developer could want, so it provides its own event and graphics systems which make everything simple. The custom event system is OOP based, meaning events are objects passed down the tree of nodes, and the graphics system gives each element its own canvas to draw to however it likes.

# Compatibility

CraftOS 2.0 (aka Dan's Secret Project) should be coming out soon. It will feature awesome new graphics capabilities that aren't like anything CC has ever seen before. When it comes out, steps will be taken (very quickly) to make Sheets fully compatible with the new system. The graphics library already supports most aspects of the new rendering, and only text needs to change.