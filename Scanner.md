`scanner` is a synonym for `lexer` or `lexical analyzer` or `tokenizer`.
You will find different usages of the terms in different literature.
We decided to call the `scanner` like that, because it scans for patterns and emits tokens based on that.
It is more of a scanner than a tokenizer because it is not able to work on a stream and just "cut" the stream to produce tokens.
It also does not separate its input into multiple tokens, as it (e.g.) does not emit white spaces (in the current implementation).
Rather than that, it scans the input and emits tokens that most of the time happen to have the same content as parts of the input.