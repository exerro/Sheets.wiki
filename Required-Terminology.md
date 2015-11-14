# Required Terminology

To understand the majority of [tutorials](Tutorials) on this wiki, you will need to make yourself familiar with some terminology. This page lists basic terms used throughout the articles.

### Object-oriented Programming

These terms relate to [object-oriented programming](https://en.wikipedia.org/wiki/Object-oriented_programming). It is very important to understand this section, since Sheets is an object-oriented framework.

##### instance

An instance is an object of a class.

##### property, variable, attribute

All refer to non-function variables of the class or instance.

##### method

A method is a function that is used with instances and uses colon notation. An example method might be this:

```Lua
Instance:setX( 5 )
```

##### constructor

A constructor is a method that is called when an instance is created. If you have a class called `Class`, and a method called `Class`, that method will be called when an instance is created. More on this later.

##### static

A static variable or function is one that should be used with the class itself, rather than an instance. An example static function might be this:

```Lua
Class.setCustomConstructor( constructor )
```
