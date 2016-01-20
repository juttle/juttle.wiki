## Planned Releases

- [x] [0.1 Initial Release](#initial-release-0.1)
- [ ] [0.4 Real Dataflow Release](#real-dataflow-release-0.4)
- [ ] [1.0 Release](#1.0-release)
- [Beyond 1.0](#beyond-1.0)

There will be intermediate releases about every 2 weeks, see [[Releases]].

The nearest release is planned out, with headline features linked to specific GitHub issues.

For 1.0 and beyond, run this [waffle query for "idea" issues](https://waffle.io/juttle/juttle?label=idea).

## Initial Release (0.1)

Done at Xmas 2015. Followed by 0.2 and 0.3 incremental releases.

### Headline Features

- [x] juttle: language core and CLI for interactive Juttle development
- [x] juttle-viz: charts library
- [x] outrigger: local development environment for juttle
- [x] bultin sources: file, http, emit, stochastic
- [x] external backends: elastic (logstash), influx, graphite, sqlite, postgres, twitter

## Real Dataflow Release (0.4)

Goal: January 2016

The next big milestone after the initial release would take our existing core and add the necessary bits to make it a respectable dataflow computation model. Specifically this would implement the scheduler and flow control model described in [Juttle Timing Model](https://github.com/juttle/juttle/issues/167) and integrate true live sources that use that model.

### Headline Features

#### Juttle
- [ ] adapter common refactoring (proc.source base class and ref) [#66](https://github.com/juttle/juttle/issues/66), [#67](https://github.com/juttle/juttle/issues/67)
- [ ] start on live read support in adapters (depends on above)
- [ ] Flow control and scheduler model coordinating sources and sinks [#167](https://github.com/juttle/juttle/issues/167)
- [ ] FTS operator [#156](https://github.com/juttle/juttle/issues/56)
- [ ] support for points with structure (arrays, objects) [#55](https://github.com/juttle/juttle/issues/55)

#### Adapters
- [ ] elastic adapter: support live [#52](https://github.com/juttle/juttle-elastic-adapter/issues/52)
- [ ] http adapter: 
   - time filtering [#194](https://github.com/juttle/juttle/issues/194), 
   - paging with -offset/-step [#195](https://github.com/juttle/juttle/issues/195), 
   - http -listen mode [#111](https://github.com/juttle/juttle/issues/111)
- [ ] s3 adapter (new): `read s3` and `write s3` with configurable credentials [#196](https://github.com/juttle/juttle/issues/196)
- [ ] redis adapter: TBD improvements
- [ ] opentsdb adapter (new)

#### Outrigger
- [ ] outrigger: high level goal to plan for "production" model [#31](https://github.com/juttle/outrigger/issues/31)
- [ ] outrigger: error reporting [#29](https://github.com/juttle/outrigger/issues/29)
- [ ] outrigger: file browsing [#76](https://github.com/juttle/outrigger/issues/76)
- [ ] outrigger: in-browser editor [#30](https://github.com/juttle/outrigger/issues/29) and juttle viewer [#59](https://github.com/juttle/outrigger/issues/59)
- [ ] outrigger: bundle / hot reload
- [ ] outrigger: support full set of inputs [#27](https://github.com/juttle/outrigger/issues/27), [#28](https://github.com/juttle/outrigger/issues/28)
- [ ] outrigger: containerized for easy demos [#20](https://github.com/juttle/outrigger/issues/20)

#### Quality
- [ ] docs: resurrect the tutorial [#77](https://github.com/juttle/outrigger/issues/77)
- [ ] examples: provide a good set of demo-style examples [#15](https://github.com/juttle/outrigger/issues/15)
- [ ] test coverage: 
   - docker-based app tests [#12](https://github.com/juttle/outrigger/issues/12), [#66](https://github.com/juttle/outrigger/issues/66), 
   - demo tests [#78](https://github.com/juttle/outrigger/issues/77), 
   - juttle-viz tests [#16](https://github.com/juttle/juttle-viz/issues/16), [#11](https://github.com/juttle/juttle-viz/issues/11)

We expect more incremental releases between 0.4 and 1.0.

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
- [ ] refactoring: move to ES6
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