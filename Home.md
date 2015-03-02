Welcome to the pstut wiki!

On the assumption that there can never be too many tutorials, I've decided to write a new one. 

# Syntax

Technically, the stack-model and reverse-polish execution are part of the *semantics* of PostScript, not the syntax. Syntax only describes how objects are contructed from the input stream. The scanner reads non-whitespace characters upto the next whitespace or delimiter `(){}[]<>/` and attempts to interpret the token as a number. If the token does not conform to the syntax for an integer, floating-point, or radix number, then it is converted to a nametype object. A nametype object is like an interned string or atomic symbol. These can be very cheaply compared for equality and used as dictionary keys.

Strings are delimited by parens `()`. They may contain balanced parens, but any unbalanced ones should be escaped with backslash `\`. Hex-strings are delimited by angled-brackets `<>`. There should be only digits A-F a-f or whitespace within a hex string.

Arrays are heterogeneous and their elements may be of any type, even other arrays nested to arbitrary depths.

Literal arrays are constructed using the stack and square-brackets `[` and `]`. These are executable names, where `[` places a marktype object on the stack, and `]` counts up to the mark, creates the array and loads it with the objects from the stack.

Executable arrays are constructed as one token by the scanner, including any embedded executable arrays delimited by curly braces `{}`. 

A bare word produces an executable name from the scanner. Prefixing a forward-slash `/` produces instead a literal name.

Operator objects represent the basic actions that can be performed by the PostScript interpreter. Operators are accessed by name and are often directly executed after lookup and not manipulated by the program.

A comment is introduced by the percent sign `%` (unless it is quoted by being in a string object) and extends to the end of the line.

A dictionary object may be created using doubled angle-brackets `<<` ... `>>` which enclose any number of *key/value* pairs. A binary string may be specified in the ASCII85 encoding enclosed by the special delimiter sequences `<~` and `~>`. These last two features were added in Postscript Level 2.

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

    <<                  %  mark
        /arr 10 array   %  mark /arr -array-
        /ptr -1         %  mark /arr -array- /ptr -1
    >>                  %  -dict-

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

Here, I used a bit of strategy. Knowing that we'd need to update the pointer value later on, I left the `/ptr` name on the stack so the pieces `s /ptr ptr` were already in the correct order for the `put` later on. A similar technique is useful for some simple increment/decrement functions for numeric variables.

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
        /ptr get 0 lt
    } def

Now that we have a data structure, let's do something with it. A fun, and useful program is an expression evaluator. The Shunting-Yard algorithm uses a stack to store intermediate results and another one for deferred operators as the calculation proceeds. We can use the system operand stack for intermediate values, but our custom stack will be invaluable for storing the deferred operators.

So for the outer frame, we have the master procedure `evaluate` which accepts a string and yields the numeric result.

    % (expression)  evaluate  number
    /evaluate {
    
    } def

The first step is to read a token from the string. We can use the postscript scanner for this, although it imposes some restrictions on the input format: in particular, the arithmetic operators must be surrounded by whitespace in order to be properly delimited for the postscript scanner. 

    (5 + 5) token  %  (+ 5) 5 true

`token` returns a boolean on the top of stack indicating whether it could successfully read a token from the string. If `true`, it also returns the new token and the remaining string on the stack. If `false`, it returns nothing else. For our current purposes we'll assume correct input and `pop` the boolean. Next we need to do one of several things depending upon the type of token we have read.

The type of an object may be discovered by using the `type` operator. It yields a nametype object which designates the type. A number can be an `integertype` or `realtype`. A punctuation symbol (if surrounded by whitespace) will be returned as a nametype object. So to deal with numbers and punctuation (our expressions's arithmetic operators) we need to handle 3 cases. And we can do this conveniently by defining procedures with the names `integertype` `realtype` and `nametype` and simply executing the typename to call the correct procedure. Conveniently for this purpose, the `type` operator returns its result as an executable name.

So for a number, we'll actually do nothing at all. Just leave it on the operand stack. But for an arithmetic operator (a nametype object), we push it onto our custom stack. The operator itself we can define to perform its action. So the halfway-written function looks like this:

    % (expression)  evaluate  number
    /evaluate {
        <<
            /evstack << /arr 10 array /ptr -1 >>
            /integertype { }   % do nothing
            /realtype 1 index  % duplicate the integertype procedure
            /nametype { evstack exch stackpush }
            /+ { add }
        >> begin

        { % (str)
            token pop  % (rem) tok
            dup type exec

        } loop
        end
    } def

And, I actually changed my mind about popping the boolean because that's a good way to get out of the loop. We juggle the remaining string off of the stack by defining it as the name `rem` and restoring it to the stack before the loop ends, so it's there again at the top of the next iteration. This version executes expressions strictly right-to-left after the whole expression has been parsed.

    % (expression)  evaluate  number
    /evaluate {
        <<
            /evstack << /arr 10 array /ptr -1 >>
            /integertype { }   % do nothing
            /realtype 1 index  % duplicate the integertype procedure
            /nametype { evstack exch stackpush }
            /+ { add }
            /- { sub }
            /* { mul }
            /  { div } % a bare slash yields a null-name
        >> begin
        dup print ( = ) print

        { % (str)
            token not {exit} if  % (rem) tok
            exch /rem exch def
            dup type exec
            rem
        } loop
        {
            evstack stackisempty { exit } if
            evstack stackpop exec
        } loop
        dup =
        end
    } def

The functions defined so far are available in [sy-eval.ps](https://github.com/luser-dr00g/pstut/blob/master/sy-eval.ps).

Since the example so far only executes right-to-left, it's a fully-right-associative equal-precedence evaluator. For added confusion, I'll try to add customization options while adding more features so the evaluation can be dynamically reconfigured. This may compensation for the restrictions on the input format.

So first lets change it to left-associative. Each operator empties the stack before pushing itself.

To add a *mode* parameter, we'll sneak it into the same dictionary as everything else, by moving the dictionary's delimiter around it and adding a name for it.

    % (expression) mode  evaluate  number
    /evaluate { % (str) mode
        <<      % (str) mode <<
        exch    % (str) << mode
        /mode   % (str) << mode /mode
        exch    % (str) << /mode mode
                % (str) << /mode mode ...

And in the `nametype` procedure, we'll execute a different behavior depending upon the mode.

            /nametype {
                mode /left eq {
                    /oper exch def
                    evstack stackisempty not {
                        evstack stackpop exec
                    } if
                    evstack /oper load stackpush % load oper to avoid executing
                } if
                mode /right eq { evstack exch stackpush } if
            }

So altogether, it now looks like this:

    % (expression) mode  evaluate  number
    /evaluate {
        << exch /mode exch
            /evstack << /arr 10 array /ptr -1 >>
            /integertype { }   % do nothing
            /realtype 1 index  % duplicate the integertype procedure
            /nametype {
                mode /left eq {
                    /oper exch def
                    evstack stackisempty not {
                        evstack stackpop exec
                    } if
                    evstack /oper load stackpush % load oper to avoid executing
                } if
                mode /right eq { evstack exch stackpush } if
            }
            /+ { add }
            /- { sub }
            /* { mul }
            /  { div } % a bare slash yields a null-name
        >> begin
        dup print ( = ) print

        { % (str)                  VVV accumulate results on the operand stack
            token not {exit} if  % ... (rem) tok
            exch /rem exch def   % ... tok
            dup type exec        % ...
            rem                  % ... rem
        } loop
        {
            evstack stackisempty { exit } if
            evstack stackpop exec
        } loop
        =
        end
    }

Now, unlike my description, I've snuck in some printing of results so it actually looks like something when executing. And for debugging, my first step is usually to add `pstack()=` at strategic points to see what's on the stack. Calling `=` upon an empty string `()` simply prints a new line. If there are multiple `pstack`s being executed, this helpsto keep them distinct. As a further debugging step I might insert things like `(1)=` `(2)=` `(A)=` `(B)=` to detect the control-flow. Or to track a specific value at a specific point a simple `dup ==` is often very useful. These do tend to pollute my code from time to time. And removing (or suppressing) them later can be a searching challenge.

The new version (and supporting functions) are collected in [sy-eval2.ps](https://github.com/luser-dr00g/pstut/blob/master/sy-eval2.ps).

The next refinement is dealing with the precedence of arithmetic operators. The way [I've implemented this before](http://codegolf.stackexchange.com/a/8732/2381) involved making an array to associate the operator's name with its procedure and precedence *and* associativity on one line. Then the array is traversed to produce three dictionaries, one each for the *name/procedure*, *name/precedence*, and *name/associativity* pairs. But this doesn't sit well with the code as I've written it so far here, particularly with the dictionary construction *inside* the function.

So let's refactor a little. Pull the dictionary out at least. Then wrap the arithmetic operator functions in little arrays. And now, instead just popping and executing, we have to load the array by the operator's name (`+`,`-`, etc.) and extract the first element which is the procedure, and execute that.

Producing this, which yields the same results.

    /evdict << 
        /evstack << /arr 10 array /ptr -1 >>
        /integertype { }   % do nothing
        /realtype 1 index  % duplicate the integertype procedure
        /nametype {
            mode /left eq {
                /oper exch def
                %pstack()=
                evstack stackisempty not {
                    evstack stackpop
                    load 0 get
                    exec
                } if
                evstack /oper load stackpush % load oper to avoid executing
            } if
            mode /right eq { evstack exch stackpush } if
        }
        /+ [{ add }]
        /- [{ sub }]
        /* [{ mul }]
        /  [{ div }]
    >> def

    % (expression) mode  evaluate  number
    /evaluate {

        evdict begin
        /mode exch def
        dup print ( = ) print

        { % (str)                  VVV accumulate results on the operand stack
            token not {exit} if  % ... (rem) tok
            exch /rem exch def   % ... tok
            dup type exec        % ...
            rem                  % ... rem
        } loop
        {
            evstack stackisempty { exit } if
            evstack stackpop
            load 0 get
            exec
        } loop
        =
        end
    } def

But now we can simply put extra data in these arrays for the precedence and associativity, without the 3-dictioary approach I've used before.

The completed 4-function calculator/evaluator with selectable right/left/full-precedence semantics is implemented in [sy-eval3.ps](https://github.com/luser-dr00g/pstut/blob/master/sy-eval3.ps).

