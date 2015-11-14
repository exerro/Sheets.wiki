# Screen class.

The Screen class is used for managing the display of elements onto various screens. Each screen has child nodes, which are drawn to a number of terminals.

## Constructor

```
Screen( Application application, number width, number height )
```

> Note, this is done internally when done with [Application:addScreen()](Application#addscreen).

## Implements

- [[IAnimation]]
- [[IChildContainer]]
- [[ISize]]

## Variables

### canvas

### changed

### parent

## Methods

## setChanged()

( state )

## addMonitor()

( side )

## removeMonitor()

( side )

## usesMonitor()

( side )

## addTerminal()

( t )

## removeTerminal()

( t )

## draw()

## handle()

( event )

## update()

( dt )