This library allows to simplify internet requests, to serialize Lua tables as POST-data, to perform URL-safe encoding, to instantly download or run files on HDD.

### internet.**request**(*string* url[, *string* postData, *table* headers]): *string* or *nil* result, *boolean* reason

Checks if any component with given `name` is available in computer environment:

```lua
internet.request("http://httpbin.org/ip")
internet.request("http://httpbin.org/post", "My POST data", {
	["My header name"] = "My header value"
})
```

```lua
> "{`origin`: `25.136.82.347`}"
> "{'data':'My post data','headers':{'My header name':'My header value','Content-Length':'12','Content-Type':'text/plain'}}"
```