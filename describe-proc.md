## describe proc

### Use case

1. A person with no knowledge or access to the schema of a data store can still explore data using juttle.
2. A person with knowledge of the schema of a data store finds it simple to look up meta information so that they can construct juttles.

### Resulting information

- Any information that one cannot get from `read adapter-name | head 10`.

Adapter-specific brainstorm:

SQL:
- table names and column names which belong to each table. Possibly add indexes to table point or separate. 
```json 
{table: table1, username: string, email: string, age: integer}, {table: table1, username: string, email: string, age: integer}
```

OpenTSDB:
- list of all metric names like `df.bytes.used`, `host.cpu.load` in the following format:
```json 
{0 : "df", 1: "bytes", 2:"used"}
{0 : "df", 1:"bytes", 2: "saved"}
{0 : "host" 1:"cpu" 2:"load"}
```

### Usage 

Juttle usage: `describe postgres` with possible options completely unique to the adapter if there are any at all. Filters should be unoptimized as if using a pipe: `| filter username = "string"`.

### Implementation

Follow the strategy of read as closely as possible throughout the juttle lib.