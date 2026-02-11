### 1. Robust API Versioning & Middleware Injection

In large projects, you need to manage API versions and selectively enforce security. This example shows how to use hierarchical Route Groups with specific middleware.


```go
// Definición de una ruta compleja con Transwarp
func SetupAdminRoutes(adp router.RouterAdapter) {
    // Grupo base con middleware de Logging
    api := adp.Group("/api")
    api.Use(middleware.Logger())

    // Subgrupo v1 con validación de API Key
    v1 := api.Group("/v1")
    v1.Use(middleware.RequireAPIKey())

    // Subgrupo protegido para administradores
    admin := v1.Group("/admin")
    admin.Use(middleware.RequireRole("admin"))
    {
        admin.GET("/stats", handleStats)
        admin.DELETE("/users/:id", handleDelete, middleware.Validate(DeleteRequest{}))
    }
}
```


### 2. Hybrid Validation with Custom Logic

This example demonstrates how Transwarp's Hybrid Validation Engine handles complex structures that depend on URL parameters and JSON body simultaneously.

```go
type UpdateInventoryRequest struct {
    // From /warehouses/:w_id/items/:sku
    WarehouseID string `param:"w_id" validate:"required,uuid"`
    SKU         string `param:"sku" validate:"required,alphanum,len=8"`

    // From JSON Body
    Quantity    int    `json:"quantity" validate:"required,min=0"`
    Reason      string `json:"reason" validate:"required,max=200"`
}

// handler does'nt need to know the origin of the data
func handleUpdate(w http.ResponseWriter, r *http.Request) {
    data := r.Context().Value(router.ValidationKey).(*UpdateInventoryRequest)
    // bussines logic...
}
```

### 3. Graceful Shutdown in Microservices


Shows how to integrate the Transwarp server into a microservices environment with system signals for a clean shutdown, avoiding truncated requests.

```go
func main() {
    adp := muxadapter.New(http.NewServeMux())
    srv := server.New(server.Config{Addr: ":8080"}, adp)

    // Canal para capturar señales del SO
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()

    go func() {
        if err := srv.Start(ctx); err != nil && err != http.ErrServerClosed {
            log.Fatalf("Error crítico: %v", err)
        }
    }()

    <-ctx.Done()
    fmt.Println("Apagando Transwarp de forma segura...")
}
```


