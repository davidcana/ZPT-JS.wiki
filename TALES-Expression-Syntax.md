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

The `here` variable (the context) is not defined in JSPT; it is implicit. The scope of all variables in context is global. Take a look to <a href="">examples</a> to understand how you can define variables of the context.
The scope of the variables defined via a `data-tdefine` attribute is local. An example:

<pre>
&lt;div data-tdefine="a number"&gt;
    &lt;span data-treplace="a">5&lt;/span&gt;
&lt;/div&gt;
&lt;span data-treplace="a">null&lt;/span&gt;
</pre>

At the first replace the value in `number` will be used. At the second replace, a `null` value (the `a` variable is out of scope).
The following variables are defined in ZPT but not in JSPT: `here, template, resolver, options, CONTEXTS, root, container, request, user, modules`. The following variables are defined in ZPT but aren't yet implemented in JSPT: `nothing, default, attrs`. If you need these, holler.

#### Path traversal

Following the initial path element, path elements are either properties or methods of the preceding object. Example:
`object.name` will search for a property `name` or a method `name()` in the passed object.

Some examples more:

*   `object1.doSomething( 9, 8 )` will run `doSomething` method in `object1` with `9` and `8` as arguments.
*   `object2.values.length` will run `values` method in `object2` and get its length.
*   `object3.getItem( itemName )` will get the item identified by `itemName` variable.

The last element in a path expression may resolve to `null`, but if an intermediate element resolves to `null` an `Exception` will be thrown.

#### Arrays

Array members may be accessed using the same syntax as in Javascript. Any number of dimensions are supported. The expression inside the array accessor may be any TALES expression and must evaluate to an integer value. If an array accessor is found modifying an object that is not an array an exception is thrown.

*   `people[ 2 ]`
*   `grid[ point / x ][ point / y ]`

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

the expression evaluates to `false`. Otherwise the expression evaluates to `true`.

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
*   `cond: x y z` -> evaluate as boolean x; if true return y, otherwise return z

All operators uses lazy evaluation. OR and AND expressions support 2 or more operators. COND expression only support 3\. An example:

*   `&lt;p data-tcondition="and: ( exists:here/pets/dog ) ( not:here/pets/dog/badDog )"&gt; Good Dog&lt;/p&gt;`
*   `&lt;p data-tcondition="or: isFridayNight isSaturday isSunday"> Yeah!&lt;/p&gt;`
*   `&lt;p data-tcontent="cond: isFridayNight 'Yeah!' 'Oh!'"> What?&lt;/p&gt;`

### Comparison expressions

The 3 available comparison expressions are:

*   `equals:` Checks if 2 or more integers are equals. If the values are not numbers, it checks if they are equals.
*   `greater:` Checks if a number is greater than another.
*   `lower:` Checks if a number is lower than another.

Some examples:

*   `equals: assets liabilities anObject`
*   `greater: 10 ( +: children pets )`

### Other expressions

String expressions behave exactly as in ZPT. Python expressions are not supported in JSPT.