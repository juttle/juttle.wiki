Here are all the options for users to config their adapters (I think all of these should be accepted):

### 1. Config may be an object.
- User writes:
```
{
  host: 'local',
  port: 5432,
  path: 'optional'
}
```
- Adapter receives:
```
[{
  id: "default,
  host: 'local',
  port: 5432,
  path: 'optional'
}]
```

### 2. Config is an array
- User writes:
```
[
{
  id: "default",
  host: 'local',
  port: 5432,
  path: 'optional'
},
{
  id: "prod",
  host: 'prodHost',
  port: 5432,
  path: 'optional'
}
]
```
- Adapter receives:
same as what user puts in above.

### 3. Indicate a path or other globals:
- User writes:
```
{ 
instances:[
  {
    id: "default",
    host: 'local',
    path: 'optional'
  },
  {
    id: "prod",
    host: 'local',
    path: 'optional'
  },
],
port: 5432,
path: "path"
}
```
- Adapter receives:
```
[
  {
    id: "default",
    host: 'local',
    port: 5432,
    path: 'optional'
  },
  {
    id: "prod",
    host: 'local',
    port: 5432,
    path: 'optional'
  }
]
```
Notice that port was exported to all config objects. Any key besides `path` will be applied to all config objects before it is sent to adapters. 

Errors before it hits adapter:
If there is no `id` value in any one config object (after `default` added to first/only object), throw.

The readme for adapters will only explicitly mention options 1 and 2.
