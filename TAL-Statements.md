All TAL statements behave almost exactly as in ZPT, except:

*   `data-tcondition` and `data-tomit-tag`: must cast their expression to a boolean, which follows the rules described for [Not expressions](/davidcana/ZPT-JS/wiki/TALES-Expression-Syntax#user-content-not-expressions).
*   `data-treplace` and `data-tomit-tag`: because ZPT-JS modifies directly the template (ZPT generates a new document), these tags are REMOVED when they are not inside a macro definition. So if you update the dictionary a run ZPT-JS a second time these tags does not exist yet. If you need this to work place `data-treplace` and `data-tomit-tag` inside a macro definition and invoke it. See [macros](/davidcana/ZPT-JS/wiki/METAL).

### Repeat expressions

There are a few minor variations for `tal:repeat`. The repeat expression must evaluate to an array.

*   The repeat expression must evaluate to an array.
*   The repeat variable does not exist, use `[item-name]-repeat` variable:

            <table>
                <tr>
                    <th>Value</th>
                    <th>Index</th>
                    <th>Number</th>
                    <th>Even index</th>
                    <th>Odd index</th>
                    <th>Start</th>
                    <th>End</th>
                    <th>Length</th>
                    <th>Letter</th>
                    <th>Capital Letter</th>
                    <th>Roman</th>
                    <th>Capital Roman</th>
                </tr>
                <tr data-trepeat="item tools">
                    <td class="value" data-tcontent="item/name">value</td>
                    <td class="index" data-tcontent="item-repeat/index()">index</td>
                    <td class="number" data-tcontent="item-repeat/number()">number</td>
                    <td class="isEven" data-tcontent="item-repeat/even()">even</td>
                    <td class="isOdd" data-tcontent="item-repeat/odd()">odd</td>
                    <td class="isStart" data-tcontent="item-repeat/start()">start</td>
                    <td class="isEnd" data-tcontent="item-repeat/end()">end</td>
                    <td class="getLength" data-tcontent="item-repeat/length()">length</td>
                    <td class="getLetter" data-tcontent="item-repeat/letter()">letter</td>
                    <td class="getCapitalLetter" data-tcontent="item-repeat/Letter()">capital letter</td>
                    <td class="getRoman" data-tcontent="item-repeat/roman()">roman</td>
                    <td class="getCapitalRoman" data-tcontent="item-repeat/Roman()">capitalRoman</td>
                </tr>
            </table>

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

### Attributes

ZPT's version of <code>data-tattributes</code> forces to uses key/values pairs. ZPT-JS also allows to use javascript objects. If we define a dictionary this way:

    var dictionary = { 
        textareaAttrs: {
            rows: 10,
            cols: 100
        }
    };

...we can use this in a template:

    <textarea data-tattributes="placeholder 'Write something here!';
                                textareaAttrs;
                                maxlength 200"></textarea>
