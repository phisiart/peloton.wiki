## Environment Setup

- Install Ubuntu 16.04 LTS (we have tested 14.04 and LLVM installation failed).
- Run `script/installation/packages.sh`.
- Install CLion.
- Open the project in CLion, and you should have compilation succeeding.

## Caching

Caching achieves re-compilation avoidance. We store previously compiled queries in a { plan -> code } map.

... or { SQL text -> code } (but then we can't do parameterization) or { SQLStatement -> code } (about the same workload as { plan -> code }).

The key of achieving this is implement equality comparison for plans (in order to set up the map).

I have looked over all the supported `AbstractExpression`s and `AbstractPlan`s. There is no mysterious field whose comparison requires deep understanding of Peloton.

See [https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/supported-physical-plans.md](https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/supported-physical-plans.md).

The cache could be a singleton.

## Parameterization

### High-level idea

For example, the plan tree ([`planner::AbstractPlan`](https://github.com/phisiart/peloton-p3/blob/p3/src/include/planner/abstract_plan.h)
) of a query like `SELECT * FROM some_table WHERE some_field = 1` will have a node somewhere with the type [ConstantValueExpression](https://github.com/phisiart/peloton-p3/blob/p3/src/include/expression/constant_value_expression.h) with value `1`.

Instead of compiling this query into `some_function(some_args)`, we think of this query as `SELECT * FROM some_table WHERE some_field = <arg0>`, and compile it into `some_function(some_args, arg0)`.

When executing, we pass in the parameter `arg0 = 1`.

Now, when we have another query like `SELECT * FROM some_table WHERE some_field = 2`, we can reuse the compiled code of the previous query, and pass in a different parameter when executing it.

### More Specifically

It turns out that the generated query function takes in **only one argument**, which is a [`RuntimeState`](https://github.com/phisiart/peloton-p3/blob/p3/src/include/codegen/runtime_state.h). You can set the structure (what fields of what types should be in it) of the `RuntimeState` during codegen.

When executing a (compiled) query, we prepare that single argument [here](https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/query.cpp) and pass it in.

There are functionalities to generate code for [**loading fields** from a `RuntimeState`](https://github.com/phisiart/peloton-p3/blob/p3/src/include/codegen/runtime_state.h).

~~However, it is relatively hard to **store fields** into a `RuntimeState` (because the structure varies from query to query).~~

~~Luckily, there is another class called [`CompactStorage`](https://github.com/phisiart/peloton-p3/blob/p3/src/include/codegen/compact_storage.h), and we can generate code to~~
- ~~setup the structure of it;~~
- ~~store values into it;~~
- ~~load values from it.~~

We should add fields to the `RuntimeState` [here](https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/compilation_context.cpp#L23).

### The Plan of Attack

During codegen:
- ~~For every query, add a field in the `RuntimeState` which is a pointer to a `CompactStorage`.~~
- ~~Traverse the `planner::Plan` once to get all parameters, this will let you setup the structure of the `CompactStorage`.~~
- ~~Generate code in the query's `init` function to store parameters into that `CompactStorage`.~~
- ~~Generate code in the query's `plan` function so that at the beginning it loads all fields of that `CompactStorage`. You will then get a bunch of `codegen::Value`'s.~~
- ~~Modify [codegen for `ConstantValueExpression`](https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/constant_translator.cpp) from generating constant values directly into returning the corresponding loaded `codegen::Value`.~~

- Traverse the `planner::Plan` once to get all parameters, and register these in the `RuntimeState`.
- Modify [codegen for `ConstantValueExpression`](https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/constant_translator.cpp) from generating constant values directly into loading parameters from the `RuntimeState`.

During execution:
- ~Allocate memory for that `CompactStorage`.~
- ~Prepare the `RuntimeState` so that it has a pointer to that `CompactStorage`.~
- Prepare the `RuntimeState` so that it contains the parameters in the correct format.
- Done!

## Delete Query
Will think about it ...