Welcome to the pstut wiki!

On the assumption that there can never be too many tutorials, I've decided to write a new one. 

# Syntax

Technically, the stack-model and reverse-polish execution are part of the *semantics* of PostScript, not the syntax. Syntax only describes how objects are contructed from the input stream. The scanner reads non-whitespace characters upto the next whitespace or delimiter `(){}<>/` an attempts to interpret the token as a number. If the token does not conform to the syntax for an integer, floating-point, or radix number, then it is converted to a nametype object. A nametype object is like an interned string or atomic symbol. Then can be very cheaply compared for equality and used as dictionary keys.

