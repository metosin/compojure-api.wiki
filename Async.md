Compojure-api supports the new [async ring](https://www.booleanknot.com/blog/2016/07/15/asynchronous-ring.html). 

See [Async example project](https://github.com/metosin/compojure-api/tree/master/examples/async).

### Async handlers & middleware
* Endpoints can return either [manifold](https://github.com/ztellman/manifold) `Deferred` or [core.async](https://github.com/clojure/core.async) `ManyToManyChannel`s.
* Endpoints and Middleware can be invoked with CPS-style enabling custom async.

```clj
(require '[compojure.api.sweet :refer :all])
(require '[ring.util.http-response :refer :all])
(require '[manifold.deferred :as d])
(require '[aleph.http :as http])
(require '[schema.core :as s])

(GET "/repository/:repository/downloads" []
  :summary "Async gets the clojars download count"
  :path-params [repository :- s/Str]
  :return (s/maybe Long)
  (d/chain
    (http/get
      (str "https://clojars.org/api/artifacts/" repository)
      {:as :json, :throw-exceptions false})
    :body
    :downloads
    (partial ok)))
```

### Streaming Responses

**TODO**

### Adapters

Ring-adapters (for different web-servers) need to support the async ring. Here's a list of adapters supporting that currently:

* [ring-jetty](https://github.com/ring-clojure/ring/tree/master/ring-jetty-adapter)

Should work, need manual bootstrapping:

* Aleph
* HttpKit
* Immutant
