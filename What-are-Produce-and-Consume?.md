## Let's imagine we are still interpreting...

In order to understand the `Produce` and `Consume` functions, let's first introduce them in the context of an interpreted executor.

Let's consider a simple example.

Suppose we have a table, and each tuple has at least a `key` attribute. We want to print all tuples with `key < 100`.

The first thing is to construct a "plan". Let's assume that in our system, we have the following kinds of plans:

```scala
Plan ::= TableScanPlan(table: Table)     // Return all tuples in a table.

       | FilterPlan(child: Plan,         // Filter the tuples returned by the child with a predicate.
                    pred: Tuple => Bool)

       | ...                             // Some other plans are ignored here.
```

Then we can create a plan like this:

```scala
plan = new FilterPlan(
    new TableScanPlan(some_table),        // child
    (tuple: Tuple) => { tuple.key < 100 } // pred
)
```

Now how do we design our execution paradigm?

Instead of the "iterator" model, let's define a `ForEach(onResult: Tuple => ())` function for each kind of plan.

Inside `ForEach()`, for each tuple, the `onResult` callback function gets called once.

- For `TableScanPlan`:

    ```scala
    def TableScanPlan::ForEach(onResult: Tuple => ()) = {
      for tuple in this.table {
        onResult(tuple)
      }
    }
    ```

- For `FilterPlan`:
    ```scala
    def FilterPlan::ForEach(onResult: Tuple => ()) = {
      this.child.ForEach((tuple: Tuple) => {
        if this.pred(tuple) {
          onResult(tuple)
        }
      })
    }
    ```

Then we call this to execute the plan:

```scala
plan.ForEach((tuple: Tuple) => print(tuple))
```

There we go! We have completed our execution.

## Appendix - The (Hash-) Join Plan

```scala
Plan ::= ...
       | JoinPlan(left: Plan,
                  right: Plan,
                  combine: (Tuple, Tuple) => Tuple)
```

```scala
def JoinPlan::ForEach(onResult: Tuple => ()) = {
  hash_table = new HashTable

  this.left.ForEach((left_tuple: Tuple) => {
    hash_table.Insert(left_tuple.key, left_tuple)
  })

  this.right.ForEach((right_tuple: Tuple) => {
    if hash_table.HasKey(right_tuple.key) {
      left_tuple = hash_table.Retrieve(right_tuple.key)

      onResult(this.combine(left_tuple, right_tuple))
    }
  })
}
```

## Going to the CodeGen world

```scala
type TableName = String
type TupleName = String
type Code      = String
```

```scala
Plan ::= TableScanPlan(tableName: TableName)

       | FilterPlan(child:Plan,
                    pred: TupleName => Code)
```

```scala
def TableScanPlan::ForEach(onResult: TupleName => Code) = {
  tuple_name = utils.NewTempTupleName() // Assume tuple_name == "tuple_1"

  """
  for ${tuple_name} in ${this.table_name} {
    ${onResult(tuple_name)}
  }
  """
}
```

```scala
def FilterPlan::ForEach(onResult: TupleName => Code) {
  this.child.ForEach((tuple_name : TupleName) => {
    """
    if (${this.pred(tuple_name)}) {
      ${onResult(tuple_name)}
    }
    """
  })
}
```

```scala
plan = new FilterPlan(
         child: ScanPlan("table_1"),
         pred:  (tuple_name: TupleName) => "${tuple_name} < 1"
       )
```

```scala
plan.ForEach((tuple_name: TupleName) => {
  """
  print(${tuple_name})
  """
})
```

Then our plan will generate the following code:

```scala
for tuple_1 in table_1 {
  if (tuple_1.key < 1) {
    print(tuple_1)
  }
}
```

```scala
Plan ::= ...
       | JoinPlan(left:    Plan,
                  right:   Plan,
                  combine: (TupleName, TupleName) => Code)
```