`scanner` is a synonym for `lexer` or `lexical analyzer` or `tokenizer`.
You will find different usages of the terms in different literature.
We decided to call the `scanner` like that, because it scans for patterns and emits tokens based on that.
It is more of a scanner than a tokenizer because it is not able to work on a stream and just "cut" the stream to produce tokens.
It also does not separate its input into multiple tokens, as it (e.g.) does not emit white spaces (in the current implementation).
Rather than that, it scans the input and emits tokens that most of the time happen to have the same content as parts of the input.

## Usage
The scanner has a very small API.
Create a new scanner by calling `New` and passing a `token.Stream` and an input, then start the scanner by calling `Scan`.
The scanner will start scanning and pushing tokens onto the passed stream.
You can either call `Scan` concurrently, or consume the passed token stream concurrently. `Scan` will not start a new goroutine for you, and it will block until the scanning process is done or the scanner is closed with `Close`.

> `Close` will not stop the scanner mid-state-execution.
> It will hint the scanner to stop execution, but the scanner will not abort executing the current state.
> It will, however, not start a new state.
> The scanner will still emit an EOF token.

### Caveats
The scanner does not yet have a loop-detection, so if states are constructed as this (`start -> A -> B -> C -> D -> C`), the scanner will be stuck forever.

**NOTE THAT THERE WILL BE NO STACKOVERFLOW ERROR, SINCE THE SCANNER DOES NOT BUILD UP STACK DEPTH.**

### State definition
The type of a state is `type state func(*Scanner) state`, meaning that you will define states recursively.
However, the states will not be executed recursively.
Given this pseudo-state-definition:
```
state A {
    // do something
    return B
}
state B {
    // do something
    return C
}
state C {
    // do something
    return nil
}

initial = A
current = initial
```
The execution, however, will **NOT** be:
```
current = A(B(C()))
```
But it will be:
```
current = current() // current == A
current = current() // current == B
current = current() // current == C
```

The scanner argument will always be the current scanner, so that the actual execution looks more like this.
```
func (s *Scanner) execute() {
    current = current(s)
    current = current(s)
    current = current(s)
}
```