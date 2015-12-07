DynaCode Markup Language (DCML) is a powerful addition to DynaCode's features. It allows you to load node(s) from a file and import them into your stage. This removes the need to use Lua when creating and assigning settings to your nodes.

### Documentation
Every node or class that allows the use of the DCML parser will have a section showing example code for their class. However, tags are usually just the node class (Button, Input, Label etc...)

For example, to create and load a button into our project using DCML we could use the following:

**main.dcml**
```XML
<Button X="2" Y="2" width="9" height="4" >Hello World</Button>
```

**startup**
```lua
local app2 = Application( term.getSize() ) -- Application requires width, height
app.backgroundColour = colors.cyan

local stage = app + Stage({
    name = "TestStage";
    X = 5;
    Y = 5;
    width = 15;
    height = 7;
    textColour = colors.lightGray;
    titleTextColour = colors.white;
    titleBackgroundColour = 128;
    backgroundColour = colors.white;
    title = "Test Window";
})

stage:replaceWithDCML( "main.dcml" )

app:run()
```

After running this code you should see something like this:
![DynaCode application screenshot](http://puu.sh/lMsb4/6f6902210c.png)

### DCMLMatrix
When DynaCode parses a DCML file, it must know what arguments to type check, which ones to pass to the constructor and what functions can be used as stage controller callbacks.

For this reason the DynaCode DCML parser uses a 'DCMLMatrix'. The matrix is a key pair table that follows a format like so:

```lua
{
  tagName = {} --preferences
}
```
The tag name is the name of the label used in DynaCode, for instance the tag is 'Button' in this snippet: `XML <Button />`

The table of preferences instruct DynaCode how to create an instance of your tag, a table of the available settings, their value type and purpose can be found below.

|Name|Type|Description|Passed Arguments|Req. Returns|
|----|----|-----------|--------------|------------|
|customHandler|function|If specified, this function will be called instead of using DynaCodes parsing system|element *(table)*|Class Instance (of the tag)|
|argumentHandler|function|When no custom handler is defined, this function will be called first. Its task is to create a table of arguments suitable for use with `ParseClassArguments`. These arguments will be passed to the instance constructor|element *(table)*|Arguments *(table)*|
|instanceHandler|function **or** Sealed Class|This function will be called after generating the class arguments. The functions purpose is to create the object instance (node etc...) for use by the utilising object|Arguments *(table)*|Class Instance|
|childHandler|function|If the XML generated element has any children *(content between the opening and closing tags that is not a string. E.g another tag/node/etc...)* then this function will be called.|element *(table)*|**none**|
|callbackGenerator|function|If any callbacks are found on the XML element, this function will be called. [Learn more](#callbacks)|instance, key, element arguments *(Class Instance, string, table)*|function|
|callbacks|table|This table is used by the parser to determine which properties are callbacks. When a callback property is found it will be processed using the callback generator|**Not Applicable**|**Not Applicable**|
|argumentType|table|This table defines what properties are required to be a certain type. This does not however mean they are required to be defined.|**Not Applicable**|**Not Applicable**|
|contentCanBe|string|This string denotes the key that will have its value set to the content of an XML element.|**Not Applicable**|**Not Applicable**|

### Callbacks
DynaCode uses callbacks to allow developers to execute portions of code when certain events happen, like a button being clicked or a input text box being submitted. Because DCML is a table based serialised file, it would be very untidy to create callback functions inside of the DCML file.

This is why the stage controller was created. The controller allows you to register a function to a name, then in DCML you simply enter the function name preceded with a hash symbol (#) to tell DynaCode that this callback should be looked for in the node stage controller.

See the example below for further clarification.

File **main.dcml**
```XML
<Button X="2" Y="2" width="9" height="4" onTrigger="#submit">Hello World</Button>
```

File **main.lua**
```lua
local app = Application( term.getSize() ) -- Application requires width, height
app.backgroundColour = colors.cyan

local stage = app + Stage({
    name = "TestStage";
    X = 5;
    Y = 5;
    width = 15;
    height = 7;
    textColour = colors.lightGray;
    titleTextColour = colors.white;
    titleBackgroundColour = 128;
    backgroundColour = colors.white;
    title = "Test Window";
})

stage:replaceWithDCML( "main.dcml" )

stage:addToController("submit", function( self )
    error("Button '"..tostring( self ) .. "' has been clicked!")
end)

app:run()
```

Go ahead and run this code, when its running mess around with the button. Click on it, drag around etc.. When you click on the button, and then release the mouse while still hovering on the button the program will crash because our controller function is calling `error`. Your screen should look like this when you click the button:

![DynaCode Crash Screenshot](http://puu.sh/lMtKT/f9dc530187.png)

### More
Check [[this|DCML---Custom-Parsers]] page out for more info on the Lua structure for parsed XML