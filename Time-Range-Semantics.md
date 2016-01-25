Many Juttle adapters have options for specifying time range of retrieved data (`-to`, `-from`, and `-last`). This document specifies their intended semantics.

Note that not all adapters currently adhere to this semantics. We intend to fix this soon.

## Concepts and Terminology

### Queries

Before diving into the options and their semantics, we need to clarify the underlying concepts and terminology. Most adapters have an underlying backend and retrieve data from it by allowing the user to specify a *query*. This query can have two portions: *historical* and *live*. The historical portion returns data already stored in the backend (think usual SQL query). The live portion returns data as they are received and stored by the backend (think logs produced by a server in real-time).

A query containing only the historical portion is commonly called a *historical query*. Similarly, a query containing only the live portion is called a *live query*. A query which contains both portions is called a *superquery*. Together, these are the three *query types*.

Some adapters may support only historical queries or only live queries. In this case they produce an error when a query containing an unsupported portion is specified.

Note the whole model is only conceptual, some adapters may actually not store any data at all but e.g. generate it on the fly. The important part is that they *behave* as if they did.

### Adapters

Adapter fall into one of two classes:

  * Adapters that typically deal with small, non-timestamped data (e.g. `file`, `http`). These are called *small data adapters*.
  * Adapters that typically deal with big, timestamped data (e.g. `elastic`, `influx`). These are called *big data adapters*.

Adapter class influences the semantics of the options which specify time range of retrieved data.

## Options

Time range of retrieved data (and implicitly query portions and a query type) can be specified using the following options:

Name    | Type     | Default | Description
------- | -------- | ------- | -----------
`-from` | moment   | (see below) | Return data with time greater or equal to the option value.
`-to`   | moment   | (see below) | Return data with time less than the option value.
`-last` | duration | —       | Return data with time greater or equal to `:now:` minus the option value and less than `:now:`.

Note that `-last <duration>` is just a syntax sugar for `-from :now: - <duration> -to :now:`.

The default values of `-from` and `-to` depend on the adapter class:

  * For small data adapters, the default for `-from` is `:beginning:` and the default for `-to` is `:end:`. This means that when neither of `-to`, `-from`, and `-last` is present, all data is read.
  * For big data adapters, the default for both `-from` and `-to` is `:now:`. In addition, at least one of `-from`, `-to`, and `-last` must be present. This avoids pathological semantics where not specifying any of these options would return no data because of the defaults.

There are few additional rules:

  * Either `-from`/`-to` or `-last` can be present. This avoids confusion about which option has a priority in case of conflicting values.
  * `-from` must be less or equal to `-to`. This avoids queries which will always return an empty result.

Together, the options specify query portions and thus a query type. Again, the semantics depends on the adapter class.

For small data adapters:

  * Historical portion of the query is `-from` until `-to`.
  * Live portion of the query is empty.

For big data adapters:

  * If `-to` is not `:end:`:
    * Historical portion of the query is `-from` until `-to`.
    * Live portion of the query is empty.
  * Else:
    * Historical portion of the query is `min(-from, :now:)` until `:now:`.
    * Live portion of the query is `max(-from, :now:)` until `-to`.

Note the above allows for:

  * Historical queries into the future, e.g. `-from :1h from now: -to :2h from now:`. This is useful e.g. if you store data about some future events.
  * Live queries starting in the future, e.g. `-from :1h from now: -to :end:`. This is useful e.g. if you don’t want to start alerting now but at some point in near future.

## Examples

Here are examples of various queries (readily convertible into test cases for various adapters):

### Small Data Adapter

```juttle
read adapter -from :2h ago: -to :1h ago: -last :1h:   // Error, all of -from/-to/-last present.
read adapter -from :1h ago: -to :2h ago:              // Error, -from > -to.

read adapter -from :1h ago: -to :1h ago:              // Historical query, returns empty data.
read adapter -from :2h ago: -to :1h ago:              // Historical query, returns 1 hour of data in the past.
read adapter -from :1h from now: -to :2h from now:    // Historical query, returns 1 hour of data in the future.
read adapter -from :1h ago:                           // Historical query, equal to -from :1h ago: -to :end:.
read adapter -to :1h from now:                        // Historical query, equal to -from :beginning: -to :1h from now:.
read adapter -last :1h:                               // Historical query, equal to -from :1h ago: -to :now:.
read adapter                                          // Historical query, equal to -from :beginning: -to :end:.
```

### Big Data Adapter
```juttle
read adapter                                          // Error, no -from/-to/-last.
read adapter -from :2h ago: -to :1h ago: -last :1h:   // Error, all of -from/-to/-last present.
read adapter -from :1h ago: -to :2h ago:              // Error, -from > -to.

read adapter -from :1h ago: -to :1h ago:              // Historical query, returns empty data.
read adapter -from :2h ago: -to :1h ago:              // Historical query, returns 1 hour of data in the past.
read adapter -from :1h from now: -to :2h from now:    // Historical query, returns 1 hour of data in the future.
read adapter -from :1h ago:                           // Historical query, equal to -from :1h ago: -to :now:.
read adapter -to :1h from now:                        // Historical query, equal to -from :now: -to :1h from now:.
read adapter -last :1h:                               // Historical query, equal to -from :1h ago: -to :now:.

read adapter -from :now: -to :end:                    // Live query, starts immediately.
read adapter -from :1h from now: -to :end:            // Live query, starts in 1 hour.
read adapter -to :end:                                // Live query, equal to -from :now: -to :end:

read adapter -from :1h ago: -to :end:                 // Superquery.
```