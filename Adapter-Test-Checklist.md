When implementing a new Juttle adapter, follow this checklist to make sure all recommended test cases are covered.

The end-to-end tests we will have in juttle-engine will attempt to exercise each adapter, but only with a single test per adapter, not covering different juttles and options; that level of functional testing is left to the adapter's unit tests.

Unit tests imply using a mock for the backend. Adapters are also encouraged to run integration tests against a real instance of the backend, ideally brought up as a docker container.

## From/to time interval handling

- [ ] Validate that you conform to [[Time-Range-Semantics]
- [ ] verify that `-from` is inclusive
- [ ] verify that `-to` is exclusive
- [ ] verify that `from :0: -to :now:` gets all stored data

## Live reads

If your adapter implements pseudo live as provided by the base class:

- [ ] live read using `-every`
- [ ] live read using `-lag`

If your adapter implements true live independently:

- [ ] test true live read

In both cases:

- [ ] test that you correctly move from historical to live with `-from :past-moment: -to :end:`. One way to do it is to feed data with monotonically increasing values, and validate that you get no gaps and no duplicates.

## Read Filters

The adapter should support these types of filters in `read`, or error out if any are not supported:

- [ ] match on field `fieldname = value` and `fieldname != value` for string, number, boolean, time (moments and durations)
- [ ] for numbers and time, `fieldname > value` (and >=, <, <=); don't allow math on strings and booleans
- [ ] nullness check `fieldname = null` or `fieldname != null`
- [ ] glob on field `fieldname ~ '*value*'`
- [ ] regex on field `fieldname ~ /value/`
- [ ] field value in list `fieldname in [ 'v1', 'v2']`
- [ ] full text search `'search string'`
- [ ] supported filter expressions combined with AND, OR, NOT

If adapter has a `-raw` mode, check that it's exclusive with read filters.

## Optimizations

Commonly optimized juttle expressions include:

- [ ] `reduce count(), count_unique()`
- [ ] `reduce avg(), min(), max(), sum()` - some adapters may optimize more exotic reducers too
- [ ] `reduce by`
- [ ] `reduce <reducer> by`
- [ ] `reduce -every [-on]`
- [ ] `head N`, `tail N`
- [ ] `sort`
- [ ] `uniq` maybe
- [ ] `keep` if [unblocked](https://github.com/juttle/juttle/issues/221)

Test for each optimization, covering optimized path and intentionally unoptimizing it and comparing results.

Details: for each optimization of Juttle procs/reducers that the adapter pushes to the backend for execution, write a test case with juttle that covers optimized behavior; the same juttle with `read -optimize false` or something like `put unoptimized = true` that will result in unoptimized execution; compare the results from both paths, they generally should match. If in some cases they don't match (for example, the backend does different rounding that Juttle runtime), set correct expectation in the test with a note explaining why.

- [ ] If there are no optimizations, have a couple of happy-path testcases, such as `read adapter | tail 2` and `read adapter | reduce count()`.

## Configuration

- [ ] Every configurable option for the adapter should be exercised by a test.

## Write path

If the adapter supports write, test writing points, then read them back to validate.

- [ ] happy path: write good points with default options
- [ ] if applicable: write good points with different non-default options
- [ ] negative: try to write bad points (lacking time, etc), get error.
- [ ] negative: try to write to bad destinations (table doesn't exist, etc), get error.

## Limits

The limit / scale testing is adapter specific. Consider:

- [ ] Reading a large number of points into memory (with paging, if supported)
- [ ] Reading with a high number of batch intervals
- [ ] Reduce by a field that has a large set of values (if optimized)
- [ ] Writing a large number of points to the adapter (with proper buffering)

These tests wouldn't be run every time in the set of unit tests, but can be combined into a nightly travis job, that loads a predefined large data set.
