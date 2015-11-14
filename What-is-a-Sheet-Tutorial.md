# What is a Sheet.

In physical terms, think of a Sheet as a piece of paper. It is a blank canvas which can be drawn to. It can be interacted with, move and resize. It can lay on top of other sheets.

In programming terms, a [[Sheet]] is the base class of all UI components. Everything you interact with is either a Sheet or a subclass of Sheet.

A Sheet has a position, its own canvas, callbacks for drawing and events, an ID, and methods for manipulating children. Knowing exactly how the class works is essential to mastering Sheets, as it is arguably the most important class there is.

When making custom classes, they must either extend `Sheet` or some subclass of it.

> Don't know what to put here :unamused: