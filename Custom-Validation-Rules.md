## Overview

Transwarp provides a shared validation engine that you can extend with your own logic. This is essential for rules that go beyond simple format checks, such as:

  -Checking if a string starts with a specific prefix.

  - Validating that an age is within a business-defined range.

  - Cross-field validation (e.g., Password must match ConfirmPassword).


### 1. Registering a Custom Tag

To add a new validation rule, you must access the shared validator instance using middleware.GetValidator() and register a function before starting your server.
Example: SKU Format Validator

Imagine your business requires all SKUs to start with *TW-*

```go
func skuValidator(fl validator.FieldLevel) bool {
    // Get the value of the field being validated
    sku := fl.Field().String()
    
    // Return true if valid, false otherwise
    return strings.HasPrefix(sku, "TW-")
}

func init() {
    // Access the shared engine
    v := middleware.GetValidator()
    
    // Register the tag "sku_format"
    v.RegisterValidation("sku_format", skuValidator)
}
```


### 2. Using the Custom Tag in DTOs

Once registered, you can use your new tag just like any built-in validator (e.g., required, email) in your structs.


```go
type ProductDTO struct {
    ID   string `json:"id" validate:"required,uuid"`
    // Use the custom tag here
    SKU  string `json:"sku" validate:"required,sku_format"`
    Name string `json:"name" validate:"required"`
}
```

### 3. Handling Validation Errors

When a custom validation fails, Transwarp's middleware.Validate will automatically return a 422 Unprocessable Entity.

By default, the message will be:
"Validation failed on rule: sku_format"
Customizing the Error Message

To make messages more user-friendly, you can customize the createMsgForTag function in your local middleware/validator.go or handle the translation via the validator engine's i18n features.


### 4. 💡 Advanced: Accessing Other Fields

You can also perform validation that depends on other fields in the same struct using `fl.Parent()`:


```go
func priceByContext(fl validator.FieldLevel) bool {
    price := fl.Field().Float()
    // Access the parent struct to check another field, e.g., Category
    parent := fl.Parent().Interface().(ProductDTO)
    
    if parent.Category == "Premium" {
        return price > 100
    }
    return price > 0
}
```

### 🚀 Best Practices

  - Register Early: Always register your custom validations in the main() or an init() function before the routes are defined.

  - Stateless Logic: Try to keep validation functions stateless. If you need to check a database, consider using a closure to inject the DB dependency into the validator function.

  - Fail Fast: Use custom validators for data integrity, not for heavy business processing.





