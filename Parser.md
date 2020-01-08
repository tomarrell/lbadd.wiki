The parser is a component of the datbase.
It is separated into multiple smaller components, the actual `parser`, the `scanner` and the `ast`.

This parser implementation is a scannerful concurrent lightweight implementation of a `parser-scanner`-parser.
It was programmed after the SQL-2016 grammar in a way that follows the grammar as closely as possible.
Optimizations to the AST can be done while converting it to the internally used IR (intermediate representation) and will neither be incorporated into the AST nor the parser.

For the other components, please see the respective wiki page.
