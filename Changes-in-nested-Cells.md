Cells can be nested into deep layers, and reduced down to a single changing value via Cell.switchC

However, there's a potential gotcha to keep in mind when mixing different data types with Cells. Consider the following (copied from the unit test [here](https://github.com/SodiumFRP/sodium-typescript/blob/master/src/tests/unit/NestedLift.spec.ts)) 

```
const out = new Array<number>();
const ccOriginal = new Cell<Cell<number>>(new Cell(1));
const sOffset = new StreamSink<number>();
const cOffset = sOffset.hold(0);

const cTotal = ccOriginal.map(cOriginal =>
    cOriginal.lift(cOffset, (value, offset) => value + offset)
);

const cFinal = Cell.switchC(cTotal);

cFinal.listen(value => {
    out.push(value);
});

sOffset.send(2);
sOffset.send(4);

expect(out).toEqual([1, 3, 5]);
```

The final result of this is as expected - changing the inner value of a Cell<Cell<number>> and switching on the top level Cell will give a Cell of the changing value.

But what if we adapt this slightly so that it's not a `Cell<Cell<number>>` but rather `Cell<{cValue:
 <Cell<number>}>`

If we take the same basic approach and map that top-level cell, to get our data struct - where the new data struct is now presumably with an updated `cValue`, will the changes propogate up? Specifically, this code:

```
interface Data {
    cValue: Cell<number>;
}
const out = new Array<number>();
const cOriginal = new Cell<Data>({cValue: new Cell(1)});
const sOffset = new StreamSink<number>();
const cOffset = sOffset.hold(0);

const cTotal = cOriginal.map((data:Data) => {
    return {
        cValue: data.cValue.lift(cOffset, (value, offset) => value + offset)
    }
})

const cFinal = Cell.switchC(cTotal.map(data => data.cValue));

cFinal.listen(value => {
    out.push(value);
});

sOffset.send(2);
sOffset.send(4);

expect(out).toEqual([1, 3, 5]);
```

The answer to that is - _no_, it won't. The value of `out` in that example will remain `[1]`.

The reason is that there's nothing prompting `cOriginal` (the top-level cell) to change, and so it continues to see the static `data` structure as it originally existed. In the first example this is a non-issue, because the original data structure is just a pure Cell - which by definition represents a changing value.

Although it seems like we get a `Cell<Cell<number>>` in the end via a map, we're really skipping over the fact that the second Cell is underneath a static object.

In other words, it's misleading in this case because _it's really seeing the old Cell - not the old value in the same changing Cell._

So, if you avoided the temptation to scroll down to the second unit test linked above - here is a solution where we have the same setup of `Cell<{cValue: <Cell<number>}>`. We only need to move the changing `cOffset` Cell up a level so that changes there will cause `cTotal` to change as well:

```
interface Data {
    cValue: Cell<number>;
}
const out = new Array<number>();
const cOriginal = new Cell<Data>({cValue: new Cell(1)});
const sOffset = new StreamSink<number>();
const cOffset = sOffset.hold(0);

const cTotal = cOriginal.lift(cOffset, (data, offset) => {
    return data.cValue.map(value => value + offset)
})

const cFinal = Cell.switchC(cTotal);

cFinal.listen(value => {
    out.push(value);
});

sOffset.send(2);
sOffset.send(4);

expect(out).toEqual([1, 3, 5]);
```