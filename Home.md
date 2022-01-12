Welcome to the Neon-Make wiki!

# What is Neon?

Neon is a document reader that can read formatted files from any Atari device (including the FujiNet N: device to load Neon documents across HTTP) and display them on the Atari device. These files can take advantage of all Atari graphics modes and DLIs.

### Document types

* MYFILE.ADF - the plain text source file that edited and used as input to neon-make
* MYFILE.DOC - the binary file that is read by neon-read (the client on your Atari)

# Neon-Make

## Building

## Using it to create DOC files


# Neon-Read

## Building

## Using

INDEX.DOC 

### Error codes
```
0   None
1   File Error
2   Command/Syntax Error
3   Out of Memory
4   Out of Databank IDs
5   Attribute/Syntax Error
6   Value Error
7   Format Errors
```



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