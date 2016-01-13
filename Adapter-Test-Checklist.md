When implementing a new Juttle adapter, follow this checklist to make sure all recommended test cases are covered.

The end-to-end tests we will have using outrigger will attempt to exercise each adapter, but only with a single test per adapter, not covering different juttles and options; that level of functional testing is left to the adapter's unit tests.

## From/to time interval handling

- [ ] verify that `-from` is inclusive
- [ ] verify that `-to` is exclusive
- [ ] verify that `from :0: -to :now:` gets all stored data
- [ ] test that you correctly move from historical to live with `-from :past-moment: -to :future-moment:` (or `-to :forever:`). One way to do it is to feed data with monotonically increasing values, and validate that you get no gaps and no duplicates.

## Optimizations

- [ ] Test for each optimization, covering optimized path and intentionally unoptimizing it and comparing results.

Details: for each optimization of Juttle procs/reducers that the adapter pushes to the backend for execution, write a test case with juttle that covers optimized behavior; the same juttle with addition of something like `put unoptimized = true` that will result in unoptimized execution; compare the results from both paths, they generally should match. If in some cases they don't match (for example, the backend does different rounding that Juttle runtime), set correct expectation in the test with a note explaining why.

- [ ] If there are no optimizations, have a couple of happy-path testcases, such as `read adapter | tail 2` and `read adapter | reduce count()`.

## Configuration

- [ ] Every configurable option for the adapter should be exercised by a test.

## Limits

The limit / scale testing is adapter specific. Consider:

- [ ] Reading a large number of points into memory (with paging, if supported)
- [ ] Reading with a high number of batch intervals
- [ ] Reduce by a field that has a large set of values (if optimized)
- [ ] Writing a large number of points to the adapter (with proper buffering)

These tests wouldn't be run every time in the set of unit tests, but can be combined into a nightly travis job, that loads a predefined large data set.
