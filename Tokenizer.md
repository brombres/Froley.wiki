# Overview
The `[tokenizer]` section of a `.froley` file contains tokenizer source code written in *Froley Tokenizer Language*. *FTL* is a domain-specific language that can be thought of as a mid-level hybrid of assembly and high-level language.

A tokenizer VM will repeatedly re-run the FTL program to obtain each next token until the program either signals that no further tokens are available or generates an error. The program begins at the first command by default.

# Labels
Standard *labels* are defined with single angle brackets: `<label>`. They can be used as a subroutine call or a `goto` target.

*Start labels* are defined with double angle brackets: `<<label>>`. They act like regular labels and can also be used as entry points into the tokenizer program, which can effectively be used to put the tokenizer into different *modes* or states. The active start label can be dynamically changed, either externally in the VM or internally using the `mode` command.

# Registers

FTL operations use and affect a handful of predefined variables called *registers*.

Register  | Data Type    | Usage    | Description
----------|--------------|----------|-----------------------------
`ch`      |Int32         | Direct   | Use to store character codes; prints as a symbol.
`count`   |Int32         | Direct   | Use as a counter or to store characters; prints as an integer.
`buffer`  |StringBuilder | Direct   | Builds a string of characters to be tokenized, printed, or shown as an error message.
`result`  |Int32         | Mixed    | Stores the result of various operations.
`stack`   |Int32[]       | Implicit | Used as both call stack and data stack.
`ip`      |Int32         | Implicit | Instruction Pointer - address of next instruction.

# Command Reference
While many of the FTL commands are written in a high-level, general style, only the specific variations shown here may be used. This is due to the limited and speed-optimized bytecode instruction set. For example, `ch += count` is a valid command but `count += ch` is not.

Note: while angle brackets are necessary to define labels, in the following commands they are not used literally and instead they are used to indicate placeholders for actual values.

Command Name             | Description
-------------------------|--------------------------------------------------------------------
[`halt`](#halt)          | Tokenization complete
[`restart`](#restart)    | Restart program from current or specified start label
[`mode <label-name>`](#mode) | Change start label
[`error`](#error)        | Throw error using text in `buffer` or specified string as message
[`markSourcePosition`](#marksourceposition) | Record current source position for next token or error
`accept <TYPE-NAME>`     | Create a new token and restart program
`goto <label>`           | Jump to label
`if/elseIf/else/endIf`   | `if` statement
`while/endWhile`         | `while` loop
`<label-name>` (call)    | Call subroutine
`return`                 | Return from subroutine
`hasAnother`             | Sets `result` to indicate whether or not another input character is available
`ch = peek`              | Sets ch to be the next input character without removing it
`ch = peek(<lookahead>)` | Peek any number of characters ahead, where a lookahead of 0 is the next available character
`ch = peek(count)`       | Peek `count` number of characters ahead
`ch = read`              | Read the next character of input
`consume(<character>)`   | Read and discard the specified character if possible, setting `result` to indicate success
`ch = scanDigits <n>`    | Attempt to parse a number with exactly _n_ base-10 digits, setting `result` to indicate success
`ch = scanDigits <n> base <x>` | Attempt to parse a number with exactly _n_ base-<i>x</i> digits, setting `result` to indicate success
`ch = scanDigits <min>..<max>` | Attempt to parse a number with between _min_ and _max_ base-10 digits, setting `result` to indicate success
`ch = scanDigits <min>..<max> base <x>` | Attempt to parse a number with between _min_ and _max_ base-<i>x</i> digits, setting `result` to indicate success
`scanIdentifier`                        | Clear `buffer` and attempt to parse an identifier, setting `result` to indicate success
`clear buffer`                          | Clears the character buffer
`collect ch`                            | Add the character code `ch` to the character buffer
`collect <character>`                   | Add the specified character to the character buffer
`collect "<string>"`                    | Add the specified string to the character buffer
`print buffer`                          | Log the current contents of `buffer`
`print ch`                              | Log the character represented by `ch`
`print count`                           | Log the integer value of `count`
`print <character>`                     | Log the specified character
`print "<string>"`                      | Log the specified string
`ch == <character-or-integer>`          | Compares


# halt
## Syntax

    halt

## Description
Call when `hasAnother` returns false and no input remains to be tokenized.  Stops the program and indicates that tokenization is complete.

# restart
## Syntax

    restart
    restart <start-label-name>

## Description
Stops execution of the tokenizer program and restarts at either the current start label (~mode) or a specified new start label.

# mode
## Syntax

    mode <start-label-name>

## Description
Changes the tokenizer start label for next restart. Does not halt current execution.

# error
## Syntax

    error buffer
    error "<message>"

## Description
Throws an error using the last source code position noted with `markSourcePosition` and a message in `buffer`. The literal string variant copies the message to the buffer before throwing the error.

# markSourcePosition
## Syntax

    markSourcePosition

## Description
Causes the VM to note the current filename, line, and column of the source code currently being tokenized.

