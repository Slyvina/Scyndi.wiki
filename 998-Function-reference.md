These functions are present in the core of Scyndi itself, and defined by ScyndiCore.lua.

## Void ArrayRemove(Table ARRAY,VICTIM[,TIMES])

Would remove an element from an array based table. Please note that Scyndi uses 0 as the first index in stead of 1.

## Void Assert(Bool Condition,String ErrorMessage)

Will throw an error when the condition is false. (just a link to Lua's own assert command).

## String Chr(Byte ASCIIValue)

Gives the string value of the character with the given ASCII value (link to string.char)


## Void cOut(INFINITY)

Will just output all values given as strings to the console output. (This is not a direct link to io.write)

## Const String ENDL

Just contains a new line code \n
Intended for the homesick C++ coder 🤪

## Var Expand(string value) / Var Expand(table value)

Will return multiple values. Either all characters of a strong or all elements of an array based table.

## Var Find(Table Haystack,Needle)

Will find the first occurance of an element within table Haystack and return the index number. Will return 'nil' if not found.

## Module IO

Contains all functions of Lua's own io module. It's also case-insensitive now.

## Var IPairs(Table Tab)

Similar to Lua's ipairs, however Scyndi's variant starts by 0 in stead of 1 (if you need to start at 1, use Lua.ipairs in stead).

## Module LDebug

Contains all the functions of Lua's 'debug' module

## Int Len(v)

Gives the length of an array based table or a string

## Module LString

Contains all the functions of Lua's 'string' module

## Module LTable

Contains all functions of Lua's 'table' module

## Const Table Lua

Contains all Lua's globals, but only if they were defined before (when you define a global with 'nil' it will basically cease to exist)

## Module Math

Contains all the functions of Lua's 'math' module

## Table NewArray(Infinity)

Will create an array based array with all the elements you give as parameters.
Please note, if you use the standard Lua syntax (which Scyndi does support), it will start at index 1, but Scyndi sees 0 as it's first index. This function was made to cover that issue. For map based tables, the original syntax applies (mostly as there are a few restrictions).

## Module OS

Contains all functions of Lua's 'os' module.

## Var Pairs(Table tab)

Same as Lua's own 'pairs' function.

## Const Number Pi = 3.1415926535898

No futher explanation required I think!

## Void Print(Infinity)

Direct link to Lua's own 'print' command

## Void PrintF(string fmt, infinity)

Works the same as C's 'printf' command

## String sPrintF(string fmt, ininity)

Formats a string C-style and returns the formatted string (links to Lua's own string.format)

## Const Table PRLua

Contains the reference to Lua's very own _G table. The protections the table named 'Lua' provides will thus not apply here.

## Int Round(Number N)

Rounds a number to an integer. 

## Table SetMetaTable(Table ActTable,Table MetaMethods)

Works the same as Lua's own 'setmetatable' command.

## String sOut(Infinity)

Similar to cOut, but will output everything as a string in stead of to the console

## Var sPairs(Table tab)

Similar to Pairs, but it will sort all the keys. 
This will cause a bit of a slowdown, so only use this when the order of keys is really important.

## String ToString(Value)

Turns a value into a string
