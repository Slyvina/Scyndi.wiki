Code:
~~~
Script

Void MyFunction()
    Static Int A = 5
    int B = 5
    A++
    B++
    Print(A,B)
End

Init
   for i=1,10 do
       MyFunction()
   end
end
~~~
Output
~~~
6       6
7       6
8       6
9       6
10      6
11      6
12      6
13      6
14      6
15      6
~~~

Basically the code above has the same (visual) effect as this code in C
~~~C
#include <stdio.h>
void MyFunction() {
    static int a = 5;
    int b = 5;
    a++;
    b++;
    printf("%d\t%d\n",a,b);
}

int main(void) {
    for(int i=1;i<=10;i++)
       MyFunction();
    return 0;
}
~~~

The big difference between a static local and a normal local is that the value will be kept in the memory when the function exists, where normal locals will not do such a thing. However, unlike a global, the variable 'A' is not accessible outside of the function.


====

Technobabble:
Now Lua has no support at all for this functionality, so Scyndi will basically "cheat". It will create a global variable, give it a name in Lua that is very unlikely any coder would ever give a variable such a ridiculous name, but only register the name you gave up to the scope in which the static local is declared, meaning that it won't know about it as soon as dealing with that scope has been finished.

Now unlike Neil, Scyndi does even allow pLua as static locals, however, they too will be defined as global variables with a ridiculous name, and Lua will access them as such. Although this is perfectly save code wise, especially as far as the Scyndi compiler is concerned, but if speed is an issue the practice may not be advisable as locals are faster than globals in Lua and then you may still be better off by defining the pLua in the root scope in stead (will be declared as a 'local' in the main scope unless you specifically add the keyword 'global' to it.