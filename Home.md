Welcome to the Neon-Make wiki!

# What is Neon?


# Building Neon-Make

# Building Neon-Read


# Creating ADF Source Files


## Using Symbols with a Global Symbol List
In places where a hex number is expected you can enter in a symbol starting with an @ symbol.
If the symbol is defined then it returns the number associated with it. If the symbol is not defined then the current symbol_index is assigned to it and returned, and symbol_index is incremented.
So how is this useful?  It could work as a way to give a better ID than just hex numbers 
Use it like this:

```
:HEAD
:DATA #id @myfont #fs "C:\myfiles\font.fnt" %sz 400 ;now myfont has a value of 1, so #ID is 1
:PAGE #ch @myfont ;this allows you to use a symbol instead of hex numbers
:TEXT
Hello World
:FILL
```