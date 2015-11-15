
# Response

Every command can expect a response from Trustline token

Reponse layout looks like commnand layout:
- Every command has a header with a specific id and arg_size
- Some command have an optional argument which size is described in Reponse Header

## Layout

```
struct Response {
  struct Header {
    uint8_t id;
    uint8_t arg_size;
  };

  Header  hdr;
  uint8_t arg[100];
};


|---------------------------------------------------|
|                      Reponse                      | High level picture
|---------------------------------------------------|
|          Response.Hdr         |   Response.arg    | C/C++ structure access
|---------------------------------------------------|
|      id       |    arg_size   |      arg          |
|---------------|---------------|-------------------|
|     1 byte    |    1 byte     | up to 100  bytes  | payload size info
|---------------------------------------------------|
|      0        |     1         |2               101| Offsets
|---------------------------------------------------|
```


## Identifiers

Identifier | Description
-----------|------------
0          | Ok
1          | Pair with device first
2          | Device already paired
3          | Bad authentication
4          | Invalid command
5          | Invalid password
6          | Message
7          | Invalid argument
