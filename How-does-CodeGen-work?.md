## Let's imagine we are still interpreting...

In order to understand paradigm used in code generation, let's first introduce them in the context of an interpreted executor.

Let's consider a simple example.

Suppose we have a table, and each tuple has at least a `key` attribute. We want to print all tuples with `key < 100`.

The first thing is to construct a "plan". Let's assume that in our system, we have the following kinds of plans:

```scala
Plan ::= TableScan(table : Table)      // Return all tuples in a table.
         
         
       | Filter(child : Plan,          // Filter the tuples returned by the child with a predicate.
                pred  : Tuple => Bool)

       | ...                           // Some other plans are ignored here.
```

Then we can create a plan like this:

```scala
plan = new Filter(
    child : new TableScan(some_table),
    pred  : (tuple: Tuple) => { tuple.key < 100 }
)
```

Now how do we design our execution paradigm?

Instead of the "iterator" model, let's define a `ForEach(onResult : Tuple => ())` function for each kind of plan.

`ForEach()` iterates over all the tuples a plan should output, and calls `onResult` once for each of those tuples.

- For `TableScan`:

    ```scala
    class TableScan : Plan {
        table : Table

        def ForEach(onResult : Tuple => ()) = {
            for tuple in this.table {
                onResult(tuple)
            }
        }
    }
    ```

- For `Filter`:

    ```scala
    class Filter : Plan {
        child : Plan
        pred  : Tuple => Bool

        def ForEach(onResult : Tuple => ()) = {
            this.child.ForEach((tuple : Tuple) => {
                if this.pred(tuple) {
                    onResult(tuple)
                }
            })
        }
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
class Join : Plan {
    left    : Plan
    right   : Plan
    combine : (Tuple, Tuple) => Tuple

    def ForEach(onResult: Tuple => ()) = {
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
}
```

## Going to the CodeGen world

Now let's dive into the code generation world. Suppose we still have the same goal: print out all tuples with `key < 100`, but this time we want to "compile" the plan into code like this:

```scala
for tuple_1 in table_1 {
    if (tuple_1.key < 100) {
        print(tuple_1)
    }
}
```

It turns out our `ForEach` model fits this goal very well!

Now let's try code generation. First let's assume that we are generating code as a string:

```scala
type TableName = String
type TupleName = String
type Code      = String
```

We still have the two kinds of plans, but this time the fields are all for code generation.

```scala
Plan ::= TableScan(table_name : TableName)

       | Filter(child : Plan,
                pred  : TupleName => Code)
```

Now we can construct a plan like this:

```scala
plan = new FilterPlan(
    child : new ScanPlan("table_1"),
    pred  : (tuple_name: TupleName) => "${tuple_name} < 100"
)
```

Then we want to generate code by doing this:

```scala
code := plan.ForEach((tuple_name: TupleName) => {
    """
    print(${tuple_name})
    """
})
```

... and get the following code output:

```scala
for tuple_1 in table_1 {
    if (tuple_1.key < 100) {
        print(tuple_1)
    }
}
```

- For `TableScan`

    ```scala
    class TableScan : Plan {
        table_name : TableName

        def ForEach(onResult : TupleName => Code) : Code = {
            tuple_name := utils.NewTempTupleName()
            // tuple_name := "tuple_1"

            """
            for ${tuple_name} in ${this.table_name} {
                ${onResult(tuple_name)}
            }
            """
        }
    }
    ```

- For `Filter`
    ```scala
    class Filter : Plan {
        child : Plan
        pred  : TupleName => Code

        def ForEach(onResult : TupleName => Code) {
            this.child.ForEach((tuple_name : TupleName) => {
                """
                if (${this.pred(tuple_name)}) {
                    ${onResult(tuple_name)}
                }
                """
            })
        }
    }
    ```
