This roadmap covers all of juttle-engine projects, not only the juttle core.

## Planned Releases

There will be intermediate releases about every 2 weeks, see [[Releases]].

The nearest release is planned out, with headline features linked to specific GitHub issues.

For 1.0 and beyond, run this [waffle query for "idea" issues](https://waffle.io/juttle/juttle?label=idea).

To see open bugs, run [waffle query for "bug" issues](https://waffle.io/juttle/juttle?label=bug).

## Release 2016.7

Goals for the 7th release of 2016 (due around 04/05).

#### Juttle Core
- [ ] nested points full support incl. `reduce by a.b.c`, `sort a.b` [#135](https://github.com/juttle/juttle/issues/135)
- [ ] `-every` supported in all procs [#53](https://github.com/juttle/juttle/issues/53)
- [ ] proper inputs [#148](https://github.com/juttle/juttle/issues/148), [#558](https://github.com/juttle/juttle/issues/558)
- [ ] fix `++` and `--` [#632](https://github.com/juttle/juttle/issues/632)
- [ ] batch timestamps/intervals [#123](https://github.com/juttle/juttle/issues/123), [#523](https://github.com/juttle/juttle/issues/523), [#617](https://github.com/juttle/juttle/issues/617)
- [ ] scheduler implementation [#167](https://github.com/juttle/juttle/issues/167)
- [ ] stdlib testing/cleanup and surface the prediction module [#638](https://github.com/juttle/juttle/issues/638)
- [ ] CLI should log at warning level, and send errors/warnings to stderr [#636](https://github.com/juttle/juttle/issues/636), [#637](https://github.com/juttle/juttle/issues/637)
- [ ] add annotate stdlib sub [#466](https://github.com/juttle/juttle/issues/466)

#### Viewer
- [ ] expose debug logging [juttle-viewer#7](https://github.com/juttle/juttle-viewer/issues/7), [juttle-engine#30](https://github.com/juttle/juttle-engine/issues/30)
- [ ] release the in-browser editor

#### Adapters
- [ ] include [splunk](https://github.com/juttle/juttle-splunk-adapter) adapter in juttle-engine build
- [ ] include [google analytics](https://github.com/juttle/juttle-ga-adapter) adapter in juttle-engine build

#### Juttle-viz
- [ ] bug fixing [#84](https://github.com/juttle/juttle-viz/issues/84), [#28](https://github.com/juttle/juttle-viz/issues/28), [#4](https://github.com/juttle/juttle-viz/issues/4)

#### Docs/Demos
- [ ] add wiki on how to dashboard (wiki), add -row/-col to view docs as each view params
- [ ] add doc on using stdlib
- [ ] moar demos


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