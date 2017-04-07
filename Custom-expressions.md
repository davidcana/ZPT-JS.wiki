### Custom expressions

ZPT-JS makes it easy to register custom expression managers. For example, we want to develop an expression manager that operates similarly to the `++` C operator. First we must implement the class (incExpression.js file):

    "use strict";

    var context = require( '../../../js/app/context.js' );
    var evaluateHelper = require( '../../../js/app/expressions/evaluateHelper.js' );
    var $ = require( 'jquery' );

    var IncExpression = function( varNameToApply ) {

        var varName = varNameToApply;

        var evaluate = function( scope ){

            var value = scope.get( varName );

            if ( ! evaluateHelper.isNumber( value ) ) {
                throw 'Error trying to inc number, not a number!';
            }

            scope.set( varName, ++value, true );

            return value;
        };

        return {
            evaluate: evaluate
        };
    };

    IncExpression.removePrefix = true;
    IncExpression.getPrefix = function() {
        return '++' + context.getConf().expressionSuffix;
    };
    IncExpression.getId = IncExpression.getPrefix;

    IncExpression.build = function( string ) {
        return new IncExpression( string.trim() );
    }

    module.exports = IncExpression;

Don't forget to register that class!

    var expressionBuilder = require( '../../../js/app/expressions/expressionBuilder.js' );
    var IncExpression = require( './incExpression.js' );

    expressionBuilder.register( require( IncExpression ) );
