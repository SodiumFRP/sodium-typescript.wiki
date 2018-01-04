Sending to a sink that has no listeners registered will result in the exception `send() was invoked before listeners were registered.`

This is intentional due to the trickery needed to implement the proper memory management on Typescript. We only create the notification machinery when a listener is added. If we ignored the value instead of throwing an exception, then if there were a cell that held the value, then it would not be changed by the sent value. So, an exception is better than unexplained weird behaviour.

A workaround to allow sending first and adding a listener later is to create a so-called "dummy listener", which is just a no-op function. For example: `sFoo.listen(() => {})`