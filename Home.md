# pyswitch

pyswitch is a minimalistic Python library that brings switch statements to the language

## tutorial:

### 1. Importing

Copy the pyswitch file to the directory you are working in, and type the following import statement.

`from pyswitch import Switch`

### 2. Initializing

Use the following code to initialize a Switch object.

`s = Switch(target)`

Target is the main variable of the switch statement. It can be a variable or constant of any data type.

### 3. Testing

The `s.case()` method is a function that takes one argument, typically of the same data type as the target, and returns a boolean value. It will return `True` if the argument and the Switch target are equal, and returns `False` otherwise.

Example:

`target = 5`

`s = Switch(target)`

`if s.case(1):`

 `   print("One")`

`if s.case(2):`

 `   print("Two")`

`if s.case(3):`

 `   print("Three")`

`if s.case(4):`

 `   print("Four")`

In the example above, nothing will print because none of the case arguments equal the target. This is where the `s.default()` method comes in. The case method tracks all of the return values, and the default returns `True` if and only if all of the cases tested returned `False`

In this code we can add the following line:

`if s.default():`

`    print("Big number")`

And the program would output "Big number". If the target was 4, on the other hand, the program would output "Four".

### 4. Re-Initialization

Instead of declaring a new Switch object every time you use it in a program, you can reset the first Switch object with the `s.restart()` method. This will essentially create a new Switch object with an argument as the target, and clear all of the current cases.

`s.restart(new_target)`

