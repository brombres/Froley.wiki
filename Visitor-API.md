Froley generates and updates two different "Visitor" base classes that can be used to analyze and/or rebuild an AST: `Visitor` and `InspectionVisitor`.

Both Visitor classes use a sophisticated multi-tiered double dispatch system that allows calls to be initiated on base class `Cmd` references while ensuring that the calls are dispatched to the appropriate extended-class overloads.

# `Visitor`

Base class `Visitor` is a "rebuilding" Visitor. By default it will visit each node in an AST, rebuilding the AST by reassigning each child to be the node resulting from visiting the child. The rebuilt AST will be the same unless you overload various node handlers to return different nodes - for example, you may define the `on()` for a general `Access` node to return a resolved `GetVar` node instead.

Here is the standard per-node call sequence for a standard `Visitor`. By default each handler invokes calls to the indented handlers underneath - for example, the default implementation of `on()` invokes `on_visit_content()` and then `on_validate()`.

    on(cmd:CmdType)->Cmd
      on_visit_content(cmd:CmdType)
        on_visit_children(cmd:CmdType)
      on_validate(cmd:CmdType)->Cmd

Due to the double dispatch system, the visitor methods you *call* are not the same as the methods you *overload* to change behavior. The table below shows the mapping.

Method Call                  | Overloadable Handler
-----------------------------|----------------------
visit(Cmd)-&gt;Cmd           | on(CmdType)-&gt;Cmd
visit\_content(Cmd)-&gt;Cmd  | on\_visit(CmdType)
visit\_children(Cmd)-&gt;Cmd | on\_visit\_children(CmdType)
validate(Cmd)-&gt;Cmd        | on\_validate(CmdType)

Note that all the *visit* methods return values while only the first and last of the *on* handlers return a value. `visit()` returns the result of `on()`, which returns the result of `on_validate()`, while the other *visit* methods return their argument, unmodified, for chaining purposes.

Here is a table describing the overloadable handlers in more detail.

Visit Callback                | Description
------------------------------|----------------------
on(CmdType)-&gt;Cmd           | Overload this to return a different Cmd node to replace the given subtree and/or to have total control over how the given node is visited.
on\_visit(CmdType)            | Overload this to handle visiting the node without needing a return value. By default it simply invokes `on_visit_children()`.
on\_visit\_children(CmdType)  | Overload/overide this to define how child nodes are visited for a given node type.
on\_validate(CmdType)-&gt;Cmd | Overload/overide this to convert a node to another type after all the standard calls have been made.

In extended `Visitor` classes you only need to overload the node types you want to add custom logic to.

# `InspectionVisitor`

Base class `InspectionVisitor<<$ReturnType>>` is designed to analyze an AST without necessarily modifying the structure. It allows custom data to be passed back from `visit()` calls and AST traversal terminates early with a non-zero (non-null, non-false) return value.

The API is simpler than that of `Visitor`. Traversal logic is fully contained in the default `on()` handlers, with each default `on(CmdType)` calling `on_enter(CmdType)` as that node is visited.

    on(cmd:CmdType)->$ReturnType
      on_enter(cmd:CmdType)

Due to the double dispatch system, the visitor methods you *call* are not the same as the methods you override or overload to change behavior. The table below shows the mapping.

Method Call                  | Overridable/Overloadable Handler
-----------------------------|---------------------------------
visit(Cmd)-&gt;$ReturnType   | on(CmdType)-&gt;$ReturnType
enter(Cmd)                   | on\_enter(CmdType)

Here are two common InspectionVisitor patterns:

1. Search for something specific, then return the result immediately. In this case extend `InspectionVisitor<<$ResultType>>`, then override `on()` methods and return true/non-null/non-zero when you find what you're looking for. For example, to check and see if a node subtree contains a `Return` node:

        ...
        if (ContainsReturn.visit(cmd)) ...
        ...
        class ContainsReturn : InspectionVisitor<<Logical>> [singleton]
          METHODS
            method on( cmd:Return )->Logical
              return true
        endClass

2. Visit every node without stopping early. In this case extend `InspectionVisitor` and overload `on_enter()` methods that you're interested in performing analysis on. For example, to build a table of all unique literal strings in an AST:

        local collector = StringCollector()
        @trace collector.unique_strings
        ...
        class StringCollector : InspectionVisitor
          PROPERTIES
            unique_strings = Set<<String>>()

          METHODS
            method on_enter( cmd:LiteralString )
              unique_strings.add( cmd )
        endClass

          