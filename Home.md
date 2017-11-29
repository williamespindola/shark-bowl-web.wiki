## API Standards

### Request
```
[method]: /[route]
Accept: Application/vnd.siren+json
Content-Type: Application/Json
Token: [token]
[json payload]
```

### Response
All responses MUST follow [Siren: a hypermedia specification for representing entities](https://github.com/kevinswiber/siren)
```
Status: [http status code and message]
Content-Type: Application/vnd.siren+json
[json payload]
```