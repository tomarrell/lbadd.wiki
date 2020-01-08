The parser is a component of the datbase.
It is separated into multiple smaller components, the actual `parser`, the `scanner` and the `ast`.

`scanner` is a synonym for `lexer` or `lexical analyzer` or `tokenizer`.
You will find different usages of the terms in different literature.
We decided to call the `scanner` like that, because it scans for patterns and emits tokens based on that.
It is more of a scanner than a tokenizer because it is not able to work on a stream and just "cut" the stream to produce tokens.
It also does not separate its input into multiple tokens, as it (e.g.) does not emit white spaces (in the current implementation).
Rather than that, it scans the input and emits tokens that most of the time happen to have the same content as parts of the input.

This parser implementation is a scannerful concurrent lightweight implementation of a `parser-scanner`-parser.
It was programmed after the SQL-2016 grammar in a way that follows the grammar as closely as possible.
Optimizations to the AST can be done while converting it to the internally used IR (intermediate representation) and will neither be incorporated into the AST nor the parser.

For the smaller components, please see the respective wiki page.

<div align="center"><h3>[Parser](parser/Parser) &middot; [Scanner](parser/Scanner) &middot; [AST](parser/AST)</h3></div>