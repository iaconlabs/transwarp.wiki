Transwarp features a sophisticated validation engine powered by [go-playground/validator](https://github.com/go-playground/validator).

### Hybrid Binding Logic

Unlike native frameworks that often separate "BindQuery" from "BindJSON," Transwarp's middleware.Validate performs Hybrid Binding.

  - Path Discovery: It looks for param:"name" tags to extract data from the URL.

  - Body Decoding: It decodes the JSON body into the same struct.

  - Validation: It executes all validate tags (e.g., email, required, gte=18).

  - Context Injection: If valid, the object is placed in the request context under router.ValidationKey.