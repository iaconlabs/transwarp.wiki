## Example: Database-Backed Validation 

This advanced example demonstrates how to perform Contextual Validation. Unlike standard format checks (like ensuring an email is valid), contextual validation checks business rules against a data source—for example, verifying if an email address is already registered in the database.

## 🧠 The "Injected Closure" Pattern

Since the validator engine doesn't natively support dependency injection, we use a Closure Factory. This allows us to "bake" a database connection (or a mock service) into the validation function before registering it in Transwarp.

🛠️ How it works

  - The Factory: EmailUniqueValidator(db) returns a function that has access to the db variable via closure.

  - Registration: We register this closure under the tag unique_email using middleware.GetValidator().

  - The DTO: Our UserRegistrationDTO uses the tag: validate:"required,email,unique_email".

  - The Middleware: When a request arrives, Transwarp's Validate middleware runs. If the database check fails, it returns a 422 Unprocessable Entity before the handler is ever executed.


```go
// Package main demonstrates how to perform database-backed validation
// by injecting dependencies into custom validator functions.
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"strings"

	"github.com/go-playground/validator/v10"
	"github.com/profe-ajedrez/transwarp/adapter/muxadapter"
	"github.com/profe-ajedrez/transwarp/middleware"
	"github.com/profe-ajedrez/transwarp/router"
	"github.com/profe-ajedrez/transwarp/server"
)

// MockDatabase simulates a real database connection.
type MockDatabase struct {
	ExistingEmails []string
}

// IsEmailTaken checks if the email already exists in our mock store.
func (db *MockDatabase) IsEmailTaken(email string) bool {
	for _, e := range db.ExistingEmails {
		if strings.EqualFold(e, email) {
			return true
		}
	}
	return false
}

// UserRegistrationDTO defines the input for a new user.
type UserRegistrationDTO struct {
	// The "unique_email" tag is our custom database-backed rule.
	Email    string `json:"email" validate:"required,email,unique_email"`
	Username string `json:"username" validate:"required,min=3"`
}

// EmailUniqueValidator creates a validator function with access to the DB.
// This is the "Dependency Injection" pattern for validators.
func EmailUniqueValidator(db *MockDatabase) validator.Func {
	return func(fl validator.FieldLevel) bool {
		email := fl.Field().String()
		// If the email is taken, validation fails (returns false).
		return !db.IsEmailTaken(email)
	}
}

func main() {
	// 1. Initialize our "Database"
	db := &MockDatabase{
		ExistingEmails: []string{"admin@transwarp.io", "user@test.com"},
	}

	// 2. Register the custom validator with the injected DB.
	v := middleware.GetValidator()
	v.RegisterValidation("unique_email", EmailUniqueValidator(db))

	// 3. Setup Transwarp with Mux Adapter
	adp := muxadapter.NewMuxAdapter(nil)

	// 4. Inject the validation middleware into the route
	adp.POST("/register", handleRegister, middleware.Validate(UserRegistrationDTO{}))

	// 5. Start the server
	srv := server.New(server.Config{Addr: ":8080"}, adp)

	fmt.Println("🚀 DB-Backed Validation Example Active")
	fmt.Println("Existing emails: admin@transwarp.io, user@test.com")
	fmt.Println("\n📌 Test TAKE EMAIL (Should Fail):")
	fmt.Println(`curl -X POST http://localhost:8080/register -d '{"email":"admin@transwarp.io", "username":"newbie"}'`)
	fmt.Println("\n📌 Test NEW EMAIL (Should Pass):")
	fmt.Println(`curl -X POST http://localhost:8080/register -d '{"email":"dev@transwarp.io", "username":"transwarper"}'`)

	srv.Start(context.Background())
}

func handleRegister(w http.ResponseWriter, r *http.Request) {
	data := r.Context().Value(router.ValidationKey).(*UserRegistrationDTO)
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]any{
		"status":  "success",
		"message": "User can be registered",
		"data":    data,
	})


}
```


## 🚀 Running the Example

1. Start the server

```bash
go run main.go
```
The server will start on http://localhost:8080.


## 🧪 Testing the API (CURL Commands)

The mock database is pre-loaded with: admin@transwarp.io and user@test.com.


✅ Test: New Email (Passes)

This email does not exist in the mock store, so validation will pass.

```Bash
curl -i -X POST http://localhost:8080/register \
     -H "Content-Type: application/json" \
     -d '{
       "email": "dev@transwarp.io",
       "username": "gopher_master"
     }'
```
Expected Status: 200 OK

Expected Body: A success message containing your validated data.


❌ Test: Email Already Taken (Fails)

This request will fail because the email is already in our "database". Transwarp will return a structured error.

```bash
curl -i -X POST http://localhost:8080/register \
     -H "Content-Type: application/json" \
     -d '{
       "email": "admin@transwarp.io",
       "username": "newbie_user"
     }'
```
Expected Status: 422 Unprocessable Entity

Expected Body: `{"status":"error","errors":[{"field":"email","rule":"unique_email","message":"..."}]}`


❌ Test: Invalid Format + Taken Email

Transwarp will catch multiple errors at once (invalid email format and missing username).

```Bash
curl -i -X POST http://localhost:8080/register \
     -H "Content-Type: application/json" \
     -d '{
       "email": "not-an-email",
       "username": ""
     }'
```


## 💡 Why use this in Production?

By moving these checks to the Validation Layer:

  - Handlers stay pure: Your handler logic is reduced to: "The data is valid, so save it."

  - Atomic Errors: You can return all validation errors (format + business rules) in a single HTTP response.

  - Consistency: The same unique_email rule can be reused across different routes (e.g., Update Profile, Registration, etc.).







### 💡 Performance Note

Database checks inside a validator add latency to the request. Always ensure:

  - The database column you are checking is indexed.
  - You use a reasonable timeout for the database query.
  - For very high-traffic APIs, consider checking existence in the handler instead, or use a cache (Redis) inside the validator.
