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
  port: 5432
}]
```

### 2. Config is an array (cannot override path)
- User writes:
```
[
{
  id: "default",
  host: 'local',
  port: 5432
},
{
  id: "prod",
  host: 'prodHost',
  port: 5432
}
]
```
- Adapter receives:
same as what user puts in above.

### 3. Multiple instances and path:
- User writes:
```
{ 
instances:[
  {
    id: "default",
    host: 'local',
    port: 5432
  },
  {
    id: "prod",
    host: 'local',
    port: 5432
  },
],
path: "path"
}
```
- Adapter receives:
```
[
  {
    id: "default",
    host: 'local',
    port: 5432
  },
  {
    id: "prod",
    host: 'local',
    port: 5432
  }
]
```

Errors before it hits adapter:
If there is no `id` value in any one config object (after `default` added to first/only object), throw.

The readme for adapters will only explicitly mention options 1 and 2.
