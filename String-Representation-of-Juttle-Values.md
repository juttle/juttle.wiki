This document describes the design and implementation of string representation of Juttle values.

## Scope and Requirements

There are several contexts in which one needs to represent Juttle values as strings, the most prominent being:

  * String interpolation
  * View output
  * Error messages
  * Keys of JavaScript objects that map values to some other data

These situations come with different requirements. In string interpolation or view output we care mostly about the result being human-readable and that it blends into the surrounding context. In error messages, we care about readability too, but in addition we want to be precise and distinguish e.g. between `null` (a special value) and `"null"` (a string). In case of object keys, we don’t actually care about the representation at all as long as distinct values (as determined by the `==` operator) have different string representation.

## Design

It’s clear that all the requirements can’t be satisfied with just one string representation. For example, the requirement for human-readability and blending into context naturally leads to strings being represented without quotes, while the requirement for precision leads to the exact opposite. For this reason, Juttle defines two operations to obtain string representation of a Juttle value:

  * **`toString`** — produces a “natural”, human-readable representation
 
  * **`inspect`** — produces more precise representation, which corresponds to literal syntax for given value (except for filters, which don’t have literals) and guarantees uniqueness for distinct values

String interpolation and view output use `toString`, error messages and object keys use `inspect`.

Here is an output of both operations for selected example values:

Value | `toString` | `inspect`
----- | ---------- | ---------
`null` | `null` | `null`
`true` | `true`  | `true`
`false` | `false`  | `false`
`5` | `5` | `5`
`Infinity` | `Infinity` | `Infinity`
`NaN` | `NaN` | `NaN`
`""` | (empty string) | `""`
`"abcd"` | `"abcd"` | `"abcd"`
`/(?:)/`[<sup>1</sup>](#fn1)  | `/(?:)/`  | `/(?:)/`
`/abcd/` | `/abcd/` | `/abcd/`
`:2015-01-01T00:00:05:` | `2015-01-01T00:00:05.000Z` | `:2015-01-01T00:00:05.000Z:`
`:5 seconds:` | `00:00:05.000` | `:00:00:05.000:`
`a < 5`[<sup>2</sup>](#fn2) | `a < 5` | `filter(a < 5)`
`[]` | `[]` | `[]`
`[ 1, 2, 3 ]` | `[ 1, 2, 3 ]` | `[ 1, 2, 3 ]`
`[ "abcd", :5 seconds: ]` | `[ "abcd", :00:00:05.000: ]` | `[ "abcd", :00:00:05.000: ]`
`{}` | `{}` | `{}`
`{ a: 1, b: 2, c: 3 }` | `{ a: 1, b: 2, c: 3 }` | `{ a: 1, b: 2, c: 3 }`
`{ a: "abcd", b: :5 seconds: }` | `{ a: "abcd", b: :00:00:05.000: }` | `{ a: "abcd", b: :00:00:05.000: }`

Both representations are the same except for strings, dates, durations and filters, where the requirement for precision kicks in for `inspect`.

Arrays and objects are an interesting case. While logically it would make sense for `toString` to represent values inside arrays and objects using a recursive call of itself, the result would be confusing (e.g an array of 3 empty strings would be represented as `[  , ,  ]`). It makes more sense to use `inspect` representation in this case and — in fact, the whole `toString` operation on arrays and object can just delegate to `inspect`.

Note that while `inspect` guarantees unique representation of distinct values, its use for object keys feels little bit unnatural (as opposed e.g. to some binary serialization format). This is the cost for not introducing yet another representation. But it may be that we won’t have this problem too long if Node.js adopts [`Map`](https://developer.mozilla.org/cs/docs/Web/JavaScript/Reference/Global_Objects/Map) soon.

## Technical Details

Both operations are implemented as functions in [`values.js`](https://github.com/juttle/juttle/blob/master/lib/runtime/values.js).

## See Also

Many languages have a similar duality of string representation:

  * Ruby has [`to_s`](http://ruby-doc.org/core-2.3.0/Object.html#method-i-to_s) and [`inspect`](http://ruby-doc.org/core-2.3.0/Object.html#method-i-inspect).
  * Python has [`str`](https://docs.python.org/3.5/library/functions.html#func-str) and [`repr`](https://docs.python.org/3.5/library/functions.html#repr).
  * JavaScript has [`toString`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Object/toString) and [`toSource`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toSource) (in some implementations).

This design draws most inspiration from Ruby.

---

<a name="fn1"><sup>1</sup> This is an empty regular expression literal. It can’t be written as `//` because it would always be parsed as a comment.

<a name="fn2"><sup>2</sup> This is actually invalid Juttle syntax as there are no filter literals in Juttle. At the moment, one can’t create filter values, but it should be possible to do so soon using the `filter` input.