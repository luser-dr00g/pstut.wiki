Welcome to the pstut wiki!

On the assumption that there can never be too many tutorials, I've decided to write a new one. 

# Syntax

Technically, the stack-model and reverse-polish execution are part of the *semantics* of PostScript, not the syntax. Syntax only describes how objects are contructed from the input stream. The scanner reads non-whitespace characters upto the next whitespace or delimiter `(){}[]<>/` an attempts to interpret the token as a number. If the token does not conform to the syntax for an integer, floating-point, or radix number, then it is converted to a nametype object. A nametype object is like an interned string or atomic symbol. Then can be very cheaply compared for equality and used as dictionary keys.

Strings are delimited by parens `()`. They may contain balanced parens, but any unbalanced one should be escaped with backslash `\`. Hex-strings are delimited by angled-brackets `<>`. There should be only digits A-F a-f or whitespace within a hex string.

Arrays are heterogeneous and their elements may be of any type, even other arrays nested to arbitrary depths.

Literal arrays are constructed using the stack and square-brackets `[` and `]`. These are executable names, where `[` places a marktype object on the stack, and `]` counts up to the mark, creates the array and loads it with the objects from the stack.

Executable arrays are constructed as one token by the scanner, including any embedded executable arrays delimited by curly braces `{}`. 

A bare word produces an executable name from the scanner. Prefixing a forward-slash `/` produces instead a literal name.

Operator objects represent the basic actions that can be performed by the PostScript interpreter. Operators are accessed by name and are often directly executed after lookup and not manipulated by the program.

A comment is introduced by the percent sign `%` (unless it is quoted by being in a string object) and extends to the end of the line.

A dictionary object may be created using doubled angle-brackets `<<` ... `>>` which enclose any number of *keyrvalue* pairs. A binary string may be specified in the ASCII85 encoding enclosed by the special delimiter sequences `<~` and `~>`. These last two features were added in Postscript Level 2.

# Stacks

The execution environment consists of several stacks. The operand stack (often, simply *the stack*) holds values actively involved in computation. Most objects scanned from the source program go straight on to the stack and will accumulate there until/unless they are used as arguments to operators.

    % Conventions for code examples:
    % Code examples in this tutorial will be presented
    % in a 3-column format:
    %
    %          V-comment-sign
    %code     '%' stack-contents   explanation

    5          % 5               push the number 5
    dup        % 5 5             duplicate top entry 
    pop        % 5               discard top entry
    4 3 2      % 5 4 3 2         push more numbers
    1 index    % 5 4 3 2 3       duplicate arbitrary element  (0 index == dup)
    2 copy     % 5 4 3 2 3 2 3   duplicate arbitrary number of elements  (1 copy == dup)

The dictionary stack holds only dictionaries and is used for name spacing and storing program variables.

The execution stack holds objects currently executing or suspended.

The save stack and graphics-state stacks will be discussed later.


