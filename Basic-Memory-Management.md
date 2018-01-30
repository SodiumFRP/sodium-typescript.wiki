Sodium manages its own memory via a builtin system. This is rather unique for garbage-collected languages/runtimes like Typescript, and in some cases there are a few requirements on the API side in order to help Sodium keep track of things.

## Using FRP in lambdas (typescript only)

Consider the following code (where `c` means "Cell" and `s` is "Stream"):

```
ccTopping = cFood.map(food => food.isPasta ? cPastaSauce : cSalt);
cTopping = Cell.switchC(ccTopping);
```

In that code sample, we return a Cell of various toppings depending on the type of food [1]. 

If those toppings are themselves tracked via the FRP system, outside of this occurrence, then the above code will work as-is without any leaks. One way to ensure that those Cells are tracked would be if we display the current values of `cPastaSauce` and `cSalt` by giving them a listener - or passing them through a series of mappings that _always_ results in those Cells being listened to.

However, if the only end-point of those Cells are in this `cFood.map`, then we must inform Sodium to explicitly track these. After all, cFood might _never_ be pasta[2], in which case cPastaSauce is also never tracked. Manually informing Sodium that it must track these Cells is the purpose of the builtin "lambda" functions. You use it like this:

```
ccTopping = cFood.map(lambda2(food => food.isPasta ? cPastaSauce : cSalt, [cPastaSauce, cSalt]));
```

In other words, you call `lambdaN` where the first argument is the lambda itself, and the second is an Array of the Cells you wish to use in the function.

[1] _Why store the toppings in a Cell as opposed to just a plain object? The reason is that we want the topping itself to be dynamic - for example, `cPastaSauce` itself might vary depending on some "spicyness" setting._

[2] _Of course cFood should really be some sort of fish :P_


# Unreachable Cells in switch

This is currently being investigated - see http://sodium.nz/t/lost-cells-in-switch/267