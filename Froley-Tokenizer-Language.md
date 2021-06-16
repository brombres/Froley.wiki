# Overview
The `[tokenizer]` section of a `.froley` file contains tokenizer source code written in *Froley Tokenizer Language*. *FTL* is a domain-specific language that can be thought of as a mid-level hybrid of assembly and high-level language.

A tokenizer VM will repeatedly re-run the FTL program to obtain each next token until the program either signals that no further tokens are available or generates an error. The program begins at the first command by default.

Tokens have an integer `type` and a `content` String which is null unless the `[content]` attribute is set on the token type.

# Command Reference
While many of the FTL commands are written in a high-level, general style, only the specific variations listed here may be used. This is due to the limited and speed-optimized bytecode instruction set. For example, `ch = read` is a valid command but `@x = read` is not.

Note: while angle brackets are necessary to define labels, in the following commands they are not used literally and instead they are used to indicate placeholders for actual values.

## Registers

FTL operations use and affect a handful of predefined variables called *registers*.

Register | Data Type    | Usage    | Description
---------|--------------|----------|-----------------------------
ch       |Int32         | Direct   | The workhorse register that reads and evaluates character codes.
buffer   |StringBuilder | Direct   | Builds a string of characters to be tokenized or shown as an error message.
result   |Int32         | Mixed    | Stores the result of various operations.
stack    |Int32[]       | Implicit | Used as both call stack and data stack.
ip       |Int32         | Implicit | Instruction Pointer - address of next instruction.
start_ip |Int32         | Implicit | The IP of the current Start Label.

## Variables
Arbitrary Int32 variables can be accessed with the syntax `@varname`. They are implicitly created as they are used and they are initialized to zero. They have global scope. Under the hood variables become indices into an `Int32[]` lookup table. Variables maintain their value across calls into the tokenizer; they are only reset to zero when a new file is opened. The operations that can be performed on variables are shown in the tables below on the entries with `@varname`.

## Labels
Standard "local" *labels* are defined with a leading plus sign: `+ label`. They can be used as a subroutine call or a `goto` target.

Global *start labels* are defined with a leading minus sign: `- label`. They act like regular labels and can also be used as entry points into the tokenizer program, which can effectively be used to put the tokenizer into different *modes* or states. The active start label can be dynamically changed, either externally in the VM or internally using the `mode` command.

As a mnemonic to help keep them straight, start labels (`- label`) are entry points that "start from nothing" and local labels designate subroutines that "add on" to provide additional helper functionality.


## Statements

Statement                             | Description
--------------------------------------|--------------------------------------------------------------------
\- *label-name*                       | Define a global start label that can dynamically become the program start point via `mode`.
\+ *label-name*                       | Define a local label that can be internally called by name or jumped to with `goto`.
*label-name*                          | Call subroutine at the specified label. Can be used as either a statement or an expression.
ch = *integer*                        | Set `ch` to the given integer value.
ch = @*varname*                       | Set `ch` to the value of variable `varname`.
ch = peek                             | Sets ch to be the next input character without removing it.
ch = peek(*lookahead*)                | Peek any number of characters ahead, where a lookahead of 0 is the next available character.
ch = peek(@*varname*)                 | Peek `varname` number of characters ahead.
ch = read                             | Read the next character of input.
clear buffer                          | Clear `buffer`.
collect "*string*"                    | Add the specified string to `buffer`.
collect *character*                   | Add the specified character to `buffer`.
collect ch                            | Add the character code `ch` to `buffer`.
custom  "operation-name"              | Calls an overloadable method in the generated framework to perform a custom operation.
create *TYPE_NAME*                    | Create a new token and continue execution. In most cases `produce` should be used instead to automatically restart the tokenizer from the top. If the token type has attribute [content] then `buffer->String` is assigned as the token `content`.
discard                               | Alias for `restart` - discards (clears) `buffer` and restarts the program from the current start label.
goto *label_name*                     | Jump to label.
halt                                  | Tokenization complete.
if (*condition*) ...<br/>elseIf (*condition*) ...<br/>else ... | Single line `if` statement; separate multiple commands with `;`.
if (*condition*)<br/>&nbsp;&nbsp;...<br/>elseIf (*condition*)<br/>&nbsp;...<br/>else<br/>&nbsp;&nbsp;...<br/>endIf | Multi-line line `if` statement.
markSourcePosition                    | Record current source position for next token or error.
mustConsume(*character*)              | Throws an error if unable to consume the specified character.
mode *label_name*                     | Change start label.
noAction                              | Does nothing. Useful as a placeholder single command for `if` & `while`.
produce *TYPE_NAME*                   | Create a new token and restart program (use `create` to avoid restarting). If the token type has attribute [content] then `buffer->String` is assigned as the token `content`.
restart                               | Clears `buffer` and restarts program from current start label. To avoid clearing the buffer use `goto` instead.
restart *label_name*                  | Clears `buffer` and restarts program from specified start label.
result = *integer*                    | Set `result` to the given integer value.
result = ch                           | Set `result` to the value of `ch`.
result = @*varname*                   | Set `result` to the specified variable.
return                                | Return from subroutine.
syntaxError                           | Throws an "unexpected <next-character>" error.
syntaxError buffer                    | Throw an error using the text in `buffer` as the error message.
syntaxError "*message*"               | Throw an error using the specified string as the error message.
trace                                 | Prints debug info.
@*varname* += *integer*               | Adds the given integer to the specified variable.
@*varname* += @*varname*              | Adds the righthand variable to the lefthand variable.
@*varname* -= *integer*               | Subtract the given integer from the specified variable.
@*varname* -= @*varname*              | Subtracts the righthand variable from the lefthand variable.
@*varname* \*= *integer*              | Multiplies the lefthand variable by the righthand integer.
@*varname* /= *integer*               | Divides the lefthand variable by the righthand integer.
@*varname* = *integer*                | Set the specified variable to the given integer value.
@*varname* = ch                       | Set the specified variable to the value of `ch`.
which (buffer)<br/>&nbsp;&nbsp;produceAny [section]<br/>&nbsp;&nbsp;discardAny [section]<br/>&nbsp;&nbsp;case "*string*": ...<br/>&nbsp;&nbsp;case "*string*"<br/>&nbsp;&nbsp;&nbsp;&nbsp;...<br/>&nbsp;&nbsp;case ~"*string*": ...<br>&nbsp;&nbsp;others: ...<br/>endWhich | [Which-Buffer](#which-buffer).
which (input)<br/>&nbsp;&nbsp;produceAny [section]<br/>&nbsp;&nbsp;discardAny [section]<br/>&nbsp;&nbsp;case "*string*": ...<br/>&nbsp;&nbsp;case "*string*"<br/>&nbsp;&nbsp;&nbsp;&nbsp;...<br/>&nbsp;&nbsp;others: ...<br/>endWhich | [Which-Input](#which-input).
while (*condition*) ...               | Single line `while` loop; separate multiple commands with `;`.
while (*condition*)<br/>&nbsp;&nbsp;...<br/>endWhile | Multi-line `while` loop.

## Expressions
These expressions are used as conditions for `if` or `while`. At the source level they can be considered to evaluate to *true* or *false*. At the VM level an expression will set the `result` register and be followed by a corresponding JUMP_EQ (etc.) opcode.

Expression                            | Description
--------------------------------------|--------------------------------------------------------------------
*label-name*                          | Call subroutine at the specified label. When used in a conditional, a `result` of non-zero indicates *true*. Can also be used as a statement.
hasAnother                            | Evaluates to *true* if another input character is available.
consume(*character*)                  | Read and discard the specified character if possible; *true* on success.
consume(*string*)                     | Read and discard the specified string of characters if possible; *true* on success. No characters are removed if there is not a full match.
buffer == *string*                    | Compare `buffer` to an arbitrary string. Operator can be ==, !=, <, <=, >, or >=.
ch == *character-or-integer*          | Compare `ch` with a character such as `'A'` or an integer such as `65`; operator can be ==, !=, <, <=, >, or >=.
@*varname* == *character-or-integer*  | Compare a variable with a character such as `'A'` or an integer such as `65`; operator can be ==, !=, <, <=, >, or >=.
*operand* and *operand*               | Perform logical **and** on operands. May be chained. If `and` is used then `or` cannot be used.
*operand* or *operand*                | Perform logical **or** on operands. May be chained. If `or` is used then `and` cannot be used
*condition*                           | One or more subroutine calls or comparisons joined with either `and` or `or` but not both.
ch is 'a'..'z'                        | *True* if `ch` is within the given range (can be 'a'..'z', '0'..'9' etc.).
ch is not 'a'..'z'                    | *True* if `ch` is outside the given range (can be 'a'..'z', '0'..'9' etc.).
nextIs(*character*)                   | *True* if the next character is the specified character.
nextIs(*low* .. *high*)               | *True* if the next character fallse within the specified range.

## Which-Input

The `which (input)` control structure contains any number of `case "<string>"` statements. It finds the literal string with the **longest match** that can be read from the input, then executes the commands in that `case`. If no cases match then the `others` block is executed.

    which (input)
      case "+":  produce SYMBOL_PLUS
      case "++": produce SYMBOL_PLUS_PLUS
      others: ...
    endWhich

Along with `case` and `others`, a `which` may contain commands `produceAny [section]` and `discardAny [section]`, which are shorthand for producing or discarding each token type defined in the given section.

For example, given the following `[symbols]` section:

    [symbols]
    SYMBOL_PLUS      +
    SYMBOL_PLUS_PLUS ++

The following *which-input* is equivalent to the one above:

    which (input)
      produceAny [symbols]
      others: ...
    endWhich

## Which-Buffer

`which (buffer)` is very similar to `which (input)` with three differences:

1. The input comes from the characters already collected in `buffer`
2. Only complete matches are allowed, where the `case` string completely matches the content of `buffer`.
3. A `case ~"..."` variation is available that performs a case-insensitive match.

# Simple Tokenizer Example
Here is the tokenizer from `Demos/Simple/Simple.froley`. It tokenizes identifiers, integers, and the set of symbols `()=+-*/^`.

    [whitespace]
    SPACE ' '
    TAB   '\t'
    EOL   '\n'
    CR    '\r'
    
    [tokens]
    IDENTIFIER identifier [content]
    INTEGER    integer    [content]
    
    [keywords]
    
    [symbols]
    SYMBOL_ASTERISK             *
    SYMBOL_CARET                ^
    SYMBOL_CLOSE_PAREN          )
    SYMBOL_EQUALS               =
    SYMBOL_MINUS                -
    SYMBOL_OPEN_PAREN           (
    SYMBOL_PLUS                 +
    SYMBOL_SLASH                /
    
    [tokenizer]
    - tokenize
      which (input)
        discardAny [whitespace]
      endWhich
    
    + whitespace_consumed
      markSourcePosition
      if (not hasAnother) halt
    
      scan_identifier
    
      which (input)
        produceAny [symbols]
        case '#'
          # Single-line comment
          ch = read
          while (ch != '\n') ch = read
          discard
        others
          ch = peek
          if (ch is '0'..'9')
            scan_integer
            produce INTEGER
          endIf
      endWhich
    
      syntaxError
    
    + scan_identifier
      ch = peek
      if (ch is 'a'..'z' or ch is 'A'..'Z' or ch == '_')
        clear buffer
        while (ch is 'a'..'z' or ch is 'A'..'Z' or ch is '0'..'9' or ch == '_')
          ch = read
          collect ch
          ch = peek
        endWhile
    
        which (buffer)
          produceAny [keywords]
          others: produce IDENTIFIER
        endWhich
      endIf
      return
    
    + scan_integer
      while (ch is '0'..'9' or ch == '_')
        ch = read
        if (ch != '_') collect ch
        if (not hasAnother) return
        ch = peek
      endWhile
      return

