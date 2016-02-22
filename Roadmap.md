## Planned Releases

There will be intermediate releases about every 2 weeks, see [[Releases]].

The nearest release is planned out, with headline features linked to specific GitHub issues.

For 1.0 and beyond, run this [waffle query for "idea" issues](https://waffle.io/juttle/juttle?label=idea).

## Release 2016.4

Goals for the 4th release of 2016 (due around 2/23).

#### Initial experience
- [ ] Improve user experience with juttle-viewer (file browsing, etc)
- [ ] Help and workarounds for npm install pitfalls

#### Debuggability
- better debugging and error reporting in juttle-viewer:
   + [ ] debug logging [juttle-viewer#7](https://github.com/juttle/juttle-viewer/issues/7)
   + [ ] better error reporting [juttle-viewer#8](https://github.com/juttle/juttle-viewer/issues/8)
- debuggability of juttle-engine:
   + [x] control debug logging with environment variables [juttle#373](https://github.com/juttle/juttle/issues/373) and [juttle-service#23](https://github.com/juttle/juttle-service/issues/23)

#### Adapters
- [ ] achieve uniformity of experience across adapters [#84](https://github.com/juttle/juttle/issues/84)
- [x] adapter api versioning [#367](https://github.com/juttle/juttle/issues/367)
- [x] publish example adapter template [#368](https://github.com/juttle/juttle/issues/368)
- [ ] allow adapters to publish their stdlib modules [#325](https://github.com/juttle/juttle/issues/325)
- more tests and code coverage (see Quality)
- [ ] http pagination with -offset/-step [#195](https://github.com/juttle/juttle/issues/195)

#### Juttle Core 
- [x] switch to ES6 classes [#341](https://github.com/juttle/juttle/issues/341)
- [x] filter API [#319](https://github.com/juttle/juttle/issues/319)
- [ ] nested points full support incl. `reduce by a.b.c` [#135](https://github.com/juttle/juttle/issues/135)
- [x] `-every` supported through the flow graph [#52](https://github.com/juttle/juttle/issues/52), 
- [x] `-every` supported in all procs [#53](https://github.com/juttle/juttle/issues/53)
- [x] scheduler implementation [#167](https://github.com/juttle/juttle/issues/167)

#### Embedded Juttle
- [x] Make it more official

#### Quality
- bug fixing, see [query for assigned bugs](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Ajuttle+label%3Abug+label%3Aassigned)
- [ ] docs: resurrect the tutorial [#77](https://github.com/juttle/outrigger/issues/77)
- [ ] add nightly integration tests [juttle-engine#3](https://github.com/juttle/juttle-engine/issues/3)
- [ ] run adapter unit tests against latest juttle versions [juttle-engine#4](https://github.com/juttle/juttle-engine/issues/4)
- [ ] add code coverage to all supported adapters [juttle-engine#8](https://github.com/juttle/juttle-engine/issues/8)
- [x] moar adapter tests for elastic [elastic#88](https://github.com/juttle/juttle-elastic-adapter/issues/88) 
- [ ] more adapter tests after auditing existing tests with code coverage reports
- for next release:
   + [demo tests](https://github.com/juttle/outrigger/issues/78)
   + [expand app tests](https://github.com/juttle/outrigger/issues/66)


## 1.0 Release

Goal: Late spring 2016

The Juttle language will be declared "1.0" as a signal to the community that we believe it to be ready for use. We will be committing to supporting the semantics and syntax of the language so this would imply some stability and backwards compatibility.

### Headline Features

#### Juttle
- [ ] flow control fully integrated and tested [#167](https://github.com/juttle/juttle/issues/167) + followup
- [ ] easier handling of batch / -every through the flowgraph [#52](https://github.com/juttle/juttle/issues/52), [#53](https://github.com/juttle/juttle/issues/53)
- [ ] finalize core modules (Object, Array, Date etc) [#58](https://github.com/juttle/juttle/issues/58)
- [ ] finalize standard library [#219](https://github.com/juttle/juttle/issues/219)
- [ ] support time series math across streams [#220](https://github.com/juttle/juttle/issues/220)
- [ ] optimize `keep` [#221](https://github.com/juttle/juttle/issues/221)
- [ ] plan for handling the variety in regular expression dialects in Juttle [#222](https://github.com/juttle/juttle/issues/222)
- [ ] generalize filter expressions [#57](https://github.com/juttle/juttle/issues/57)
- [ ] support inputs with -juttle and cascading dependencies [j#148](https://github.com/juttle/juttle/issues/148), [o#28](https://github.com/juttle/outrigger/issues/28)
- [ ] refactoring: split out points-parser, stoke, stochastic, remove pub/sub
- [ ] fix juttle bugs: correctness, "WTF", P3

#### Adapters
- [ ] pseudo live read in adapters: elastic [#52](https://github.com/juttle/juttle-elastic-adapter/issues/52), sql, influx, graphite, http [#66](https://github.com/juttle/juttle/issues/66)
- [ ] true live read in adapters such as twitter, kinesis, kafka (to add by user demand)
- [ ] cassandra adapter: `read cassandra` with filtering on primary and secondary keys and -timeField [#223](https://github.com/juttle/juttle/issues/223)
- [ ] Spark integration (experimental)

#### Outrigger
- [ ] outrigger: embedding of charts
- [ ] outrigger: app UX improvements
- [ ] outrigger: work out access to juttle files
- [ ] juttled: node.js server process exposing the juttle engine over a REST API, separate from outrigger app 

#### Quality

- [ ] test coverage: limits testing in juttle and adapters
- [ ] docs: contribution guidelines, governance model, conventions, etc

## Beyond 1.0

This is the collection of ideas and features that we explicitly are deciding to NOT gate the 1.0 release on:

- [ ] Implement runtime in a language other than node.js (i.e. spark)
- [ ] Distribute juttle computation across multiple hosts in a cluster
- [ ] Superquery across multiple sources (e.g. elastic & kafka)
- [ ] Optimization on non-linear flowgraphs
- [ ] Change compiler to not do a double eval
- [ ] Support for other charting frameworks in outrigger
- [ ] First class flowgraphs
- [ ] Orestes project and backend