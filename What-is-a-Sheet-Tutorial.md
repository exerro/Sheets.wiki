# What is a Sheet

In physical terms, think of a Sheet as a piece of paper. It is a blank canvas which can be drawn to. It can be interacted with, moved and resized. One sheet can contain zero or more smaller sub-sheets. Sheets can also be layered in various ways, and moved around dynamically, opening the possibility of complex, interactive layouts.

In programming terms, a [[Sheet]] is the base class of all UI components. Everything you interact with is either a Sheet or a subclass of Sheet. In order for custom classes to work, they have to extend `Sheet` or some subclass of it.

A Sheet has a position, its own canvas, callbacks for drawing and events, an ID, and methods for manipulating its children. Knowing exactly how the class works is essential to mastering Sheets, as it is arguably the most important class there is.