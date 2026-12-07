# portal-apis

The internal APIs of the [PKI portal](https://github.com/hm-edu/pki-portal-backend), i.e. the APIs the backend services and the [ACME service](https://github.com/hm-edu/pki-acme-service) use for talking to each other. The public API used by the frontend is part of the backend repository.

The services are served and called using [Connect](https://connectrpc.com/) (connect-go v2):

- the messages are found in the package `github.com/hm-edu/portal-apis`,
- the handlers and clients in `github.com/hm-edu/portal-apis/portalapisconnect`.

## Changing the APIs

After changing a `.proto` file run

```sh
go generate ./...
```

It needs nothing but Go; [buf](https://buf.build/) and the plugins are started using `go run`. `buf lint` and `buf breaking --against '.git#branch=main'` check the changes; the latter ensures that the services stay compatible on the wire, as they are not deployed at the same time.
