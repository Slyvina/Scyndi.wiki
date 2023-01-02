## General approach
~~~
Script

Void FuncNoReturn()
    Print("Hello")
End

Int Sum(Int A, Int B)
   Return A + B
End

Init
   FuncNoReturn()
   Print(Sum(5,6)) // 11
End
~~~
Well, I guess the code above explains using functions quite nicely.

## Optional Arguments
Numberic types, and strings can take optional parameters. Like this:
~~~
Script

Void Hello(String Name="Jeroen")
    PrintF("Hello, %s\n",Name)
End

Init
      Hello() // Outputs "Hello, Jeroen"
      Hello("Scyndi") // Outputs "Hello, Scyndi"
End
~~~

## Infinite arguments
~~~
Script

Void MyFunc(Infinity)
   Table arg = NewArray(Infinity) // Use this in stead of { Infinity } to prevent 0 and 1 issues between Lua and Scyndi.
   For i,v in ipairs(args)
       Print(i,v)
   End
End

Init
   MyFunc("Hello","Is everybody happy?")
End
~~~

I will get into the exact workings of 'For'  in Scyndi later (which is pretty close to Lua, in stead that you may NOT end with 'do').

But basically working with infinite parameters is that easy. Please note if you work with Infinity, you cannot have any types on the variables. They are basically handled the same way as Lua would if you use "...".
