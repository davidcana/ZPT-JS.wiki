The `data-*` attributes is used to store custom data private to the page or application. These are the standard in HTML5. If you prefer to use the original ZPT's attributes use `context.useOriginalTags()` method:

original-tags-sample.js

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

	// Don't forget to declare to use original tags!
	zpt.context.useOriginalTags();

	zpt.run({
		root: document.body,
		dictionary: dictionary
	});

original-tags-sample.html

	<!DOCTYPE html>
	<html>
		<head>
		    <meta charset="utf-8">
		    <title>Some ZPT-JS examples</title>

		    <script src="original-tags-sample.js" defer></script>
		</head>
		<body>
		    <h1>Some expressions</h1>
		    <ol>
		        <li tal:content="user/name">xxx</li>
		    </ol>
		</body>
	</html>



