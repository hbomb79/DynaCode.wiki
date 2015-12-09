DynaCode like most ComputerCraft framebuffers runs from a `while` loop. The while loop yields on every iteration at a `coroutine.yield`, which is a more direct version of os.pullEventRaw.

When an event is captured it is [[processed and converted|Event Creation]] into a DynaCode Event instance. [[Daemons]] and other processes may like to capture these events without having to wrap the DynaCode engine in their own engine.

This is why an [[Application Instance|Application]] exposes an EventManager. The manager allows you to register, remove and 'ship' to event handlers. This feature is very helpful for Daemons or custom listeners.

To begin, you must first create an application instance which, throughout this tutorial will be `app`. Once created, you can then access `app.event` to grab the EventHandler, this will be `eventHandler` throughout this tutorial

```lua
local app = Application( term.getSize() )
local eventHandler = app.event
```

#### Register an event handler
In order to create a listener you must specify 4 arguments:
- The name/ID of the handler.
- The main category of the event.
- The sub category of the event.
- The callback to use when the event is caught.

So, for example. I am going to create a handler that will close the application and print `"You have closed the program"` when the user terminates the program (or the 'terminate' event is submitted)

```lua
event:registerEventHandler( "CloseProgramOnTerminate", "TERMINATE", "EVENT", function()
  self.application:finish(function()
    print("You have closed the program")
  end)
end)
```
Lets take a look at what thats doing, shall we?

**Firstly**, I create the event handler using the format `registerEventHandler( ID, mainType, subType, callback )`. I name my handler something descriptive and pass the event types.

Because I do **not** have a TerminateEvent class and have not told DynaCode what event type to spawn on 'terminate', it creates an UnknownEvent type. To create a handler for an UnknownEvent instance the mainType is simply the event name in capitals:
```lua
local e = { coroutine.yield() } --os.pullEventRaw()
-- e[1] == "timer" -> "TIMER"
-- e[1] == "terminate" -> "TERMINATE"
```

And, because its unknown DynaCode has no idea how to figure out the subtype. For mouse and key events it searches for a underscore (_) but because there is no class instance defined for our event that is not a default action. So instead it sets the subType (UnknownEventInstance.sub) to "EVENT".

That is why the main type is "TERMINATE" and the sub type is "EVENT".

**Secondly** I call `self.application:finish()`. When the EventHandler is instantiated 1 constructor argument is passed. The argument is the Application creating the handler. This is stored in the instances `application` field so we can access it using `self.application`. Because Application classes have a `finish` method to stop the application, I call it.

The `finish` method accepts a callback to run after stopping the program so, **lastly** I utilise it by passing a function to the `finish` call. This function simply prints `"You have closed the program"`.

If you run that program you will see that if you hold `CTRL+t` *or* manually queue the 'terminate' event the callback will run, closing the program and printing our message.