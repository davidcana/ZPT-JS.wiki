### I18n and l10n

#### Basics about i18n

Nowadays ZPT-JS has some i18n capabilities. How do they work? Let's see an example:

    <!DOCTYPE html>
    <html lang="es">
        <head>
            <meta charset="utf-8">
            <title>Some I18n examples</title>
            
            <script src="https://code.jquery.com/jquery-2.0.3.js"></script>
            <script src="../js/lib/messageformat.js"></script>
            <script src="../dist/zpt-0.3.0.js"></script>
            <script>
    $(function () {
        "use strict";
        
        var msg = {
            en : {},
            es : {}
        };
        
        /* English */
        msg.en[ 'Hello world!' ] = 'Hello world!';
        msg.en[ 'Results msg' ] = '{GENDER, select, male{He} female{She} other{They} }' +
            ' found ' +
            '{RES, plural, =0{no results} one{1 result} other{# results} }';
        
        /* Spanish i18n messages */
        msg.es[ 'Hello world!' ] = '¡Hola mundo!';
        msg.es[ 'Results msg' ] = '{ GENDER, select, male{Él} female{Ella} other{Ellos} }' +
            ' ' +
            '{ RES, plural, =0{no } other{} }' +
            '{ GENDER, select, male{ha} female{ha} other{han} }' +
            ' encontrado ' +
            '{ RES, plural, =0{ningún resultado} one{un único resultado} other{# resultados} }';
        
        var dictionary = {
            'i18n-ES': new I18n( 'es', msg[ 'es' ] ),
            'i18n-EN': new I18n( 'en', msg[ 'en' ] )
        };

        zpt.run( document.body, dictionary );
    });

            </script>
        </head>
        <body>
            <h1>Some I18n expressions</h1>
            <ol data-idomain="i18n-ES">
                <li>
                   ¡Hola mundo! = 
                   <span data-icontent="'Hello world!'">Must be ¡Hola mundo!</span>
                </li>
                <li>
                   Él ha encontrado 10 resultados = 
                    <span data-icontent="'Results msg', GENDER 'male', RES 10">Must be 'Él ha encontrado 10 resultados'</span>
                </li>
            </ol>
        </body>
    </html>

Some remarks about this:

*   The dictionary must contain at least one instance per supported language of `I18n` class. The constructor accepts 2 arguments; the first is the language of the messages and the second is a map (keys are the id of the messages and values the message themselves). The format of the messages must complain [ICU standards](http://userguide.icu-project.org/formatparse/messages).
*   The `data-idomain` attribute defines the `I18n` to use.
*   The `data-icontent` attribute is similar to `data-icontent`. It also evaluates an expression but then it searches that value into the messages.
*   The expression `'Hello world!'` is a literal, but `'Results msg', GENDER 'male', RES 10` is a little more complex:
    1.  The first item is the message id: `'Results msg'`.
    2.  The rest are variables used to build the message: `GENDER 'male'` defines a `GENDER` variable with `'male'` as value.
    3.  `RES 10` defines a `RES` variable with `10` as value.

#### I18n tags

The list of i18n tags with their twins TAL tags is:

| TAL tag name | I18N tag name | Description |
|--------------|:-------------:|------------:|
|  | data-idomain | Defines a i18n domain |
| data-tattributes | data-iattributes | Replace the value of one or more attributes |
| data-tcontent | data-icontent | Replace the content of the element |
| data-tdefine | data-idefine | Define one or more variables |
| data-ton-error | data-ion-error | Handle errors |
| data-treplace | data-ireplace | Replace the content of an element and remove the element leaving the content |

Some examples of i18n tags in action:

*   `<img src="image.png" data-iattributes="title 'Hello world!'">` adds an i18n title to the image.

*   `<li data-idefine="msg 'Hello world!'">` defines a `msg` variable with the i18n message of `'Hello world!'`.
*   `<body data-ion-error="'Oh, noooo!'">` sets the i18n message of `'Oh, noooo!'` as the message to show if an error occurs.
*   `<span data-ireplace="'Hello world!'"></span>`replaces the `span` tag by the i18n message of `'Hello world!'`.

#### Working with domains

In the previous example the domain was a simple `I18n` instance. This forces to use a big map with all the messages. This can be awful if the amount of messages is big. `data-idomain` tag supports also a list of `I18n` instances, so the messages will be searched in the same order.

Therefore, `data-idomain="i18n-ES1 i18n-ES2"` allows to organise your i18n messages in 2 maps. The first one can contain general messages and the second one more particular messages (for example).

`data-idomain` also supports nested definitions:

    <div data-idomain="i18n-ES1">
       <span data-icontent="'Hello world!'">
            ¡Hola mundo!
       </span>
       <span data-idomain="i18n-ES2" data-icontent="'Hello world!'">
            ¡¡¡Hola mundo 2!!!
       </span>
    </div> 

The first `data-icontent` will search only in `i18n-ES1`. The second one will search first in `i18n-ES2` and if it is not found will search in `i18n-ES1`.

#### Loading messages from JSON files

ZPT-JS makes it easy loading i18n messages from JSON files:

     $(function () {
        "use strict";
        
        var esJSONFileName = 'i18n/es.json';
        var enJSONFileName = 'i18n/en.json';
        
        var jsonFiles = [ esJSONFileName , enJSONFileName ];
        
        translator.loadAsync( jsonFiles , callback );
        
        function callback( i18nMap ){
            
            var dictionary = {
                'i18n-ES' : new I18n( 'es', i18nMap[ esJSONFileName ] ),
                'i18n-EN' : new I18n( 'en', i18nMap[ enJSONFileName ] )
            };
            
            zpt.run( document.body, dictionary );
        }
    });
