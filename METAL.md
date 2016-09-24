METAL statements behave exactly as in ZPT. The only difference, which is really a difference in Path expressions, is the means of finding another template which contains macros. There is no Zope tree in which to locate templates.

### Local macros

Local macros are defined at the same HTML file where they are invoked. An example of definition of a local macro:

    &lt;ul data-mdefine-macro="list"&gt;
        &lt;li data-trepeat="item items"&gt;
            &lt;span data-tcontent="item"&gt;An item&lt;/span&gt;
        &lt;/li&gt;
    &lt;/ul&gt;

That macro generates an unordered list iterating through the `items` variable. Let's invoke them; to do this, the next HTML code must be at the same file.

> &lt;div data-tdefine="items [10 20 30]" data-muse-macro="list"&gt;
>     Macro goes here
> &lt;/div&gt;

### External macros

External macros are defined at a different page that where they are invoked. It only differs how they are invoked; if we want to invoke the macro `list` defined in `macros.html` file:

> &lt;div data-tdefine="items [10 20 30]" data-muse-macro="list/macros.html"&gt;
>     Macro goes here
> &lt;/div&gt;
