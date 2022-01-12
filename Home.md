Welcome to the Neon-Make wiki!

# What is Neon?

Neon is a document reader that can read formatted files from any Atari device (including the FujiNet N: device to load Neon documents across HTTP) and display them on the Atari device. These files can take advantage of all Atari graphics modes and DLIs.

### Document types

* MYFILE.ADF - the plain text source file that edited and used as input to neon-make
* MYFILE.DOC- the binary file that is created by neon-make, and then read by neon-read (the client on your Atari)

ADF stands for Atari Document Format. DOC stands for Document.


# Neon-Make

## Building
Neon-Make is the creator component of neon, written in c# as a .netcore application. It takes a input the DOC files that have been created by you in a text editor and outputs a binary ADF file. The ADF files can be moved to a web server for remote retreival or they can be put onto SD or floppy disks for local viewing my the neon-read Atari application.

### Steps to build and use Neon-Make
In this example, setup and building on a Ubuntu Linux system will be used.

* install .netcore
* pull source
* build
* test

## Using Make
You can run the app from the command line, passing the source, destination, and optionally the file format (ATASCII, CRLF, LF)
So you don't have to have the ADF files in ATASCII format and can use the native file format
You can also run the app without any parameters.  This will allow you to manually enter the source/destination...press CTRL-C to exit the app
Also you should be able to call the ADF dll directly, though I haven't tested this outside the app



# Neon-Read
The neon-read application is a atari 8bit application (xex) written in c and runs on most Atari 8bits. It loads and with the addition of the FujiNet N: handler can load neon files across the network (via HTTP). Think of it like the Atari Browser.

#### Some URLS to use
Use these URIs in neon-read client to see some examples of Neon docs on the web.

* N:HTTPS://FUJINET.PL/INDEX.AHD
* N:HTTP://FUJINET.DILLER.ORG/NEON/S1/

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