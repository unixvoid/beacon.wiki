Beacon uses gcfg (INI-style config files for go structs).
```
[beacon]
	port			= 8808
	tokensize		= 25
	tokendictionary = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
[redis]
	host			= "localhost"
	port			= 6379
```
The config uses some pretty sane defaults but the following fields are configurable:
- `[beacon]`
  - `port:`  the port the API listens on.
  - `tokensize:` the length of authorization string returned from the client
  - `tokendictionary:` the allowed characters that make up the client
    authentication string
- `[redis]`
  - `host:`  this is the ip and port that the redis backend is running on  
  - `password:`  password to the redis database