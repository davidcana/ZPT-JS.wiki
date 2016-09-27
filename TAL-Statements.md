All TAL statements behave almost exactly as in ZPT, except for `tal:no-call` which is not yet implemented (if you need it, holler). `data-tcondition (tal:condition in ZPT)` and `data-tomit-tag (tal:omit-tag in ZPT)` must cast their expression to a boolean, which follows the rules described for [Not expressions](https://github.com/davidcana/JSPT/wiki/TALES-Expression-Syntax).

### Repeat expressions

There are a few minor variations for `tal:repeat`. The repeat expression must evaluate to an array. The repeat variables `Letter` and `Roman` have been changed in ZPT-JS to `capitalLetter` and `capitalRoman`.

### Lists expressions

A list is defined as an enumeration of items in brackets. Some examples:

*   `[1 2 3]` evaluates as 1,2,3
*   `[1 2 3 number1]` evaluates as 1,2,3,1 (if the value of `number1` is 1)

You can iterate through lists using loops:

*   `data-trepeat="c [10 20 30]"` iterates using `c` through 10, 20 and 30
*   `data-trepeat="mixed ['yes!' 'no!' aNumber]"` iterates using `mixed`

Another ways of using lists is as range expressions:

*   `data-trepeat="c [1:5]"` iterates using `c` through 1,2,3,4 and 5
*   `data-trepeat="c [1:7:2]"` iterates using `c` through 1,3,5 and 7
*   `data-trepeat="c [:5]"` iterates using `c` through 0,1,2,3,4 and 5

Lists are very versatile:

*   `[1:3 10]` evaluates to 1,2,3 and 10
*   `[4 1:3 10]` evaluates to 4,1,2,3 and 10

...and can be used in arithmethic operations:

*   `+: [1:3 10]` evaluates to 1+2+3+10 = 16
*   `+: [4 1:3 10]` evaluates to 4+1+2+3+10 = 20

Don't forget to not use spaces inside ranges!

*    `[ 1 : 3 ]` will not work!
