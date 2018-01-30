The goal of this article is to explain how to work with Sodium without leaking memory.

Sodium manages its own memory via a builtin system. This is rather unique for Garbage-Collected languages/runtimes like Typescript, and in some cases there may be a few requirements on the API side in order to help Sodium keep track of things.

# Using FRP in lambdas (typescript only)

Consider the following code (where `c` means "Cell" and `s` is "Stream"):

```
ccTopping = cFood.map(food => food.isPasta ? cPastaSauce : cSalt);
cTopping = Cell.switchC(ccToping);
```

(_yes - "cSalt" is an intentional pun_)

In that code sample, we return a Cell of various toppings depending on the type of food. We might ask - why store the toppings in a Cell as opposed to just a plain object? The reason is that we want the topping itself to be dynamic - for example, `cPastaSauce` itself might vary depending on some "spicyness" setting.

If those toppings are themselves tracked via the FRP system, outside of this example, then the above code will work as-is without any leaks. For example, if we display the current values of `cPastaSauce` and `cSalt` by giving them a listener.

However, if the only end-point of those Cells are in this `cFood.map`, then we must inform Sodium to explicitly track these. That's the purpose of the builtin "lambda" functions. You use it like this:

```
ccTopping = cFood.map(lambda2(food => food.isPasta ? cPastaSauce : cSalt, [cPastaSauce, cSalt]));
```

In other words, you call `lambdaN` where the first argument is the lambda itself, and the second is an Array of the Cells you wish to use in the function.


# Unreachable Cells in switch

This is currently being investigated - see http://sodium.nz/t/lost-cells-in-switch/267