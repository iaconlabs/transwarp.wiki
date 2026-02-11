## The Request Lifecycle

Transwarp acts as a transparent layer. When a request hits your server:

  - The Native Engine (e.g., Gin) performs the initial routing.

  - The Transwarp Adapter intercepts the request and injects a TranswarpState into the context.

  - Unified Middlewares execute using standard http.Handler signatures.

Your Agnostic Handler processes the business logic using the Adapter to retrieve parameters.

