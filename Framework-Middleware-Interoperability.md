## Overview

One of Transwarp's core strengths is its ability to bridge the gap between different Go web ecosystems. The From[Framework] functions allow you to wrap native middleware from Gin, Echo, or Fiber and convert them into standard func(http.Handler) http.Handler middlewares compatible with Transwarp.

### 🟢 FromGin

Package: `github.com/profe-ajedrez/transwarp/adapter/ginadapter`

Converts a gin.HandlerFunc into a Transwarp-compatible middleware.

  - How it works: It creates an internal, ephemeral Gin engine that executes the middleware and then hands control back to the Transwarp flow using a wildcard route.

  - State Sync: Automatically synchronizes any path parameters captured by Gin back into the TranswarpState.

Usage:

```Go
import "github.com/gin-gonic/gin"
import "github.com/profe-ajedrez/transwarp/adapter/ginadapter"

// Wrap Gin's native Logger
loggerMw := ginadapter.FromGin(gin.Logger())
adp.Use(loggerMw)
```

### 🔵 FromEcho

Package: `github.com/profe-ajedrez/transwarp/adapter/echoadapter`

Converts an echo.MiddlewareFunc into a Transwarp-compatible middleware.

  - Lazy Body Security: To prevent Echo's middleware from prematurely exhausting the request body, this bridge performs a "Lazy Body Capture," ensuring the body is buffered and restorable for subsequent handlers.

  - Context Bridging: Maps the echo.Context back to the standard http.Request context.

Usage:

```Go

import "github.com/labstack/echo/v5/middleware"
import "github.com/profe-ajedrez/transwarp/adapter/echoadapter"

// Use Echo's native CORS middleware in a Transwarp project
corsMw := echoadapter.FromEcho(middleware.CORS())
adp.Use(corsMw)
``` 


🟣 FromFiber (Experimental)

Package: `github.com/profe-ajedrez/transwarp/adapter/fiberadapter`

Converts a fiber.Handler into a Transwarp-compatible middleware.

  - Fasthttp Integration: Since Fiber is based on fasthttp, this bridge utilizes a sync.Pool of fasthttp.RequestCtx to minimize allocations during the conversion.

  - Immutability: The bridge uses Fiber's Immutable mode to ensure that headers and parameters remain safe as they pass from the Fasthttp world to the net/http world.

  - Header Syncing: Automatically synchronizes response headers from Fiber back to the http.ResponseWriter.

Usage:

```Go
import "github.com/gofiber/fiber/v3/middleware/limiter"
import "github.com/profe-ajedrez/transwarp/adapter/fiberadapter"

// Use Fiber's high-performance Rate Limiter
limitMw := fiberadapter.FromFiber(limiter.New())
adp.Use(limitMw)
```


⚠️ Technical Considerations & Best Practices

  - Performance Overhead: Each From... call involves a small translation cost. While Transwarp optimizes this (using pools for Fiber and ephemeral engines for Gin/Echo), it is always more performant to use native Transwarp middlewares when available.

  - The "Lazy Body" Rule: When using multiple framework bridges, Transwarp ensures the request body is read once and cached in TranswarpState.Body. This prevents the "empty body" error common when chaining different frameworks.

  - Parameter Merging: If a native middleware (like Gin's) modifies path parameters, Transwarp will attempt to merge those changes back into the primary TranswarpState so your final handler sees the updated values.


💡 Summary Table



Feature | FromGin | FromEcho | FromFiber
-- | -- | -- | --
Input Type | gin.HandlerFunc | echo.MiddlewareFunc | fiber.Handler
Body Handling | Standard | Lazy Capture | FastHttp Reset
Param Sync | Automatic | Via PathValues | Deep Clone
Best For | Logging/Auth | CORS/Recover | Rate Limiting


