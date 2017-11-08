## Variables
**variable** - A container that holds a value that can be set (assigned), updated (changed), read (referenced).

**declare** - Before you use a variable, you should declare it with the `var` keyword. Multiple variables can be declared on the same line separated by commas. You can also assign an initial value during declaration.

    var something;
    var firstNumber, secondNumber;
    var somethingElse = "And now for something completely different.";

**type** - variables in JavaScript are dynamically typed. The three basic types are:

* **string** - A series of characters. `"Hello", "The best movie ever is The Princess Bride", "285f3696-baf9-447a-ab5c-719692c7ed25
".`
* **number** - number come in two basic types:
    - integer - a whole number. `0, 1, -5, 10000000`.
    - float - a number with a decimal point in it. `1.5, -7.023, 0.0934`
* **boolean** - a value that has one of two values, `true` or `false`. Can also be represented as `1` or `0`.

Other types that are available are [[array|Javascript Array]], [[object]], [[undefined]]

**dynamic typing** - In Javascript, a variable isn't locked into a specific type. That is, the same variable that holds a string, can later be assigned a numeric or boolean value.

    var something = "Something";
    something = 1;
    something = true;