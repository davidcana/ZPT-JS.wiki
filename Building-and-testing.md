JSPT uses [Grunt](http://gruntjs.com/) as task runner tool. If you know how a Grunt project works you can skip this chapter.

If you want to modify and rebuild JSPT the next command lines are useful:

    grunt concat    // Concatenate all scripts in the scripts sub-directory into a single script called dist/jspt.js
    grunt uglify    // Create a file within dist/jspt.min.js that contains the result of minifying the JavaScript files
    grunt compress  // Compress files and folders of this project into dist/jspt_yyyy-mm-dd_hhmm.tar.gz


JSPT uses [QUnit](https://qunitjs.com/) as testing framework. For testing JSPT open test/index.html with your favourite browser.