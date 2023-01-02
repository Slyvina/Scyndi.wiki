# Introduction to Scyndi

Please note, this is only a quick reference wiki, written with people in mind who have already have experience with programming languages in general. A step by step tutorial may be written later, or if you think you can write one, well go ahead.

## Why did I set up Scyndi?

I've worked with Lua on several projects, and it's a great language for scripting addons. However, when projects get larger and more complex, which is the case when you set up RPG games, like me, then it can become a nightmare. Code typos can be impossible to track down, there is no real OOP support and so on. I first set up NIL to cover that up, but NIL was a disaster. Neil was already better, but the downside of Neil was most of all, that compiling times of script took very extremely long. Scyndi had to cover that issue up. Where Neil is written in Lua, works real time, Scyndi is written in C++, translates and precompiles all scripts to Lua Byte Code, so basically all my game projects have to do is load that byte code. This should shorten the loading times, as I discovered that of all the stuff being loaded in my games, the scripts simply took the longest.

## A few objectives I had for Scyndi (which are basically the same as I had for Neil).

- Case INSENSITIVE. So upper and lower case mostly doesn't matter (although there are a few trapdoors here).
- Declaration mandate. All variables have to be declared prior to use. This will also prevent misspelled variable names to be simply taken up as globals (yuck) and make debugging into a nightmare.
- Typed variables, in order to have more control of the kind of data is in variables
- Class support
- Static local support
- Switch/case support
- Local over global. In Lua all variables are global unless specifically declared as local. Not only that's ugly, but also is a recipe for disaster. So in Scyndi global variables must be explicitly declared as such.

## Now what are those .STB files Scyndi creates?

STB = Sycndi Translated Bundle.
It's a JCR6 file containing a few entries:
- Translation.lua <- This file contains the actual translation from Scyndi to Lua. (Expect some really dirty code here. It's generated after all).
- Configuration.ini <- Some extra data either Scyndi or builders for my games based on Scyndi can use. It also contains interface data for global variables. Basically for the same reason you need header files in C and C++.
- Bytecode.lbc <- The compiled Lua Byte code. Please note that if you plan to use Scyndi yourself, you may be dependent on the Lua version you use for full compatiblity. If you just run Scyndi without parameters you can see which Lua version it has been compiled with. (This data can also be seen in Configuration.ini).

Tools you can use to read JCR6 files and even extract files from them are [NJCR](https://github.com/jcr6/NJCR) for usage from the command line or [Stach](https://github.com/jcr6/Stach) which is a quick GUI program to analyze and extract from JCR6 files. 

## What do I need to run the translated scripts or Lua code?

Most versions of Lua should be able to tackle Scyndi translated code when you merely use the .lua translations. Bytecode can be more version specific. Before you load any translated code into a Lua state, regardless if it's just the translation into a Lua source file or a pre-compiled bytecode file is that the file ScyndiCore.lua (which can be found in this very repository) is loaded and fully executed into that state so everything Lua needs to know before running a Scyndi script is present in that state. Most of the basic stuff should then at least work.

What is very important, regardless if you use the Translation.lua file or the Bytecode.lbc file, is that when you used SWITCH/CASE statements in Scyndi that the translated code will always require Lua 5.2 or later. 

## So far

I will keep it up to this point. In this Wiki I will just tell a few quick things to get going with Scyndi. 