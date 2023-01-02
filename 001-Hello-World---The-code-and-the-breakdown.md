~~~
Script

Init
   Print("Hello World!")
End
~~~

Every Scyndi script has to start with either "Script" or "Module". 
The Script command is to tell the system this is a main script. Module is for importable modules. How to work with those will be explained later.

Now Scyndi is a procedurial language and all code has to live inside functions. "Init" is a special function that will be executed as soon as a script is fully loaded. Now the nice thing is, you can make as many Init functions as you like, and Scyndi will handle them in the same order in which they are created. Init can by the way also be used in Modules for the same purpose. Their purpose is to make sure any initiations that need to be done are done. In pure Lua you'd use the root scope for that, but that's ugly, not to mention also looking for trouble as not all stuff may be fully loaded and set up. Scyndi will first make sure all variables are declared and all functions are defined before running the Init functions, regardless if they came earlier or later in the code.

Print is just a reference to the normal "print" function Lua has, and just like in Lua all scopes (except for 'repeat' scopes) need to be ended with "end".

Please note Scyndi is case insensitive and this works on both its identifiers as on its keywords. So "End", "end", "END", "EnD", "ENd", "eND" will all have the same effect.

