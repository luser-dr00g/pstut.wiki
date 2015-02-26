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
    %            V-comment-sign
    %code       '%' stack-contents   explanation

    5            %  5                push the number 5
    dup          %  5 5              duplicate top entry 
    pop          %  5                discard top entry
    4 3 2        %  5 4 3 2          push more numbers
    1 index      %  5 4 3 2 3        duplicate arbitrary element  (0 index == dup)
    2 copy       %  5 4 3 2 3 2 3    duplicate arbitrary number of elements  (1 copy == dup)

The dictionary stack holds only dictionaries and is used for name spacing and storing program variables.

    5 dict       %  dict             create a dict (with space for 5 key-value pairs)
    begin        %                   push to dict stack
    /a 12 def    %                   define name a as 12 in current dict
    currentdict  %  dict             push top dict from dict stack to operand stack
    end          %  dict             pop dict stack
    pop          %

The execution stack holds objects currently executing or suspended.

    {2 2 add}    %  {2 2 add}        create procedure body
    exec         %  4                execute (push to exec stack)
    pop          %

    { 1 2 exit
      3 4 } loop %  1 2              'exit' in a loop pops the loop from the execstack


The save stack and graphics-state stacks will be discussed later.


# Data Structures

Postscript has built-in arrays, strings, and dictionaries. For simple objects, it has integers, floats, and names, plus a few other objects like `mark` and `null` (which are also names defined in `systemdict` to yield those special objects).

But a stack is such a useful structure, let's implement one of our own that we can use independently of the system stacks. A simple way is to encapsulate the data in a dictionary.

    <<
        /arr 10 array
        /ptr -1
    >>

Here `ptr` is an integer which always indicates the top-of-stack (or -1 if empty). Pushing on the stack involves incrementing the ptr and storing the new value. As a good habit, we comment the procedure by illustrating its *stack effect* -- the objects it consumes and the objects it returns (or "-" if none). I also often write stack comments after each line while writing the code, as a mnemonic. But these can be in a much terser short-hand.

    % <stack> any  stackpush  -
    % push value on stack
    /stackpush {  % s a
        1 index /ptr get  % s a p
        1 add             % s a p+=1        increment pointer value
        3 copy            % s a p s a p
        2 index /arr get  % s a p s a p R
        3 1 roll          % s a p s R a p
        exch              % s a p s R p a
        put               % s a p s         put value in /arr
        pop               % s a p
        exch pop          % s p
        /ptr exch put     %                 update /ptr
    } def

And the inverse operation, popping the top value from the stack procedes similarly.

    % <stack>  stackpop  any
    % pop value from stack
    /stackpop {  % s
        /ptr 2 copy         % s /ptr s /ptr
        get                 % s /ptr ptr
        2 index /arr get    % s /ptr ptr arr
        1 index get         % s /ptr ptr any
        4 1 roll            % any s /ptr ptr
        1 sub               % any s /ptr ptr-=1
        put                 % any
    } def

Here, I used a bit of strategy. Knowing that we'd need to update the pointer value later on, I left the `/ptr` name on the stack so the pieces `s /ptr ptr` were already in the correct order for the `put` later on. A similar technique is useful for some simple incrment/decrement functions for numeric variables.

    % /var  ++  -
    /++ {
        dup   % /var /var
        load  % /var var
        1     % /var var 1
        add   % /var var+1
        store %
    } def

But back to the stack. If the stack is empty, attempting to pop it will attempt to fetch element -1 from the array which results in a `rangecheck` error. So we should add a `stackisempty` function to test-for-empty.

    % <stack>  stackisempty  bool
    % test whether stack is empty
    /stackisempty {
        /ptr get 0 ge
    } def


