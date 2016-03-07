## Planned Releases

There will be intermediate releases about every 2 weeks, see [[Releases]].

The nearest release is planned out, with headline features linked to specific GitHub issues.

For 1.0 and beyond, run this [waffle query for "idea" issues](https://waffle.io/juttle/juttle?label=idea).

## Release 2016.5

Goals for the 5th release of 2016 (due around 03/07).

#### Viewer
- [ ] save inputs [juttle-viewer#34](https://github.com/juttle/juttle-viewer/issues/34)
- [x] new layout [juttle-viewer#33](https://github.com/juttle/juttle-viewer/issues/33)
- [ ] control to stop program [juttle-viewer#23](https://github.com/juttle/juttle-viewer/issues/23)
- [ ] entry page: no big black screen [juttle-viewer#35](https://github.com/juttle/juttle-viewer/issues/35)
- [ ] expose debug logging [juttle-viewer#7](https://github.com/juttle/juttle-viewer/issues/7)

#### Adapters
- [ ] port to juttle API v0.5
- [ ] config consistency [#84](https://github.com/juttle/juttle/issues/84)
- [ ] allow adapters to publish their stdlib modules [#325](https://github.com/juttle/juttle/issues/325)

#### Juttle Core 
- [ ] switch to bluebird3
- [ ] get rid of peerDependency (to be done in 2016.4 release)
- [ ] proposal for `describe <adapter>` to get schema/metadata info [#482](https://github.com/juttle/juttle/issues/482)
- [ ] nested points full support incl. `reduce by a.b.c` [#135](https://github.com/juttle/juttle/issues/135)
- [ ] `-every` supported in all procs [#53](https://github.com/juttle/juttle/issues/53)
- [ ] scheduler implementation [#167](https://github.com/juttle/juttle/issues/167)
- [ ] add annotate stdlib sub [#466](https://github.com/juttle/juttle/issues/466)

#### Juttle-viz
- [ ] view markdown [juttle-viz#62](https://github.com/juttle/juttle-viz/issues/62)

#### Quality
- bug fixing, see [query for assigned bugs](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Ajuttle+label%3Abug+label%3Aassigned)
- [ ] add nightly integration tests [juttle-engine#3](https://github.com/juttle/juttle-engine/issues/3)
- [ ] run adapter unit tests against latest juttle versions [juttle-engine#4](https://github.com/juttle/juttle-engine/issues/4)
- [ ] add code coverage to adapters: opentsdb, aws, gmail [juttle-engine#8](https://github.com/juttle/juttle-engine/issues/8)
- [ ] more adapter tests after auditing existing tests with code coverage reports

#### Docs/Demos
- [ ] resurrect the tutorial [juttle-engine#53](https://github.com/juttle/juttle-engine/issues/53)
- [ ] add wiki on how to dashboard (wiki), add -row/-col to view docs as each view params
- [ ] add doc on using stdlib
- [ ] make a demo with github-based dataset for elastic search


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