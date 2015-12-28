DynaCode DCML is a complex subject. Due to this, I have created a system that allows developers to register their tags to a DynaCode global space. This tag registration will then be used when a DCML tag with that name appears.

The registration has the ability to define almost exactly how DynaCode will create the new instance, as a matter of fact you can _completely_ take over by using a customHandler. This function will let you do everything, from creating the instance to passing the arguments and creating callbacks.

### How do I register my tag
To register your tag you simply need to insert a code snippet in the document that defines it (well, it can be anywhere but for neatness I keep them in the same document as the class)

For example, the tag registration for the `Button` node is this:
```lua
DCML.registerTag("Button", {
    contentCanBe = "text";
    argumentType = {
        X = "number";
        Y = "number";
        width = "number";
        height = "number";
        backgroundColour = "colour";
    };
    callbacks = {
        onTrigger = "onTrigger"
    };
    callbackGenerator = "#generateNodeCallback";
    aliasHandler = true
})
```

Lets go through this quickly. The first option `contentCanBe` tells DynaCode that if the content (the stuff between the opening and closing DCML tag) is a string then it is to be set as `text` on the instance. In this case rather than `<Button text="hey" />` I can do `<Button>Hey</Button>`, its really up to you which you prefer.

The `argumentType` table specifies that the `X`, `Y`, `width`, `height` and `backgroundColour` must be converted into a _specific_ type before being passed into the instance constructor. Because *all* arguments in DCML must be encapsulated in quotation marks I offer a way to ensure that your arguments are passed as the correct type without having to convert them manually later.

The supported argument types are: string, boolean, number and colour (or color). If a colour argument is found, the key-value (the colour itself) will be passed into the `colour` or `color` table depending on the spelling.

The callbacks table tells DynaCode to handle the key in a different way. In this case `onTrigger` is the key and value. This means that when the `onTrigger` key is defined on the DCML tag then the result of the `callbackGenerator` will be stored in the key-value `"onTrigger"` (yes, those quotes are there on purpose).

Now, the `callbackGenerator` allows you to specify what function is called when a callback needs to be created. This function *must* return a function. Because the callback is *always* a reference to a controller function ([[learn more|Stage-Controller]] you will need to create a function that grabs the controller method from the stage _every_ time the callback is called (incase the controller method changes between calls). You may notice that the callbackGenerator is not a function, but a string.

The string is pre-fixed with a hash '#' to signify that the following string is the name of a method on the instance to be created. So in this case I used `"#generateNodeCallback"` for the Button. All nodes should `extend` from `Node` and `Node` contains a method called `generateNodeCallback`. So when a callback is found the `generateNodeCallback` function is called on the `Node` class.

The function looks a little like this:
```lua
function Node.generateNodeCallback( node, a, b )
    return (function( ... )
        -- the stage must be re-gathered each time incase it's changed (I may make a more efficent system for handling this in the future.
        local stage = node.stage
        if not stage then
            return error("Cannot link to node '"..node:type().."' stage.")
        end
        stage:executeCallback( b, ... )
    end)
end
```

Last but certainly not least is the `aliasHandler`. This value can be a function, table or `true`. If its a function it will be called and the return value will be used as the alias. If its a table then the table will be used. However if its `true` (boolean) then the tag name (in this case 'Button') will be used as the class. Then the `__alias` table from the *raw* class will be used as the alias.

This means that if you use aliases in your class ([[learn more about aliasing|aliasing]]) then you can use the same alias with your DCML tag. Bear in mind that the instance version of `__alias_` is *completely ignored* by DCML. *Only* the raw class version is used. This is because the instance is not created until after the arguments are created. If the instance were created before then we would have no constructor arguments to pass. The arguments must be created first in-order to create an instance.