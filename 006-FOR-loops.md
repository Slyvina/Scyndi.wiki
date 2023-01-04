~~~Basic
Script

Init
    Table TB
    for i=1,10
        print(i)
    end

    TB[0] = "One"
    TB[1] = "Two"
    TB[3] = "Thee"

    For i,v in ipairs(TB)
        print(i,v)
    End
end
~~~
Now "for" works most of all the same as in Lua, with a few differences you should take in mind
- In Lua you need to end your for-instruction with the keyword "do". In Scyndi that keyword is forbidden here, and should not be included
- ipairs works almost the same as in Lua with the difference that Lua will start at index 1 and Scyndi will start at index 0. If you really need the Lua way, Scyndi does support it, but then you need to type it like this "For i,v in Lua.ipairs(MyTable)".
- pairs will work the same as in Lua.
- Scyndi also has "sPairs" which will sort all the keys (which pairs does not do) and "each" which is similar to "iPairs" but it doesn't return the indexes. Only the values.


===
Technobabble:
Lua already declared variables used in a for-instruction as local variables for the for-scope that follows. So Scyndi will do the same. Scyndi will give these variables a complex name (to prevent any conflicts) but other than that they are handled as 'plua' variables.