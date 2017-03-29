## Let's imagine we are still interpreting...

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

Then we call this to execute the plan:

```scala
plan.Produce((tuple: Tuple) => print(tuple))
```

## Going to the CodeGen world

```scala
CodeGenPlan ::= CodeGenTableScanPlan(tableName: TableName)

              | CodeGenFilterPlan(child: CodeGenPlan,
                                  codeGenPred: TupleName => ExprCode)

              | CodeGenJoinPlan(left: CodeGenPlan, right: CodeGenPlan,
                                codeGenCombine: (TupleName, TupleName) => ExprCode)
```

```scala
def TableScanPlan::CodeGenProduce(codeGenOnResult: TupleName => ()) {
  print(
    """
    foreach tuple_1 in ${this.tableName} {
      ${codeGenOnResult("tuple_1")}
    }
    """
  )
}
```

```scala
def FilterPlan::CodeGenProduce(codeGenOnResult: TupleName => ()) {
  this.child.CodeGenProduce((tupleName : TupleName) => {
    print(
    """
      if (${this.codeGenPred(tupleName)}) {
        ${codeGenOnResult(tupleName)}
      }
    """
    )
  })
}
```

```scala
plan = new CodeGenFilterPlan(
         child: new CodeGenTableScanPlan("table_1"),
         codeGenPred: (tupleName: TupleName) => "${tupleName} < 1"
       )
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
foreach tuple_1 in table_1 {
  if (tuple_1.key < 1) {
    print(tuple_1)
  }
}
```