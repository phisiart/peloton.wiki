The definition is [here](https://github.com/phisiart/peloton-p3/blob/p3/src/include/planner/delete_plan.h).

The implementation is [here](https://github.com/phisiart/peloton-p3/blob/p3/src/planner/delete_plan.cpp).

```scala
Plan ::= ...
       | DeletePlan(table     : storage::DataTable,
                    predicate : AbstractExpression,
                    truncate  : Bool,
                    children  : [AbstractPlan])
```

## Constraints
- There is one child in each `DeletePlan`:
  ```scala
  DeletePlan.children.size == 1
  ```
- Which is definitely a scan:
  ```scala
  DeletePlan.children[0] is AbstractScan
  ```
- Which is inserted after creating the `DeletePlan`, see [here](https://github.com/phisiart/peloton-p3/blob/p3/src/optimizer/simple_optimizer.cpp#L565) and [here](https://github.com/phisiart/peloton-p3/blob/p3/src/optimizer/simple_optimizer.cpp#L585)

- The `predicate` in the `DeletePlan` is useless, because it is copied into the scan.