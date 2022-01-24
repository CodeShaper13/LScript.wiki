

The first Brick in a Token hints at what type of command the token is.
* `RED` is for defining things
* `GREEN` is for performing math operations
* `BLUE` call built-in functions



`WHITE WHITE` is a special Token and it's ignored.  IT can be used to leave space in a program for later.


## Commands

### `RED RED` define_variable_end

### `RED GREEN` define_string(pointer_location, value...) 

### `RED BLUE` define_integer(pointer_location, value...) 

### `RED YELLOW` define_function (pointer_location, value...)

### `RED WHITE` define_function_end

### `RED BLACK` define float (pointer_location, value...)

### `GREEN RED` add(num1, num2, output) 

### `GREEN GREEN` subtract(num1, num2, output) 

### `GREEN BLUE` multiply(num1, num2, output) 

### `GREEN YELLOW` divide(num1, num2, output) 

### `GREEN TAN` remainder (num1, num2, output) 

### `GREEN WHITE` increment(location)

### `GREEN BLACK` decrement(location) 

### `BLUE RED` print(pointer_textLocation)  
prints the text at the next pointer.

### `BLUE GREEN` input(pointer_output) 
Requests input and assigns it to the following pointer.

### `BLUE BLUE` terminate()
Terminates the program. 

### `BLUE WHITE` start_function_call(pointer_functionDefinition, args...) 
Starts a function execution call.  first parameter is the location of the function, following arguments are passed into the function.

### `BLUE BLACK` end_function_call()
Ends the definition of a function execution call.

### `BLUE YELLOW` return