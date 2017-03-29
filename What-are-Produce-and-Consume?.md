Suppose we have the following kinds of plans:

```scala
Plan ::= TableScanPlan(table: Table)

       | FilterPlan(child: Plan, pred: Tuple => Bool)

       | JoinPlan(left: Plan, right: Plan, combine: (Tuple, Tuple) => Tuple)
```

We define a `Produce(onResult: Tuple => ())` function for each kind of plan.

```scala
def TableScanPlan::Produce(onResult: Tuple => ()) {
  foreach tuple in this.table {
    onResult(tuple)
  }
}
```

```scala
def FilterPlan::Produce(onResult: Tuple => ()) {
  this.child.Produce((tuple: Tuple) => {
    if this.pred(tuple) {
      onResult(tuple)
    }
  })
}
```

```scala
def JoinPlan::Produce(onResult: Tuple => ()) {
  hash_table = new HashTable

  this.left.Produce((left_tuple: Tuple) => {
    hash_table.Insert(left_tuple.key, left_tuple)
  })

  this.right.Produce((right_tuple: Tuple) => {
    if hash_table.HasKey(right_tuple.key) {
      left_tuple = hash_table.Retrieve(right_tuple.key)

      onResult(this.combine(left_tuple, right_tuple))
    }
  })
}
```

Now, for example, suppose we build a plan tree like this:

```scala
plan = new FilterPlan(
         child: new TableScanPlan(table),
         pred: (tuple: Tuple) => tuple.key < 1
       )
```

Then we call

```scala
plan.Produce((tuple: Tuple) => print(tuple))
```

## Going to the CodeGen world

```scala
def TableScanPlan::CodeGenProduce(codeGenOnResult: TupleName => ()) {
  print(
    """
    foreach tuple_1 in ${this.table} {
      ${codeGenOnResult("tuple_1")}
    }
    """
  )
}
```

```scala
def FilterPlan::CodeGenProduce(codeGenonResult: TupleName => ()) {
  this.child.CodeGenProduce((tupleName : TupleName) => {
    print(
    """
      if (${this.pred.CGenExpr(tupleName)}) {
        ${codeGenonResult(tupleName)}
      }
    """
    )
  })
}
```

```scala
plan.CodeGenProduce((tupleName: TupleName) => {
  print(
    """
    print(${tupleName})
    """
  )
})
```

Then our plan will generate the following code:

```scala
foreach tuple_1 in ${this.table} {
  if (tuple_1.key < 1) {
    print(tuple_1)
  }
}
```