# Project Juttle Coding Conventions for JavaScript

### Why bother?

From Wikipedia's entry on [Coding Conventions](http://en.wikipedia.org/wiki/Coding_conventions#Software_maintenance "Link to Wikipedia Entry"):

* 40%-80% of the lifetime cost of a piece of software goes to maintenance.
* Hardly any software is maintained for its whole life by the original author.
* Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.

This document outlines a set of guidelines for formatting, naming, and style that should be followed for all JavaScript code in the Juttle Project.

Wherever it is pragmatically possible, these conventions are enforced using eslint rules.

### Filenames

* Prefer lowercase filenames
* Separate words with -
* Derive the name of the file from the main object or function it provides. e.g.
    * `reduce.js` reduce proc implementation
    * `validate-options.js` option validation module
    * `application-registry.js` class ApplicationRegistry

### Whitespace

* Use 4-space indentation. **DO NOT USE TABS. EVER.**
* Avoid trailing whitespace or unnecessary whitespace on blank lines
* No fixed right-hand limit on line length, but be reasonable
* In object literals, there should be no spaces before the : and exactly one space after, e.g.:

```
{
    good: '1 space after :',
    bad : 'unnecessary space before :'
    ugly:      '> 1 space after :'
}
```

* Use one space surrounding the = in variable assignments, e.g.:

```
var good = '1 space';
var bad='no spaces';
var ugly    = 'extra spaces';
```

* Don't put a space between a function name and the (, but have one between the ) and the {

```
function good(x, y) {...}
function bad (x, y) {...}
function ugly(x, y){...}
```

* Separate parameter lists in function declarations and calls with a single space after each , e.g.:

```
function good(x, y, z) {...}
function bad(x,y,z) {...}

good(1, 2, 3);
bad(1,2,3);
```

### Capitalization

* In general, camelCase is preferred, but it's ok to use underscores for variable or function names. Specifically:
    * ClassNamesLikeThis
    * functionNamesLikeThis or function\_names\_like\_this
    * methodNamesLikeThis or method\_names\_like\_this
    * variableNamesLikeThis or variable\_names\_like\_this
    * CONSTANT\_VALUES\_LIKE\_THIS

* A member variable or method of a class should be considered "private" (i.e. should only be used by the class itself) if it is prefixed with an \_.

### Conditionals and loops

* For a one-line conditional, place the condition on the first line
  and statements on the next line, use a cuddled open brace '{' on the
  conditional lines, and align the closing brace to the opening statement:

```
if (myVar === expected) {
    console.log('something expected happened');
} else {
    console.error('something unexpected happened');
}
```

* No conditionals without braces:

```
if (something) console.log('never do this');
```

* Always include a space between `if`, `for`, or `while` and the `(` and between `)` and `{`

```
while (something) { console.log("good"); }
while(something) { console.log("bad"); }
while(something){console.log("ugly");}
```

* For multi-line conditionals, pull the { onto its own line aligned with `if`:

```
if ((myVar === expected) ||
    (otherVar > someOtherValue) ||
    (thirdVar != 'something for the third var'))
{
    console.log('something expected happened');
} else {
    console.error('something unexpected happened');
}
```

### String literals

* Use single quotes for all string literals.
* Avoid multi-line string literals continued with the '\' character.
    * It's not standard ECMAScript - browser behavior varies.
    * Whitespace after slash can result in hard to find errors.
* Use ES6 [template strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/template_strings) as opposed to manual concatenation

### Classes and Objects

* Prefer [ES6 classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) over manual prototype construction
* Avoid [get](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get) / [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set) functions since they unexpectedly hide potential side-effects
* Feel free to use [shorthand properties]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer) in object initializers
* Never modify native builtin prototypes, e.g. `Object.prototype` and `Array.prototype` since everyone expects the builtins to act as documented, don't change that.

### Variables

* Always declare variables, preferably using `const` or `let` as opposed to `var`.
* Define only 1 variable per var statement.

### Functions

* Name your functions for informative stack traces.
* Nested functions are allowed.
* Don't declare functions in blocks (not standard ECMAScript and
  implementations vary)
* Try to avoid declaring functions in loops (can't be optimized)


### Closures

* Prefer [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) to bind `this` to a callback:

```
setTimeout(() => {
    console.log("timeout fired");
    if (somethingHappened) {
        this.doSomething();
    }
}, 1000);
```

### Promises

* Use [bluebird](https://github.com/petkaantonov/bluebird) as the promises implementation
* Use separate `.catch` or / `.fail` handlers rather than passing two arguments to `.then`
* Start a new line for each step in the handler chain rather than cuddling the call on a previous line
* Don't use deferreds unless truly necessary, a.k.a. [the deferred anti-pattern](https://github.com/petkaantonov/bluebird/wiki/Promise-anti-patterns#the-deferred-anti-pattern)
* When rejecting a promise, always use an `Error` object.
* Chained promises should not be indented an extra level:

```
something()
.then(function() {
    return something_else();
})
.catch(function(err) {
    return handle_error_and_continue(err);
})
.then(function() {
    return a_third_thing();
});
```

### Literals

* Instantiate arrays and objects with literals rather than constructors:

```
var ary = []; // good
var obj = {}; // good
var ary = new Array(val); // bad
var obj = new Object(); // bad
```

### Comments

* Both `//` and `/* .. */` style comments are supported
* Prefix lines of a long comment block with `*`

### Array iteration

* Any of the following styles for array iteration are OK, including the use of _ functions even when a builtin exists:

```
for (var i = 0; i < array.length; ++i) { ... }
array.forEach((element) => { ... });
_.each(array, (element) => { ... });
```

* Don't use the following since it can pick up other properties on the instance that aren't the actual array elements:

```
for (var element in array) { ... } /* BAD */
```

* Avoid the `_(object).each((element => { ... })` syntax

### Equality

* Always use `===` as opposed to `==`
    * Remember that `[]`, `{}` and `'0'` are all truthy.
    * Be aware that JavaScript has
       [amusing edgecases](https://www.destroyallsoftware.com/talks/wat "Watch this video") with types and type conversion.

### Module Exports

* Construct module exports at the end of a file.
* When a file defines a class, export the class itself rather than an object containing the class:

```
class GoodStyle { ... }
module.exports = GoodStyle;
```

```
class BadStyle { ... }
module.exports = {
    BadStyle: BadStyle
};
```

### Enforcement and Broken Windows

* When coming across code that doesn't follow the conventions, it makes sense to fix the ["broken windows"](http://en.wikipedia.org/wiki/Broken_windows_theory) with the following caveats:
    * Be respectful of others' styles.
    * Any formatting changes with no side-effects should always be done in separate commits that are appropriately commented.

### Be Consistent

Even within these guidelines there is room for individual interpretation and style, so when editing code, always follow the style around you. From the [Google Style Guide](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml):

* When editing code, look at the code and determine its style. If they use spaces around all their arithmetic operators, you should too. If their comments have little boxes of hash marks around them, make your comments have little boxes of hash marks around them too.

* The point of having style guidelines is to have a common vocabulary of coding so everyone concentrates on what you're saying rather than on how you're saying it. We present global style rules here so people know the vocabulary, but local style is also important. If code you add to a file looks drastically different from the existing code around it, it throws readers out of their rhythm when they go to read it. Avoid this.
