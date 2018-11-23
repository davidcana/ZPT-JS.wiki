### I18n and l10n

#### Basics about i18n

Nowadays ZPT-JS has some i18n capabilities. How do they work? Let's see an example:

i18n.js

    "use strict";

    var zpt = require( 'zpt' );

    var msg = {
        en : {},
        es : {}
    };

    /* English i18n messages */
    msg.en[ '/CONF/' ] = {
        language: 'en',
        locale: 'en-US'
    };
    msg.en[ 'Hello world!' ] = 'Hello world!';
    msg.en[ 'Results msg' ] = '{GENDER, select, male{He} female{She} other{They} }' +
        ' found ' +
        '{RES, plural, =0{no results} one{1 result} other{# results} }';

    /* Spanish i18n messages */
    msg.es[ '/CONF/' ] = {
        language: 'es',
        locale: 'es-ES'
    };
    msg.es[ 'Hello world!' ] = '¡Hola mundo!';
    msg.es[ 'Results msg' ] = '{ GENDER, select, male{Él} female{Ella} other{Ellos} }' +
        ' ' +
        '{ RES, plural, =0{no } other{} }' +
        '{ GENDER, select, male{ha} female{ha} other{han} }' +
        ' encontrado ' +
        '{ RES, plural, =0{ningún resultado} one{un único resultado} other{# resultados} }';

    // Create I18n and i18nBundle instances
    var i18nES = new I18n( 'es', msg[ 'es' ] );
    var i18nEN = new I18n( 'en', msg[ 'en' ] );
    var i18nBundle = new I18nBundle( i18nES, i18nEN );

    // Init dictionary
    var dictionary = {
        'i18nBundle': i18nBundle
    };

    // Parse template
    zpt.run({
        root: document.body,
        dictionary: dictionary
    });

i18n.html

    <!DOCTYPE html>
    <html lang="es">
        <head>
            <meta charset="utf-8">
            <title>Some I18n examples</title>

            <script src="zpt.js"></script>
        </head>
        <body>
            <h1>Some I18n expressions</h1>
            <ol data-idomain="i18n-ES">
                <li>
                   ¡Hola mundo! = 
                   <span data-tcontent="tr: 'Hello world!'">Must be ¡Hola mundo!</span>
                </li>
                <li>
                   Él ha encontrado 10 resultados = 
                    <span data-tcontent="tr: 'Results msg' ( GENDER 'male'; RES 10 )">Must be 'Él ha encontrado 10 resultados'</span>
                </li>
            </ol>
        </body>
    </html>

Some remarks about this:
*   The dictionary must contain a source of i18n resources. ZPT-JS supports these types:
    *  An instance of `I18n` class. Each instance includes all i18n strings in an i18n file in JSON format. The constructor of `I18n` class accepts 2 arguments; the first is the language of the messages and the second is a map (keys are the id of the messages and values the message themselves). The format of the messages must complain [ICU standards](http://userguide.icu-project.org/formatparse/messages).
    *  An array of instances of `I18n` classes.
    *  An instance of `I18nBundle` class. An instance of this class groups an instance of `I18n` class per supported language. They are useful to support using several languages in a template.
*   The `data-idomain` attribute defines the `I18nBundle` to use. It also can define one or several `I18n` instances or an array of them.
*   The `data-ilanguage` attribute defines the current language to use. It is needed when `data-idomain` contains a `I18nBundle` instance, it is useless when we use `I18n` instances.
*   The `tr` expression evaluates an expression but then it searches that value into the messages.
*   The expression `'Hello world!'` is a literal, but `'Results msg' ( GENDER 'male'; RES 10 )` is a little more complex:
    1.  The first item is the message id: `'Results msg'`.
    2.  The rest are variables used to build the message: `GENDER 'male'` defines a `GENDER` variable with `'male'` as value.
    3.  `RES 10` defines a `RES` variable with `10` as value.

#### Some examples

Some examples of i18n tags in action:

*   `<img src="image.png" data-tattributes="title tr: 'Hello world!'">` adds an i18n title to the image.

*   `<li data-tdefine="msg  tr: 'Hello world!'">` defines a `msg` variable with the i18n message of `'Hello world!'`.
*   `<body data-ton-error="tr: 'Oh, noooo!'">` sets the i18n message of `'Oh, noooo!'` as the message to show if an error occurs.
*   `<span data-treplace="tr: 'Hello world!'"></span>`replaces the `span` tag by the i18n message of `'Hello world!'`.

Some examples of valid `data-idomain` attributes:

*   `data-idomain="i18nES1"` Defines an instance of `I18n` class as the source of i18n strings.
*   `data-idomain="i18nES2 i18nES1"` Defines 2 instances of `I18n` class as the source of i18n strings. ZPT will use the _i18nES2_ instance first; if the string is not found will be use _i18nES1_ instance.
*   `data-idomain="i18nBundle1"` Defines an instance of `I18nBundle` class as the source of i18n strings.
*   `data-idomain="i18nBundle2 i18nBundle1"`Defines 2 instances of `I18nBundle` class as the source of i18n strings.
*   `data-idomain="i18nESArray"` Defines an array of instances of `I18n` class as the source of i18n strings. ZPT will use the first instance in the array; if the string is not found will be use the next instance until it is found.

#### Working with domains

In the previous example the domain was a simple `I18nBundle` instance. This forces to use a big map with all the messages. This can be awful if the amount of messages is big. `data-idomain` tag supports also a list of `I18nBundle` instances, so the messages will be searched in the same order.

Therefore, `data-idomain="i18nBundle1 i18nBundle2"` allows to organise your i18n messages in 2 maps. The first one can contain general messages and the second one more particular messages (for example).

`data-idomain` also supports nested definitions:

    <div data-idomain="i18nBundle1">
       <span data-tcontent="tr: 'Hello world!'">
            ¡Hola mundo!
       </span>
       <span data-idomain="i18nBundle2" data-tcontent="tr: 'Hello world!'">
            ¡¡¡Hola mundo 2!!!
       </span>
    </div> 

The first `data-tcontent` will search only in `i18nBundle1`. The second one will search first in `i18nBundle2` and if it is not found will search in `i18nBundle1`.

#### Loading messages from JSON files

ZPT-JS makes it easy loading i18n messages from JSON files:

	"use strict";

	var zpt = require( '../../../js/app/main.js' );

	var dictionary = {
		...
	};

	var zptParser = zpt.buildParser({
		root: document.body,
		dictionary: dictionary,
		i18n: {
		    urlPrefix: './i18n/',
		    files: {
		        'es': [ 'es1.json', 'es2.json' ],
		        'en': [ 'en1.json', 'en2.json' ]
		    }
		}
	});

	zptParser.init(
		function(){
		
		    // Add I18nBundle instances to dictionary
		    var dictionaryExtension = {
		        i18nBundle1: new I18nBundle( dictionary.i18nES1, dictionary.i18nEN1 ),
		        i18nBundle2: new I18nBundle( dictionary.i18nES2, dictionary.i18nEN2 )
		    };
		    $.extend( true, dictionary, dictionaryExtension );
		        
		    zptParser.run();
		}
	);

ZPT will add to dictionary these vars:

*   _i18nES1_. Includes all texts from _es1.json_ file.
*   _i18nES2_. Includes all texts from _es2.json_ file.
*   _i18nEN1_. Includes all texts from _en1.json_ file.
*   _i18nEN2_. Includes all texts from _en2.json_ file.
*   _i18nESArray_. An array with all spanish texts, in this example _[ i18nES2, i18nES1 ]_.
*   _i18nENArray_. An array with all english texts, in this example _[ i18nEN2, i18nEN1 ]_.
*   _i18nArray_. An array with all texts defined only if only one language is present. In this example it would not be defined, there are 2 languages.

The order in arrays is inverted: first the last files, then the first.

The bundles (_i18nBundle1_ and _i18nBundle2_) are not required, add to the dictionary if you need them.

#### Numbers

ZPT-JS uses [Intl](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Intl) as i18n API for numbers. Let's see some examples:

*   `<span data-tcontent="trNumber: 1355.23">` formats that number depending on the active i18n domain (_1,355.23_ in english, _1.355,23_ in spanish...).
*   `<span data-tcontent="trNumber: 1355.23643 ( maximumFractionDigits 3 )">` formats that number depending on the active i18n domain and using a maximum of 3 fraction digits (_1,355.236_ in english, _1.355,236_ in spanish...).
*   `<span data-tcontent="trNumber: 1355.23643 ( maximumFractionDigits 3; minimumIntegerDigits 6 )">` formats that number depending on the active i18n domain and using a maximum of 3 fraction digits and a minimum of 6 integer digits (_001,355.236_ in english, _001.355,236_ in spanish...).

Take a look on [NumberFormat options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) to see all available options.

#### Currencies

ZPT-JS uses [Intl](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Intl) as i18n API for currencies. Let's see some examples:

*   `<span data-tcontent="trCurrency: 'EUR' 1355.23">` formats that number depending on the active i18n domain and using that currency (_€ 1,355.23_ in english, _1.355,23 €_ in spanish...).
*   `<span data-tcontent="trCurrency: 'USD' 1355.23 ( currencyDisplay 'name' )">` uses the name of the currency (_1,355.23 US dollars_ in english, _1.355,23 € dólares estadounidenses_ in spanish...).

Options are the same as numbers ([NumberFormat options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat)) plus some specific options of currencies.

#### Dates and times

ZPT-JS uses [Intl](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Intl) as i18n API for date and times. Let's see some examples:

*   `<span data-tcontent="trDate: ( js: new Date( Date.UTC( 2012, 11, 21, 3, 0, 0 ) ) )">` formats that date depending on the active i18n domain (_12/21/2012_ in english, _21/12/2012_ in spanish...).
*   `<span data-tcontent="trDate: ( js: new Date( Date.UTC( 2012, 11, 21, 3, 0, 0 ) ) ) ( weekday 'long'; year 'numeric'; month 'long'; day 'numeric' )">` formats that date with some options (_Friday, December 21, 2012_ in english, _viernes, 21 de diciembre de 2012_ in spanish...).
*   `<span data-tcontent="trDate: ( js: new Date( Date.UTC( 2012, 11, 21, 3, 0, 0 ) ) ) ( hour 'numeric'; minute 'numeric'; second 'numeric' )">` formats that date with some options (_4:00:00 AM_ in english, _4:00:00_ in spanish...).

Take a look on [DateTimeFormat options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) to see all available options.
