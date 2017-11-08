## Functions

**function** - a block of code that can be invoked using the function's name followed by () and optional parameters.

    function tellJoke() { 
        console.log("A termite walks into a bar and asks, 'Is the bar tender here?'"); 
    };
    function laugh(sound) {
        console.log(sound); 
    };
    tellJoke(); // outputs "A termite walks into a bar and asks, 'Is the bar tender here?'"
    laugh("Ha ha!"); // outputs "Ha ha!"

**parameters** - one or more variables that hold the values of the arguments passed to a function. In the example above, , for the function: `function laugh(sound) { ... }` the variable `sound` is the parameter.

**arguments** - one or more values passed to a function when it is being invoked. In the example above, when you call the function `laugh` with a string value in the parentheses, the string is the argument, and its value is being passed to the function's parameter, in this case, sound. `laugh("Ha ha!")`

**declare** - you declare a function with the function keyword, followed by the function's name, a set of parentheses with optional parameters and a code block enclosed in curly braces:

    function tellJoke() { 
        console.log("A termite walks into a bar and asks, 'Is the bar tender here?'"); 
    };
**define** - same as _declare_

**function expression** - Alternate method of declaring a function by assigning an anonymous function to a variable. The function can then be invoked by using the variable's name followed by parentheses with optional parameters. You'll see this method in [[modules]] and function constructors where it is used to define methods for [[objects]].

    var laugh = function(sound) { console.log(sound); };
    laugh("Hee hee");

**invoke** - You invoke a function by using its name followed by a set of parentheses with optional arguments.

    tellJoke();
    laugh("Ha ha!");

**call** - same as _invoke_

**execute** - same as _invoke_

**[[callback|Javascript Callbacks]]** - a function that is passed to another function as an argument

**anonymous function** - a function without a name or declaration. Anonymous functions are used when creating a function with a function expression, or when passing them as callbacks to other functions. This is also known as a function expression.

    // Example of an anonymous function passed as a callback to the jQuery get method
    $.get('url').success(function(data) { 
        console.log("We have data!", data);
    });

    