But, how can we use ZPT-JS? The `dictionary` is used to define global variables.

An example of invoking ZPT-JS using CommonJS in a browser environment:

    "use strict";

    var zpt = require( 'zpt' );

    var dictionary = { 
        aString: "string",
        doggy: false,
        number1: 1,
        number100: 100,
        user: {
            name: "Bob", 
            age: function( ){
                return 25;
            }
        },
        items: [ 'item0', 'item1', 'item2' ]
    };
    
    zpt.run({
        root: document.body,
        dictionary: dictionary
    });

Then browserify that file to build the final js file. And the html file is:

sample.html

    <!DOCTYPE html>
    <html>
        <head>
            <meta charset="utf-8">
            <title>Some ZPT-JS examples</title>
           
            <script src="sample.js" defer></script>
        </head>
        <body>
            <h1>Some expressions</h1>
            <ol>
                <li data-tcontent="user/name">xxx</li>
                <li data-tcontent="string:help my ${user/name}">xxx</li>
                <li data-tcontent="doggy">not false</li>
                <li data-tcontent="not:doggy">not false</li>
                <li data-tcontent="eq: number1 number100">not true</li>
                <li data-tcontent="user/name | string:no friends">any friends?</li>
                <li data-tcontent="user2/name | string:no friends">any friends?</li>
                <li data-tcontent="items[0]">an item</li>
                <li data-tcontent="user/age()">user/age()</li>
            </ol>
        </body>
    </html>

The invokation of ZPT-JS is at:
    
    zpt.run({
        root: document.body,
        dictionary: dictionary
    });
    
The first argument sets the DOM node where ZPT-JS will search its custom HTML tags: it can be a string or an array of them. The second one is the dictionary, a Javascript object that will be available to all custom HTML tags of ZPT-JS. You can also run ZPT-JS as a Jquery plugin: 

    "use strict";

    var $ = require( 'jquery' );
    require( '../../../js/app/jqueryPlugin.js' );

    var dictionary = { ... }; // Your dictionary entries

    $( 'body' ).zpt({
        dictionary: dictionary
    });

If we don't use external macros ZPT-JS executes synchronously: no external file needs to be loaded. But if we use at least one external macro ZPT-JS needs to load one or more external files using HTTP. This makes ZPT-JS code executes asynchronously. Keep in mind this! To deal with this take a look at:

    zpt.run({
        command: 'preload',
        root: document.body,
        dictionary: dictionary,
        declaredRemotePageUrls: [ 'externalMacros-definitions2.html', 'externalMacros-definitions3.html' ],
        callback: function(){
            zpt.run();
            [ your code here ]
        }
    });

First invokation of `zpt.run` preload `externalMacros-definitions2.html` and `externalMacros-definitions3.html`. The second one (inside the callback) renders the HTML after preloading.

Sometimes we need to render some DOM elements several times, but not the whole root element. This can be done this way:

    // First execution: render the body
    zpt.run({
        root: document.body,
        dictionary: dictionary
    });

    [ your code here ]
    
    // Second execution: render only some elements
    zpt.run({
        command: 'partialRender',
        target: [ 
            document.getElementById( 'id1' ), 
            document.getElementById( 'id2' )
        ]
    });

That's OK. But... how can we use ZPT-JS at the server side (using node.js)? node-jsdom is needed when no browser is available:

    "use strict";

    var jsdom = require( 'node-jsdom' ).jsdom;

    jsdom.env(
        '<!doctype html>'
	    + '<html>'
   	    + '<body><h1 id="t1" data-tcontent="string:hello">a text</h1></body>'
	    + '</html>', 
        [ 'http://code.jquery.com/jquery.min.js' ], 
        function( err, window ) {
        
            // Check if an error occurs
            if ( err ) {
                console.error( err );
                return 1;
            }

            // Copy window to global
            global.window = window;
        
            // Copy from window to local vars
            var $ = window.$;
            var document = window.document;

            // Parse template
            var zpt = require( 'zpt' );
        
            zpt.run({
                root: document.body,
                dictionary: {}
            });

            console.log( 'Done!' );
        }
    );

Take a look at [jsdom docs](https://www.npmjs.com/package/node-jsdom) for more info about jsdom.
