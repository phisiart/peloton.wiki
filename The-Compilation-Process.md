(in construction)

1. Have a plan:

    ```scala
    val plan : planner::AbstractPlan = ...
    ```

1. Have a stats collector and start a transaction.
    ```scala
    val txn = BeginTransaction()
    val stats : CompileStats = ...
    ```

1. Have a compiler:

    ```scala
    val compiler : codegen::QueryCompiler = ...
    ```

1. Compile the plan:

    ```scala
    auto compiled_plan = compiler.Compile(plan, consumer, stats)
    ```

1. Execute the plan:

    ```scala
    compiled_plan.Execute(txn, consumer_state)
    ```

1. Commit the txn:

    ```scala
    CommitTransaction(txn)
    ```

```
ItemPointer {
  block  : oid_t,
  offset : oid_t
}

void PerformDelete(Transaction *current_txn,
                   const ItemPointer &old_location,
                   const ItemPointer &new_location);

std::shared_ptr<storage::TileGroup> Manager::GetTileGroup(item_pointer.block);

ItemPointer location(tile_group->GetTileGroupId(), tuple_id);
```