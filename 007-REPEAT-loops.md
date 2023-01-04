~~~blitzmax
Script

init
	plua a = 0
	Repeat
		a++
		print(a)
	Until a==10

	Repeat
		a--
		print(a)
	loopwhile a>1
	
	plua t=os.time()
	Repeat
		plua nt=os.time()
		a++
		print(a,nt,t,nt-t)
		if nt-t>30
		   return
		end
	forever

end
~~~

The code above is what I used to test the "repeat" loops in Scyndi.
Now "Repeat" and "until" can be used the same as they are in Lua. 

If you use "loopwhile" in stead of "until", the system will keep looping as long as the expression is true. Similar to "do {...} while()" in C, C++, C# and more languages using a syntax based on C. 

The keyword forever will just cause an infinite loop, and should therefore only be used if you know what you are doing.