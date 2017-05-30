ZPT-JS uses [Grunt](http://gruntjs.com/) as task runner tool. If you want to modify and rebuild ZPT-JS the next command lines are useful:

    $ grunt browserify        // Build all test js files; also build a standalone version
    $ grunt browserify:[file] // Build a single js file; use 'standalone' to build a standalone version
    $ npm run start           // Run a beefy server to make it easy to test ZPT-JS without browserifying by hand
    $ grunt compress          // Compress files and folders of this project into dist/zpt_yyyy-mm-dd_hhmm.tar.gz

ZPT-JS uses [QUnit](https://qunitjs.com/) as testing framework. For testing ZPT-JS open `test/index.html` with your favourite browser.