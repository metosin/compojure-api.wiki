# Spec

As one can pass arbitrary data in via `swagger-docs`, it's good to validate the end results. Swagger 2.0 has a [JSON Schema](https://github.com/reverb/swagger-spec/blob/master/schemas/v2.0/schema.json) to validate the results against. This can be done in several ways:

## Online validator

See https://github.com/swagger-api/validator-badge for details.

## By yourself

Grap yourself a nice JSON Schema Validator:

[![Clojars Project](http://clojars.org/metosin/scjsv/latest-version.svg)](http://clojars.org/metosin/scjsv)

Slurp the Swagger Schema, create a validator for it (compiles the Schema on the first run, fast after that) and validate your swagger-docs:

```clojure
(require '[scjsv.core :as scjsv])

(def validate-json (scjsv/validator-json (slurp "https://raw.githubusercontent.com/reverb/swagger-spec/master/schemas/v2.0/schema.json")))

(validate-json (slurp "http://localhost:3000/swagger.json"))
; nil
```