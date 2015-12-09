DynaCode is a class based graphics framework for ComputerCraft. I developed DynaCode with the goal of creating an easy to use, fast framework that allowed developers to create their own on screen objects (nodes).

DynaCode does exactly that, because DynaCode emulates the Lua metatable system inside of classes, they are dramatically faster than usual Lua class systems. This along with other changes to the source code designed for speed really give DynaCode a speed boost.

#### Download
*DynaCode is not finished, because of this downloading is a little more complex than it will be on launch day.

If you just want to download the ready-to-go built version of DynaCode then download **bin/DynaCode.lua** from the master branch, you can place this file anywhere in your computer (doesn't have to be in /bin)

However, if you would rather build DynaCode yourself you will have to download the source files (**src/**) and the builder (**dobuild.lua**).

Then, execute the following command in your ComputerCraft terminal:
```lua
dobuild.lua /src DynaCode.lua
```

#### Loading
DynaCode *can* be loaded as an API, however this is not recommended as it can lead to undesired side-effects and environment issues. Instead use dofile:

```lua
dofile("path/to/DynaCode.lua")
```
Once executed all files will have access to DynaCode's library.

#### What now?
Now that you have DynaCode loaded its time to use it, the following pages provide good resources for learning how to use DynaCode correctly and efficiently.

- [[Applications|Applications]]
- [[Stage Basics|Stages]]
- [[Understanding Nodes|Nodes]]