
# Overview
The `[parser]` section of a `.froley` file contains parser source code written in *Froley Parser Language*. *FPL* is a domain-specific high-level language. It is imperative-procedural but some of its control structures give it an appearance similar to a rule-based language.

A parser program comprises any number of *parse rules* AKA methods. Typical examples include `statements` and `expression` (meaning *parse statements* and *parse expression*). A developer can call any method via an FPL VM (`vm.call("method_name")`) and it will either return an AST "Cmd" object, return null, or throw an exception.

An FPL program does not "pass around" cmds as arguments and return values. Instead, new cmds are implicitly added to an internal queue. When a new cmd is created it may remove some number of subtree cmds from the tail of the queue and store them as child cmds before adding itself to the queue.


# Parse Rules

    - top_level_parse_rule [ : *ParseRuleType*]
      # code...

    + nested_parse_rule [ : *ParseRuleType*]
      # code...

Nested rules are automatically linked under the previously defined rule and are automatically called as necessary.

# Parse Rule Types
*Parse Rule Type* declarations determine certain automatic calls made during the method as well as the behavior of the `on...->` (*on-produce*) operator. On-produce acts on a token, already-parsed commands, and nested rules to produce a new command.

Parse rule types other than generic ParseRule require a nested rule for the on-produce operator to work. A parse rule automatically returns if an on-produce is matched. If control reaches the bottom of a parse rule without exiting due to an on-produce or `return`, then a nested parse rule is automatically called if it exists or else the method returns. Every parse rule can contain arbitrary commands in addition to on-produce statements.

Rule Type                       | Example On-Produce    | Example Input      | Example Result
--------------------------------|-----------------------|--------------------|-----------------------------
(none)                          |(Same as ParseRule)    |(Same as ParseRule) |(Same as ParseRule)
ParseRule                       |on "true" -> True      |true                |True(t)
PreUnaryParseRule               |on "-" -> Negate       |-5                  |Negate(t,Integer(nested_rule_t2))
PostUnaryParseRule              |on "!" -> Factorial    |-5!                 |Factorial(t,Negate(t2,Integer(t3)))
BinaryParseRule                 |on "+" -> Add          |3 + 4 + 5           |Add( t, Add(t2,Integer(t3),Integer(t4)), Integer(t5) )
RightAssociativeBinaryParseRule |on "=" -> Assign       |a = b = c           |Assign( t, Access(t2), Assign(t3,Access(t4),Access(t5)) )

## Statements

Statement                             | Description
--------------------------------------|--------------------------------------------------------------------
*identifier*                          | If *identifier* is the name of a rule method, calls that rule. If the name of a variable, reads that variable. Otherwise creates a new command cmd type and object of that name.
beginList<br>...<br>createList/produceList | Any cmds generated between `beginList` and `createList [ListType]` or `produceList [ListType]` are added to a corresponding CmdList or extended CmdList of the specified extended type.
create CmdType                       | Creates a cmd of the specified CmdType and puts it on the command queue. CmdType does not need to be declared elsewhere.
create CmdType(property=t.content:Type)| Creates a cmd of the specified CmdType and puts it on the command queue. The command has a property `property` of type `Type` which is initialized by `t.content->Type`. For example: `value=t.content:String` or `value=t.content:Real64`.
create CmdType(alpha,beta)            | (For example) the command pulls two cmds off the command queue and stores them in properties named `alpha` and `beta`. This can be mixed with the `value=t.content:Type` syntax above.
create CmdType(name=Identifier.value:String)     | (For example) the command pulls a cmd off the command queue, reinterprets it as type `Identifier`, retrieves its `value` property, and stores it in String property called `name`. This arg style can be mixed with the above two styles.
createList                            | Creates a CmdList out of collected Cmd nodes. See `beginList`, above.
createList *ListType*                 | Creates a *ListType* which extends CmdList. See `beginList`, above.
createNull                            | Adds a null cmd to the command queue.
discardList                           | Discards the current list being collected and returns from the current rule.
discardPosition                       | See `savePosition`, below.
if (*condition*) ...<br/>elseIf (*condition*) ...<br/>else ... | Single line `if` statement; separate multiple commands with `;`.
if (*condition*)<br/>&nbsp;&nbsp;...<br/>elseIf (*condition*)<br/>&nbsp;...<br/>else<br/>&nbsp;&nbsp;...<br/>endIf | Multi-line line `if` statement.
mustConsume("symbol")                 | Consumes a token of the specified type or else throws an error.
mustConsume(@"*content*")             | Like the preceding `mustConsume` but operates on string content rather than token type.
noAction                              | Does nothing. Useful as a placeholder single command for `if` & `while`.
on "token-symbol" -> CmdType          | A tokenizer [token definition](.froley-Files#Token-Definitions) must define "token-symbol" and the tokenizer must produce it. CmdType declares a new cmd type and Froley generates source code for it. The CmdType definition automatically has a reference token `t`, which is the token that was consumed by `on "token-symbol"`, and child cmd properties corresponding to the Parse Rule Type. For example, a new cmd created in a BinaryParseRule on-produce will have properties `left` and `right` (inherited from class `Binary`) that are assigned the appropriate left and right cmds.
on "token-symbol" -> CmdType(value=t.content:Int32)  | Creates a new CmdType with an Int32 property named `value` whose value is initialized to `t.content->Int32`. The same principle can be used for String and Real64 values, etc. Use Rogue type names (Int32, String, Real64) in .froley source and the output language generator will translate them to the appropriate type for the target language.
on TOKEN_TYPE_NAME -> CmdType(...)    | On-produce can use a token type name instead of a symbol.
on 'c' -> CmdType(...)    | On-produce can use a single-quoted single character as the symbol name.
on "symbol": ...          | If the specified token is consumed it is set to be the reference token `t` for the next cmd and then arbitrary single-line commands are executed.
on "symbol"<br>&nbsp;&nbsp;...<br>elseOn "sym2"<br>&nbsp;&nbsp;...<br>else<br>&nbsp;&nbsp;...<br>endOn| Multi-line `on` control structure.
on "x", y, 'z': ...       | *On-commands* syntax. Non-quoted identifiers are considered parse rules to execute. Quoted identifiers are token types that must be consumed. Any number of identifiers may be used in this way. In this case equivalent to: `on "x": y; mustConsume('z'); ...`. Note: the parser only checks for the presence of the first symbol to begin executing the other parse commands. Any statements except control structures can be used as the command sequence. Single line only.
on "x", y, 'z' -> CmdType(...) | *On-commands-produce* syntax. Similar to the above. In this case equivalent to: `on "x": y; mustConsume('z'); produce CmdType(...)`. Can only be used in a general ParseRule (not BinaryParseRule etc.). Note: the parser only checks for the presence of the first symbol to begin executing the other parse commands.
onPeek / elseOnPeek | Any `on` or `elseOn` can be `onPeek` or `elseOnPeek` instead. The *peek* variation sets the current token that will be used as the cmd's `t` but does not consume it from the input.
println "message"                     | Prints the given message to the console. Used for debugging.
println *expression*                  | Prints the result of the given numerical expression.
produce CmdType(alpha,beta)           | Like `create CmdType...` but automatically returns from the current rule.
produceList                           | Like `createList` but automatically returns from the current rule.
produceList *ListType*                | Like `createList` but automatically returns from the current rule.
produceNull                           | Like `createNull` but automatically returns from the current rule.
restorePosition                       | See `savePosition`, below.
return                                | Returns from the given method. Does not affect the command stack. No value can be directly returned.
savePosition, restorePosition, discardPosition | Stackable token stream save points.
swap                                  | Swaps the most recent two cmds in the internal cmd queue.
syntaxError                           | Throws an "Unexpected <next-token>" syntax error.
syntaxError "*message*"               | Throws an error with the given message.
trace                                 | Prints out the current line number and various state information. Used for debugging.
var name = value                      | Creates a new variable `name` with the given Logical or Integer value. Variable has a global scope until the end of the method in which it's defined. Stacks.
variable = value                      | Reassigns an existing variable to hold a new value.
while (*condition*) ...               | Single line `while` loop; separate multiple commands with `;`.
while (*condition*)<br/>&nbsp;&nbsp;...<br/>endWhile | Multi-line `while` loop.

## Variables

## Expressions

Expression                            | Description
--------------------------------------|--------------------------------------------------------------------
(*expression*)                        | Parentheses specify order of operations.
*expression* and *expression*         | Logical AND.
*expression* or *expression*          | Logical OR.
*expression* == *expression*          | True or false. Relational operators: ==, !=, <, <=, >, >=
consume(*token-type*)                 | Attempts to read and discard a token with the given type ("symbol" or TYPE_NAME). Evaluates to *true* on success.
consume(@"*content*")                 | Like the preceding `consume` but operates on string content rather than token type.
false                                 | Equivalent to integer 0.
hasAnother                            | True if another token is waiting to be parsed.
*integer*                             | A literal integer.
nextHasAttribute(*attribute*)         | True if the next token has the given [attribute].
nextIs(*token-type*)                  | True if the next token is of a specified type. "symbols" and TYPE_NAMES are allowed.
nextIs(@"*content*")                  | True if the `content` of the next token matches the given literal string.
not *expression*                      | Inverts true/false.
true                                  | Equivalent to integer 1.
*variable-name*                       | Reads the integer value of the specified variable.

# Simple Parser Example
Here is the parser from `Demos/Simple/Parser.froley`. It parses basic expressions.

    [parser]
    - expression

    + assign : RightAssociativeBinaryParseRule
      on "=" -> Assign

    + add_subtract : BinaryParseRule
      on "+" -> Add
      on "-" -> Subtract

    + multiply_divide : BinaryParseRule
      on "*" -> Multiply
      on "/" -> Divide

    + power : BinaryParseRule
      on "^" -> Power

    + pre_unary : PreUnaryParseRule
      on "-" -> Negate

    + term
      on IDENTIFIER -> Access( name=t.content:String )
      on INTEGER    -> LiteralInt32( value=t.content:Int32 )
      on '(', expression, ')': return
      syntaxError

