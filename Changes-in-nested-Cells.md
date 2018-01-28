# NOTE

## This article is currently incorrect. The results are accurate but the reasons why are not. It will be updated soon.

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

But what if we adapt this slightly so that it's not a `Cell<Cell<number>>` but rather `Cell<Data<Cell<Number>>>` where `Data` is a plain object?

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

Although it seems like we get a `Cell<Cell<number>>` in the second example via that map at the end, we're really skipping over the fact that the second Cell is underneath a static object - which never changed. So ultimately we're left with that original Cell which was never updated.

In other words, _it's really seeing the old Cell - not the old value in the same changing Cell._ That's an important distinction to internalize :)

So, what can we do in this case - we want our update and we want it ~now~ at some arbitrary point in continuous time!

The second unit test linked above has a solution. By lifting `cOffset` into `cOriginal` right away, we cause the inner `cValue` to be swapped to a new one upon change:

```
interface Data {
    cValue: Cell<number>;
}
const out = new Array<number>();
const cOriginal = new Cell<Data>({cValue: new Cell(1)});
const sOffset = new StreamSink<number>();
const cOffset = sOffset.hold(0);

const cTotal = cOriginal.lift(cOffset, (data, offset) => {
    return {
        cValue: data.cValue.map(value => value + offset)
    }
})

const cFinal = Cell.switchC(cTotal.map(data => data.cValue));

const kill = cFinal.listen(value => {
    out.push(value);
});

sOffset.send(2);
sOffset.send(4);

expect(out).toEqual([1, 3, 5]);
```