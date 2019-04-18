### Path Expressions

The first element in a path expression must be a variable, a method call, a function call or a literal.

#### Literals

Integer, float and boolean literals are defined in the same way as in the Javascript language. String literals are delimited by single quotes. Some example literals:

*   `9` (integer literal)
*   `9.0` (floating point literal)
*   `true` (boolean literal)
*   `'foobar'` (string literal)

#### Variables

A variable is either predefined, defined via a `data-tdefine` attribute, or passed in to the template at runtime. The following variables are predefined:

*   `repeat` see [ZPT reference](https://docs.zope.org/zope2/zope2book/AppendixC.html#repeat-repeat-an-element)
*   `context`. An object with some utility methods. Mainly for internal use.
*   `window`. The window object.

The `here` variable (the context) is not defined in ZPT-JS; it is implicit. The scope of all variables in dictionary is global. Take a look to examples to understand how you can define variables of the dictionary.
The scope of the variables defined via a `data-tdefine` attribute is local. An example:

    <div data-tdefine="a number">
        <span data-treplace="a">5</span>
    </div>
    <span data-treplace="a">null</span>

At the first replace the value in `number` will be used. At the second replace, a `null` value (the `a` variable is out of scope).

Global variables are also implemented. Their scope is all document after their definition:

    <div data-tdefine="global a number">
        <span data-treplace="a">5</span>
    </div>
    <span data-treplace="a">5</span>

The following variables are defined in ZPT but not in ZPT-JS: `here, template, resolver, options, CONTEXTS, root, container, request, user, modules`. The following variables are defined in ZPT but aren't yet implemented in ZPT-JS: `nothing, default, attrs`. 

#### Path traversal
Following the initial path element, path elements are either properties or methods of the preceding object. Examples:

*   `object/name` will search for a property `name` in the passed object.
*   `object/name()` will search for a method `name()` in the passed object.
*   `object/name( arg1, arg2 )` will search for a method `name()` in the passed object and pass `arg1` and `arg2` as parameters.
*   `object/name()/name2()` will search for a method `name()` in the passed object and then search for a method `name2()`.

The last element in a path expression may resolve to `null`, but if an intermediate element resolves to `null` an `Exception` will be thrown.

#### Arrays and objects

Array members may be accessed using the same syntax as in Javascript. Any number of dimensions are supported. The expression inside the array accessor may be any TALES expression and must evaluate to an integer value. If an array accessor is found modifying an object that is not an array an exception is thrown.

*   `people[ 2 ]`
*   `people[ index ]`

Object properties may be accessed using the same syntax as in Javascript too.

*   `user[ 'name' ]`
*   `user[ member ]`

### Javascript expressions

Javascript expressions work just like Python expressions in ZPT except that the Javascript language is used instead of Python. Any legal Javascript expression may be evaluated. Some examples:

*   `js: 4 + 5` returns the int 9
*   `js: ${aNumber} + 1` returns the result of adding 1 to the value of `aNumber` variable.

#### Variables

### Exists expressions

It evaluates as a boolean expression. If the expression is any of the next:

*   `undefined`
*   `null`
*   `'false'`
*   `false`
*   `0`

the expression evaluates to `false`. Otherwise the expression evaluates to `true`.  If an exception is thrown trying to evaluate the expression, it evaluates to `false`.

### Not expressions

Not expressions work more or less like in ZPT. The expression to which `not:` is applied must first be cast to a boolean. The result is then negated.

### Math expressions

You can do some math operations using this expressions:

*   `+: x y` -> add x and y
*   `-: x y` -> subtract y from x
*   `*: x y` -> multiply x and y
*   `:: x y` -> divide x by y
*   `%: x y` -> x mod y

In all cases, `x` and `y` are assumed integers. You can use more than 2 values to operate. You can use parenthesis. Some examples:

*   `-: assets liabilities`
*   `*: 2 children`
*   `+: 1 number1 number2`
*   `+: 1 ( *: number1 number2 )`

### Boolean expressions

The list of available boolean expressions are:

*   `or: x y` -> boolean or of expressions x and y
*   `and: x y` -> boolean and of expressions x and y
*   `cond: x y z` -> evaluate as boolean x; if `true` return y, otherwise return z

All operators uses lazy evaluation. `OR` and `AND` expressions support 2 or more operators. `COND` expression only support 3\. An example:

*   `<p data-tcondition="and: ( exists:here/pets/dog ) ( not:here/pets/dog/badDog )"> Good Dog</p>`
*   `<p data-tcondition="or: isFridayNight isSaturday isSunday"> Yeah!</p>`
*   `<p data-tcontent="cond: isFridayNight 'Yeah!' 'Oh!'"> What?<p>`

### Comparison expressions

The 4 available comparison expressions are:

*   `equals:` Checks if 2 or more integers are equals. If the values are not numbers, it checks if they are equals.
*   `in:` Checks if a value is in a list of expressions.
*   `greater:` Checks if a number is greater than another.
*   `lower:` Checks if a number is lower than another.

Some examples:

*   `equals: assets liabilities anObject` -> `True` if `assets`, `liabilities` and `anObject` are all equals.
*   `in: value 'option1' 'option2' 'option3'` -> `True` if `value` is `'option1'`, `'option2'` or `'option3'`.
*   `greater: 10 ( +: children pets )` -> `True` if `10 > ( children + pets)`.

### JQuery expressions

ZPT-JS supports some jquery expressions:

    <div>
        <div>value1 = <span id="value1" class="values">10</span></div>
        <div>value2 = <span id="value2" class="values">20</span></div>
        <div>value3 = <span id="value3" class="values">30</span></div>
    </div>

    <div>
        <div data-tcontent="$('#value1')">must be 10</div>
        <div data-tcontent="$('.values')">must be 10,20,30</div>
        <div data-tcontent="+: $('.values')">must be 10 + 20 + 30 = 60</div>
        <div data-tcontent="+: 100 $( '.values' )">must be 100 + 10 + 20 + 30 = 160</div>
    </div>

### Other expressions

String expressions behave exactly as in ZPT. Python expressions are not supported in ZPT-JS.

### Default vars

ZPT-JS register the `window` object automatically, so global variables defined via javascript can be used easily:

    <div data-tcontent="window/globalVar">a string</div>

ZPT-JS also register the <em>context</em> object automatically, so ZPT's configuration is available too:

    <div data-tcontent="context/getConf()/externalMacroPrefixURL">a string</div>
