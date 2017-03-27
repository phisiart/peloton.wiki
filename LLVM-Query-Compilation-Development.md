## Environment Setup

- Install Ubuntu 16.04 LTS (we have tested 14.04 and LLVM installation failed).
- Run `script/installation/packages.sh`.
- Install CLion.
- Open project in CLion, and you should have compilation succeeding.

## Caching

Caching is re-compilation avoidance. We store previously compiled queries in a { plan -> code } map.

The key of achieving this is implement equality comparison for plans (in order to set up the map).

I have looked over all the supported `AbstractExpression`s and `Plan`s. There is no mysterious field whose comparison requires deep understanding of Peloton.

See [https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/supported-physical-plans.md](https://github.com/phisiart/peloton-p3/blob/p3/src/codegen/supported-physical-plans.md).

## Parameterization

Parameterization means leaving `ConstantValueExpression`s as parameters.

For example, the plan tree of a query like `SELECT * FROM some_table WHERE some_field = 1` will have a node `ConstantValueExpression` with value `1`.

Instead of compiling this query into `some_function(some_args)`, we change the query into `SELECT * FROM some_table WHERE some_field = <arg0>`, and compile it into `some_function(some_args, arg0)`.

When executing, we pass in the parameter `arg0 = 1`.

Now, when we have another query like `SELECT * FROM some_table WHERE some_field = 2`, we can reuse the compiled code of the previous query, and pass in a different parameter when executing it.

It turns out that the generated query function takes in **only one argument**, which is a `RuntimeState`. You can set the structure of the `RuntimeState` during codegen.

When executing a (compiled) query, you will prepare a `RuntimeState` and pass it in.

There are functions that can codegen **load** code from a `RuntimeState`, but there aren't functions that can codegen **store** code into a `RuntimeState`.

Luckily, there is another feature called `CompactStorage`, and you can store and load values.

So the plan of attack is:

- Add a field in the `RuntimeState` which is a pointer to a `CompactStorage` (doable).
- Generate code in the query `init` function that stores parameters into that `CompactStorage`.
- Modify codegen for `ConstantValueExpression` from generating constant values into loading parameters from that `CompactStorage`.