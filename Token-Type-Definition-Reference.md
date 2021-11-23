# `tokens`

Command             | Description
--------------------|------------------------------
tokens<br>tokens *GroupName* | Begins a new group of token type definitions. Group names are arbitrary. Suggestion: `tokens Symbols`, `tokens Keywords`, and general `tokens` for miscellaneous.
NAME          | NAME is both the name and the symbol.
NAME symbol   | `SYMBOL_PLUS +`, `SYMBOL_PLUS_PLUS ++`. Symbols cannot contain spaces.
NAME(symbol)  | `EOL(end of line)` - alternate declaration where symbols can contain spaces.
NAME symbol [attributes]<br>NAME(symbol) [attributes] | Specify one or more token attributes. Attribute `custom` is built-in. Other attributes are defined just by writing them.  One common custom attribute is `structural` to mark end-of-structure token types such as `}` and `endIf`.

