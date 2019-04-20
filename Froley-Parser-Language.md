# Overview
The `[parser]` section of a `.froley` file contains parser source code written in *Froley Parser Language*. *FPL* is a domain-specific high-level language. It is imperative-procedural but some of its control structures give it an appearance similar to a rule-based language.

A parser program is comprised of any number of methods. Many of them are parsing entry points. Typical examples include `statements` and `expression` (meaning *parse statements* and *parse expression*). A developer can call any method via an FPL VM (`vm.call("method_name")`) and it will return either an AST "Cmd" node or null - or throw an exception.

An FPL program does not "pass around" Cmd nodes as arguments and return values. Instead, new Cmds are implicitly added to an internal queue. When a new Cmd is created it may remove some number of subtree Cmds from the tail of the queue and store them as child Cmds.


# Command Reference
TODO
