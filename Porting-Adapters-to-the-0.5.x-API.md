There were many changes in Juttle adapter API between versions 0.4.x and 0.5.x. This document describes these changes and documents steps you need to perform in order to update an adapter to the new version of the API.

## Global Changes

The adapter API is now consolidated and versioned, which requires several changes:

  * Use the `AdapterAPI` global variable to access the API instead of `require`-ing modules from the `juttle` package directly.

  * In unit tests, wrap toplevel `describe` blocks into `withAdapterAPI` block:

    ```javascript
    var withAdapterAPI = require('juttle/test').utils.withAdapterAPI;

    withAdapterAPI(() => {
        describe('...', () => {
            // ...
        });
    });
    ``` 

  * In integration tests, use `juttle_test_utils.configureAdapter` instead of manually registering an adapter. That is, replace code like this:

    ```javascript
    var adapters = require('juttle/lib/runtime/adapters');
    adapters.register('influx', /* config */);
    ```

    with code like this:

    ```javascript
    var juttle_test_utils = require('juttle/test').utils;
    
    juttle_test_utils.configureAdapter({
        influx: {
            path: path.resolve(__dirname, '..'),
            // config
        }
    });
    ```

## Package.json Changes

  * Remove juttle from `peerDependencies`.
  * Add `"juttleAdapterAPI": "^0.5.0"` to indicate compatibility.

## Base Class Changes

  * Both `AdapterRead` and `AdapterWrite` now implement basic option validation logic and check presence of adapter options automatically. To make this mechanism work, remove any custom logic that checked presence of options and override the `allowedOptions` and `requiredOptions` methods and return arrays listing the options:

    ```javascript
    static allowedOptions() {
        // Note: The commonOptions method is available only for AdapterRead.
        return AdapterRead.commonOptions().concat([ 'file', 'format', 'pattern' ]);
    }

    static requiredOptions() {
        return [ 'file' ];
    }    
    ```

    Note that `AdapterRead.commonOptions` was previously a getter.

  * Both `AdapterRead` and `AdapterWrite` now contain the `compileError` and `runtimeError` helper methods. Use them to throw exceptions instead of manually invoking functions or constructors from the `errors` module.

  * The `defaultTimeRange` in `AdapterRead` method was renamed to `defaultTimeOptions`. Adjust all the references.

  * It is now possible to signal that an adapter is done reading using an `eof` flag in `read` response  (instead of creating an infinite `JuttleMoment`). To use the new way, replace code like this:

    ```javascript
    return {
        points: points,
        readEnd: new JuttleMoment(Infinity)
    }
    ```

    with code like this:

    ```javascript
    return {
        points: points,
        eof: true
    }
    ```

## Filter AST Changes

There were many changes in the filter AST in order to clean it up. The following list assumes the adapter uses `ASTVisitor` to compile filters into native queries and only lists changes relevant for that case. There were also some other changes — see the [release page](https://github.com/juttle/juttle/releases/tag/v0.5.0) for details.

  * `ExpressionFilterTerm` nodes were removed from the AST and replaced with their children. Unless you do some special processing, delete the `visitExpressionFilterTerm` visitor method.

  * `SimpleFilterTerm` nodes which contain `StringLiteral` (and thus represent FTS) were replaced with structurally simpler `FulltextFilterTerm` nodes. And `SimpleFilterTerm` nodes which contain `FilterLiteral` (and thus represent embedded filter expression coming from an input) were replaced with the actual `FilterLiteral` AST (effectively inlining the literal).

    In practice, this means replacing code like this:

    ```javascript
    visitSimpleFilterTerm(node) {
        switch (node.expression.type) {
            case 'StringLiteral':
                // process FTS (the search term is in node.expression.value)

            case 'FilterLiteral':
                return this.visit(node.expression);

            default:
                throw new Error('Invalid node type: ' + node.expression.type + '.');
        }
    }
    ```

    with code like this:

    ```javascript
    visitFulltextFilterTerm(node) {
        // process FTS (the search term is in node.text)
    }
    ```

    Also, unless you do some special processing, delete the `visitFilterLiteral` visitor method.

  * Point fields are represented using dedicated `Field` nodes, not as `UnaryExpression` nodes with `"*"` as an operator and a `StringLiteral` with the field name as an expression.

    In practice, this means replacing code like this:

    ```javascript
    visitUnaryExpression(node) {
        switch (node.operator) {
            case 'NOT':
                // NOT processing

            case '*':
                // point field processing (field name is in node.expression.value)

            default:
                throw new Error('Invalid operator: ' + node.operator + '.');
        }
    }
    ```

    with code like this:

    ```javascript
    visitField(node) {
        // point field processing (field name is in node.name)
    }

    visitUnaryExpression(node) {
        if (node.operator === 'NOT') {
            // NOT processing
        } else {
            throw new Error('Invalid operator: ' + node.operator + '.');
        }
    }
    ```

  * `NumericLiteral` nodes were renamed to `NumberLiteral`. Rename the `visitNumericLiteral` visitor method to `visitNumberLiteral` and adjust any code that detects `NumericLiteral` nodes.

  * `RegularExpressionLiteral` nodes were renamed to `RegExpLiteral`. Rename the `visitRegularExpressionLiteral` visitor method to `visitRegExpLiteral` and adjust any code that detects `RegularExpressionLiteral` nodes.

  * The `value` property of `RegExpLiteral` nodes was renamed to `pattern`. Adjust the `visitRegExpLiteral` visitor method and any other code that processes these nodes.

  * The `expression` property of `UnaryExpression` nodes was renamed to `argument`. Adjust the `visitUnaryExpression` visitor method and any other code that processes these nodes.

## Filter Compiler Changes

Most adapters use a class derived from `ASTVisitor` to compile filters into native queries. It [didn’t provide that great API](https://github.com/juttle/juttle/issues/320), which lead to introduction of specialized `ASTVisitor` child, `StaticFilterCompiler`. This class has two important features:

  * All relevant `visit*` methods throw nice exception by default (instead of traversing the subtree). This means that if an adapter e.g. doesn’t support regular expressions, it can just omit implementation of `visitRegExpLiteral` in its visitor and everything will work nicely.

  * It contains a `featureNotSupported(node, feature)` helper method which produces nice exception describing that given `feature` is not supported. The method can be used to inform users about various unsupported constructs. For example, an adapter which supports just `==` and `!=` operators can do something like this:

    ```javascript
    visitBinaryExpression: function(node) {
        switch (node.operator) {
            case 'AND':
                // AND processing

            case 'OR':
                // OR processing

            case '==':
                // == processing

            case '!=':
                // != processing

            default:
                this.featureNotSupported(node, `the "${node.operator}" operator`);
        }
    }
    ```

It is recommended to convert the adapter to use `StaticFilterCompiler` as a base class and use the `featureNotSupported` method to inform users about unsupported constructs instead of throwing exception manually.

## Other Changes

  * The `RT-` and `JUTTLE-` prefixes were removed from error codes. The `-ERROR` suffix was also removed in cases where it was redundant. Update error codes of any Juttle errors the adapter throws.

  * The `SemanticPass#sa_expr` method no longer returns the AST. If you use it (typically in tests), replace code like this:

    ```javascript
    ast = semantic.sa_expr(ast);
    ```

    with code like this:

    ```javascript
    semantic.sa_expr(ast);
    ```