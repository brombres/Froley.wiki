# Overview
The `[tokenizer]` section of a `.froley` file contains tokenizer source code written in *Froley Tokenizer Language*. *FTL* is a domain-specific language that can be thought of as a mid-level hybrid of assembly and high-level language.

A tokenizer VM will repeatedly re-run the FTL program to obtain each next token until the program either signals that no further tokens are available or generates an error. The program begins at the first command by default.

# Labels
Standard *labels* are defined with single angle brackets: `<label>`. They can be used as a subroutine call or a `goto` target.

*Start labels* are defined with double angle brackets: `<<label>>`. They act like regular labels and can also be used as entry points into the tokenizer program, which can effectively be used to put the tokenizer into different *modes* or states. The active start label can be dynamically changed, either externally in the VM or internally using the `mode` command.

# Registers

FTL operations use and affect a handful of predefined variables called *registers*.

Register | Data Type    | Usage    | Description
---------|--------------|----------|-----------------------------
ch       |Int32         | Direct   | Use to store character codes; prints as a symbol.
count    |Int32         | Direct   | Use as a counter or to store characters; prints as an integer.
buffer   |StringBuilder | Direct   | Builds a string of characters to be tokenized, printed, or shown as an error message.
result   |Int32         | Mixed    | Stores the result of various operations.
stack    |Int32[]       | Implicit | Used as both call stack and data stack.
ip       |Int32         | Implicit | Instruction Pointer - address of next instruction.

# Command Reference
While many of the FTL commands are written in a high-level, general style, only the specific variations shown here may be used. This is due to the limited and speed-optimized bytecode instruction set. For example, `ch += count` is a valid command but `count += ch` is not.

Note: while angle brackets are necessary to define labels, in the following commands they are not used literally and instead they are used to indicate placeholders for actual values.

## Statements

Statement                             | Description
--------------------------------------|--------------------------------------------------------------------
halt                                  | Tokenization complete.
restart                               | Restart program from current start label.
restart *label_name*                  | Restart program from specified start label.
mode *label_name*                     | Change start label.
error                                 | Throw error using text in `buffer` or specified string as message.
markSourcePosition                    | Record current source position for next token or error.
accept *TYPE_NAME*                    | Create a new token and restart program.
goto *label_name*                     | Jump to label.
<*label-name*>                        | Define a label that can be called by name or jumped to with `goto`.
<<*label-name*>>                      | Define a start label that can dynamically become the program start point.
return                                | Return from subroutine.
ch = peek                             | Sets ch to be the next input character without removing it.
ch = peek(*lookahead*)                | Peek any number of characters ahead, where a lookahead of 0 is the next available character.
ch = peek(count)                      | Peek `count` number of characters ahead.
ch = read                             | Read the next character of input.
ch = scanDigits *n*                   | Attempt to parse a number with exactly _n_ base-10 digits, setting `result` to indicate success.
ch = scanDigits *n* base *b*          | Attempt to parse a number with exactly _n_ base-<i>b</i> digits, setting `result` to indicate success.
ch = scanDigits *min*..*max*          | Attempt to parse a number with between _min_ and _max_ base-10 digits, setting `result` to indicate success.
ch = scanDigits *min*..*max* base *b* | Attempt to parse a number with between _min_ and _max_ base-<i>b</i> digits, setting `result` to indicate success.
ch = *integer*                        | Set `ch` to the given integer value.
ch = count                            | Set `ch` to the value of `count`.
count = *integer*                     | Set `count` to the given integer value.
count = ch                            | Set `count` to the value of `ch`.
result = ch                           | Set `result` to the value of `ch`.
result = count                        | Set `result` to the value of `count`.
result = *integer*                    | Set `result` to the given integer value.
clear buffer                          | Clears the character buffer.
collect ch                            | Add the character code `ch` to the character buffer.
collect *character*                   | Add the specified character to the character buffer.
collect "*string*"                    | Add the specified string to the character buffer.
print buffer                          | Log the current contents of `buffer`.
print ch                              | Log the character represented by `ch`.
print count                           | Log the integer value of `count`.
print *character*                     | Log the specified character.
print "*string*"                      | Log the specified string.
if (*condition*) ...<br/>elseIf (*condition*) ...<br/>else ... | Single line `if` statement; separate multiple commands with `;`.
if (*condition*)<br/>&nbsp;&nbsp;...<br/>elseIf (*condition*)<br/>&nbsp;...<br/>else<br/>&nbsp;&nbsp;...<br/>endIf | Multi-line line `if` statement.
while (*condition*) ...               | Single line `while` loop; separate multiple commands with `;`.
while (*condition*)<br/>&nbsp;&nbsp;...<br/>endWhile | Multi-line `while` loop.
push ch                               | Pushes `ch` on the stack.
push count                            | Pushes `count` on the stack.
ch = pop                              | Pop a value off the stack and store in `ch`.
count = pop                           | Pop a value off the stack and store in `count`.
ch += count                           | Adds `count` to `ch`.
ch -= count                           | Subtracts `count` from `ch`.
ch += *integer*                       | Adds the given integer to `ch`.
ch -= *integer*                       | Subtracts the given integer from `ch`.
count += *integer*                    | Adds the given integer to `count`.
count -= *integer*                    | Subtracts the given integer from `count`.
which (input)<br/>&nbsp;&nbsp;acceptAll [section]<br/>&nbsp;&nbsp;discardAll [section]<br/>&nbsp;&nbsp;case "*string*": ...<br/>&nbsp;&nbsp;case '*string*`<br/>&nbsp;&nbsp;&nbsp;&nbsp;...<br/>endWhich | [[Input Scan Table]].
which (buffer)<br/>&nbsp;&nbsp;acceptAll [section]<br/>&nbsp;&nbsp;discardAll [section]<br/>&nbsp;&nbsp;case "*string*": ...<br/>&nbsp;&nbsp;case '*string*`<br/>&nbsp;&nbsp;&nbsp;&nbsp;...<br/>endWhich | [[Buffer Scan Table]].

## Expressions

Expression                            | Description
--------------------------------------|--------------------------------------------------------------------
*label-name*                          | Call subroutine at the specified label. When used in a conditional, a `result` of non-zero indicates true.
hasAnother                            | Sets `result` to indicate whether or not another input character is available.
consume(*character*)                  | Read and discard the specified character if possible, setting `result` to indicate success.
scanIdentifier                        | Clear `buffer` and attempt to parse an identifier, setting `result` to indicate success.
ch == *character-or-integer*          | Compare `ch` with a character such as `'A'` or an integer such as `65` and set `result`; operator can be ==, !=, <, <=, >, or >=.
count == *character-or-integer*       | Compare `count` with a character such as `'A'` or an integer such as `65` and set `result`; operator can be ==, !=, <, <=, >, or >=.
*operand* and *operand*               | Performs logical **and** on operands and sets `result`. May be chained. If `and` is used then `or` cannot be used.
*operand* or *operand*                | Performs logical **or** on operands and sets `result`. May be chained. If `or` is used then `and` cannot be used
*condition*                           | One or more subroutine calls or comparisons joined with either `and` or `or` but not both.
ch is digit                           | Sets `result` based on whether `ch` is a base 10 digit 0..9.
ch is digit base *b*                  | Sets `result` based on whether `ch` is a base *b* digit.
ch is digit base count                | Sets `result` based on whether `ch` is a base `count` digit.
ch is not digit                       | Sets `result` based on whether `ch` is not a base 10 digit 0..9.
ch is not digit base *b*              | Sets `result` based on whether `ch` is not a base *b* digit.
ch is not digit base count            | Sets `result` based on whether `ch` is not a base `count` digit.
ch is letter                          | Sets `result` based on whether `ch` is a letter a..z or A..Z.
ch is not letter                      | Sets `result` based on whether `ch` is not a letter a..z or A..Z.
