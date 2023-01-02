~~~~
Script

Int A = 1
Global Int B = 1

Init 
  Int C = 1
  A++
  B = B + A
  C = C + B
  Print(A,B,C)
End
~~~

Variable declaration is strongly based on the way how C/C++ do that. Type name and the variable name and (optionally) a start value.


Now everything outside any scope is called the 'root scope' in Scyndi. Variables there, are therefore root variables. They live in this script. Now in modules you can still call them if you name the name of that module first "Like: MyModule.MyVar".
The keyword "Global" indicates that the entire script can access the variable, without the need of "namespaces".

Now variable "C" in the example above is a local variable which only lives inside that Init function.


Now variables can mostly be of these types:
- Number - Any number at all.
- Byte - Integer var between 0 to 255 (anything outside that scope will be brought in that scope based on modulo 256. Unlike C it's not that only 1 byte is taken).
- Int - Integer numbers
- String - For strings
- Table - For tables. Please note that Scyndi prefers index 0 in stead of 1 as the first index. Unlike Lua.
- Var - Could be anything (named after "Variant" in Visual Basic. It does therefore not mean "Variable" and 'Var' could even be used for constants.
- pLua - Pure Lua. A dedicated chapter will be written about that one.




