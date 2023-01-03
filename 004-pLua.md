~~~
Script

pLua A = 1
global pLua B = 2

Init
   Print(A,B)
End
~~~

pLua means "Pure Lua". 
Scyndi uses a special metatable for its own variables in order to make sure they are only used the way they were intended to be used, like making sure only the values you want are assigned to it (like only numbers or only strings, etc), or even making variables readonly and such. pLua variables are merely translated directly into variables the way Lua normally uses them. And in most cases they also take over the exact name that you gave them upon their declaration.

The pro of doing this is that you have no kind of slowdown due to Scyndi having to do some extra checkups, as that is all skipped. So pLua variables are possibly the way to go if speed is your primary concern.

There are however also downsides. pLua variables can always be reassigned, as Lua does not grant any protection against that. Especially since pLua can also be used for function types, that is something to watch out for.

Also pLua variables cannot be bound to classes and groups. And when you work with modules that's also important, since pLua variables will within a module always be local and only be accessible from within that module unless you declare them specifically as global. 