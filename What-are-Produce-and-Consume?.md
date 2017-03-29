Suppose we have the following kinds of plans:

```
Plan ::= TableScanPlan(table: Table)

       | FilterPlan(child: Plan, pred: Tuple => Bool)

       | JoinPlan(left: Plan, right: Plan)
```

And we build a plan tree like this:

```
plan = new FilterPlan(
         child: new TableScanPlan(table),
         pred: (tuple: Tuple) => tuple.key < 1
       )
```

Then how do we execute this plan?

We define a `Produce(onResult: Tuple => ())` function for each kind of plan.

```
def TableScanPlan.Produce(onResult: Tuple => ()) {
  foreach tuple in this.table {
    onResult(tuple)
  }
}
```

```
def FilterPlan.Produce(onResult: Tuple => ()) {
  this.child.Produce((tuple: Tuple) => {
    if this.pred(tuple) {
      onResult(tuple)
    }
  })
}
```

```
def JoinPlan.Produce(onResult: Tuple => ()) {
  hash_table = new HashTable
  this.left.Produce((tuple: Tuple) => {
    
  })
}
```