To ensure all adapters behave identically, they must pass the Transwarp Contract.

### Required Interfaces

Any new adapter must implement the [Router](https://github.com/iaconlabs/transwarp/blob/master/router/router.go#L29) interface:

  - `Group(prefix string) RouterAdapter`: For hierarchical routing.

  - `Use(middlewares ...Middleware)`: For global or group-level logic.

  - `Param(r *http.Request, key string) string`: For unified parameter access.

  - `ServeHTTP(w http.ResponseWriter, r *http.Request)`: To satisfy http.Handler.

### Testing the Contract

When building an adapter, you must run the provided test suites in your _test.go files:

```go
func TestMyAdapterContract(t *testing.T) {
    factory := func() router.RouterAdapter { return myadapter.New() }
    adapter.RunRouterContract(t, factory)
    adapter.RunAdvancedRouterContract(t, factory)
}
```

Functions `adapter.RunRouterContract(t, factory)` and `adapter.RunAdvancedRouterContract(t, factory)` contain the tests that all adapters must pass. They are provided in the adapter package. 