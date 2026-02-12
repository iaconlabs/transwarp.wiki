
## Our Philosophy

  - Consistency: Handlers should look the same regardless of the framework.

  - Performance: Abstractions must not come at the cost of excessive memory allocations.

  - Simplicity: Leverage the power of net/http without its verbosity.


## The Request Lifecycle

Transwarp acts as a transparent layer. When a request hits your server:

  - The Native Engine (e.g. Gin) performs the initial routing.

  - The Transwarp Adapter intercepts the request and injects a TranswarpState into the context.

  - Unified Middlewares execute using standard http.Handler signatures.

Your Agnostic Handler processes the business logic using the Adapter to retrieve parameters.


## Memory Management & Performance

Transwarp is designed with a minimal-allocation philosophy. We prioritize pointer stability over data duplication to ensure negligible latency.

  - Zero-Copy Routing: Transwarp does not clone the request body or headers. It maintains references to the underlying framework's data structures.

  - State Encapsulation: A single, lightweight TranswarpState object is allocated per request to store normalized path parameters and cached body references. This ensures that even in complex middleware chains, the "source of truth" remains consistent without redundant parsing.

    Context Efficiency: By utilizing a single context injection for all Transwarp metadata, we minimize the "context nesting" overhead that typically occurs in middleware-heavy applications.



## Submodule Architecture & Versioning

Transwarp uses a Multi-Module Monorepo strategy. Each directory under `adapter/`  is an independent Go module with its own *go.mod* file.

1. **Why Multi-Module?**

Instead of one giant module, we split the project so users only download what they need.

  - **Minimal Dependency Tree**: If a user only needs the muxadapter, they don't have to import the dependencies of gin, echo, or fiber.

  - **Independent Evolution**: We can update the logic of an adapter without forcing a breaking change on the core transwarp package.


2. **The Import Path Challenge**

In a standard Go project, an import path points to a repository. In our monorepo, the path includes the subdirectory:

  - **Core**: github.com/profe-ajedrez/transwarp

  - **Adapter**: github.com/profe-ajedrez/transwarp/adapter/muxadapter

3. **Local Development vs. Production**

Go's module system is designed to fetch code from remote version control (GitHub). This creates a "chicken and egg" problem during development: How can the Mux Adapter use a feature in the Core that hasn't been pushed to GitHub yet?
The replace Directive

To solve this, we use the replace directive in the go.mod of submodules:

```go
// Only during development!
replace github.com/profe-ajedrez/transwarp => ../../
```
This tells the Go compiler to look in the local filesystem instead of the internet.


4. **Publishing & Tagging**

Because these are independent modules, Go requires specific Git tags to recognize versions:

  - To release v1.0.0 of the Core: Tag = v1.0.0

  - To release v1.0.0 of Mux Adapter: Tag = adapter/muxadapter/v1.0.0

**⚠️ Critical Warning: Never push code to the main branch with active replace directives. This will "break" the module for external users, as their local machine won't have the same relative directory structure. Always run make dev-off before committing.**

