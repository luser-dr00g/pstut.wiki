Welcome to the pstut wiki!

On the assumption that there can never be too many tutorials, I've decided to write a new one. 

# Syntax

Technically, the stack-model and reverse-polish execution are part of the *semantics* of PostScript, not the syntax. Syntax only describes how objects are contructed from the input stream. The scanner reads non-whitespace characters upto the next whitespace or delimiter `(){}[]<>/` an attempts to interpret the token as a number. If the token does not conform to the syntax for an integer, floating-point, or radix number, then it is converted to a nametype object. A nametype object is like an interned string or atomic symbol. Then can be very cheaply compared for equality and used as dictionary keys.

Strings are delimited by parens `()`. They may contain balanced parens, but any unbalanced one should be escaped with backslash `\`. Hex-strings are delimited by angled-brackets `<>`. There should be only digits A-F a-f or whitespace within a hex string.

Literal arrays are constructed using the stack and square-brackets `[` and `]`. These are executable names, where `[` places a marktype object on the stack, and `]` counts up to the mark, creates the array and loads it with the objects from the stack.

Executable arrays are constructed as one token by the scanner, including any embedded executable arrays delimited by curly braces `{}`. 

A bare word produces an executable name from the scanner. Prefixing a forward-slash `/` produces instead a literal name.

