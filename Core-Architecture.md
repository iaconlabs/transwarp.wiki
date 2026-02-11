
## Our Philosophy

  - Consistency: Handlers should look the same regardless of the framework.

  - Performance: Abstractions must not come at the cost of excessive memory allocations.

  - Simplicity: Leverage the power of net/http without its verbosity.


## The Request Lifecycle

Transwarp acts as a transparent layer. When a request hits your server:

  - The Native Engine (e.g., Gin) performs the initial routing.

  - The Transwarp Adapter intercepts the request and injects a TranswarpState into the context.

  - Unified Middlewares execute using standard http.Handler signatures.

Your Agnostic Handler processes the business logic using the Adapter to retrieve parameters.


## Memory Management & Performance

Transwarp is designed with a minimal-allocation philosophy. We prioritize pointer stability over data duplication to ensure negligible latency.

  - Zero-Copy Routing: Transwarp does not clone the request body or headers. It maintains references to the underlying framework's data structures.

  - State Encapsulation: A single, lightweight TranswarpState object is allocated per request to store normalized path parameters and cached body references. This ensures that even in complex middleware chains, the "source of truth" remains consistent without redundant parsing.

    Context Efficiency: By utilizing a single context injection for all Transwarp metadata, we minimize the "context nesting" overhead that typically occurs in middleware-heavy applications.

