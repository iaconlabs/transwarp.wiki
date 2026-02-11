Performance is a priority. Our benchmarks (found in adapter_bench.go) measure three critical areas:

Benchmark | Focus | Target
-- | -- | --
Static/Simple | Routing baseline | < 150ns/op
Param/Single | Context injection & extraction | < 300ns/op
Middleware/Onion | Recursion & chaining overhead | < 500ns/op

