# Running

Google App Engine doesn't seem to like rogue thread usage. Compojure-api uses [FGE](https://github.com/fge/json-schema-validator) for optional Swagger Spec validation, which uses rogue threads. See [Issue #227](https://github.com/metosin/compojure-api/issues/227) for details.

To run compojure-api apps under GAE, you should use the following require-statement (requires version `1.0.3` or higher)

```clj
[metosin/compojure-api "VERSION" :exclusions [[metosin/scjsv]]]
```