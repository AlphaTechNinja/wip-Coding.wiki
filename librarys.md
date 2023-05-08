This page gives all the available commands<br>
# INTERNAL
### set a:LOCATION b:ANY
Sets a variable or storage location to b
### define name:STRING b:ANY
Defines a new variable with a initial value of b
### label a:STRING
labels a code index mostly used for functions
# math
### add a:INT b:INT out:LOCATION
Adds two numbers and outputs to a variable or storage location
### sub a:INT b:INT out:LOCATION
subtracts two numbers and outputs to a variable or storage location
### mul a:INT b:INT out:LOCATION
multiples two numbers and outputs to a variable or storage location
### div a:INT b:INT out:LOCATION
divides two numbers and outputs to a variable or storage location
### pow a:INT b:INT out:LOCATION
raises a to the power of b and outputs to a variable or storage location
### calc expression:STRING out:LOCATION
calculates a math expression and outputs to a variable or storage location
# logic
### jmp a:INT
jumps to index a
### jie a:ANY b:ANY c:INT
jumps to index c if a is equal to b
### jin a:ANY b:ANY c:INT
jumps to index c if a is not equal to b
### jlt a:INT b:INT c:INT
jumps to index c if a is less than b
### jgt a:INT b:INT c:INT
jumps to index c if a is greater than b
### cbe a:ANY b:ANY
Continues below if a is equal to b
### cbn a:ANY b:ANY
Continues below if a is not equal to b
### cbl a:INT b:INT
Continues below if a is less than b
### cbg a:INT b:INT 
Continues below if a is greater than b
# io
### out a:ANY
outputs a to terminal
### input a:LOCATION
pulls a key event and stores it to a variable or storage location
# table
### pack out:LOCATION …:ANY
packs inputed values together and outputs to a variable or storage location
### item tab:LOCATION a:INDEX out:LOCATION
gets a item from a table and puts stores it a variable or storage location
### pop tab:LOCATION out:LOCATION
removes the topmost element from the table and stores it to a variable or storage location
# string (broken)
### concat a:ANY b:ANY out:LOCATION
this command is broken so I advise not using it,
concats two values together and outputs to a variable or storage location
# EXTRAS
## fs
### open a:STRING b:STRING
opens a file with mode b
### close
closes current file
### read a:LOCATION
reads next line and outputs to a variable or storage location
### write a:ANY
writes a value to the currently open file
### readAll a:LOCATION
reads the entire file and outputs to a variable or storage location
## graphics/requires CraftOS-PC
### pixel x:INT y:INT color:INT
sets a pixel at location x,y to color 
### graphicsMode on:BOOLEAN
turns graphics mode on or off
### setColor index:INT r:INT g:INT b:INT
sets a color palette color
