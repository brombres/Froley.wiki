Base class `Visitor` uses a sophisticated multi-tiered double dispatch system (polymorphic parameter-based method selection). By default an extended `Visitor` will visit each node in an AST, rebuilding the AST by reassigning each child to be the node resulting from visiting the child. The rebuilt AST will be the same unless you overload various node handlers to return different nodes - for example, you may define the `on()` for a general `Access` node to return a resolved `GetVar` node instead.

Here is the standard per-node call sequence for a standard `Visitor`. By default each handler invokes calls to the indented handlers underneath - `on()` invokes `on_visit_content()` by default while `on_visit_content()` invokes `on_visit_node()` and then `on_visit_children()`.

    on(cmd:CmdType)->Cmd
      on_visit_content(cmd:CmdType)
        on_visit_node(cmd:CmdType)
        on_visit_children(cmd:CmdType)

Due to the double dispatch system, the visitor methods you *call* are not the same as the methods you *overload* to change behavior. The table below shows the mapping.

Method Call                  | Overloadable Handler
-----------------------------|----------------------
visit(Cmd)-&gt;Cmd           | on(CmdType)-&gt;Cmd
visit\_content(Cmd)-&gt;Cmd  | on\_visit(CmdType)
visit\_node(Cmd)-&gt;Cmd     | on\_visit\_node(CmdType)
visit\_children(Cmd)-&gt;Cmd | on\_visit\_children(CmdType)

Note that all the *visit* methods return values while only one of the *on* handlers returns a value. `visit()` returns the result of `on()` while the other *visit* methods return their argument, unmodified, for chaining purposes.

Here is a table describing the overloadable handlers in more detail.

Visit Callback               | Description
-----------------------------|----------------------
on(CmdType)-&gt;Cmd          | Overload this to return a different Cmd node to replace the given subtree.
on\_visit(CmdType)           | Overload this to handle the order in which the node content (properties and children) is visited. By default invokes `on_visit_node()` and then `on_visit_children()`.
on\_visit\_node(CmdType)     | Overload/overide this to define non-child-node properties are visited for a given node type.
on\_visit\_children(CmdType) | Overload/overide this to define how child nodes are visited for a given node type.

In extended `Visitor` classes you only need to overload the node types you want to add custom logic to.

