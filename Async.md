# Async

Compojure-api supports the new [async ring](https://www.booleanknot.com/blog/2016/07/15/asynchronous-ring.html). 

* Endpoints can return either [manifold](https://github.com/ztellman/manifold) `Deferred` or [core.async](https://github.com/clojure/core.async) `ManyToManyChannel`s.
* Endpoints and Middleware can be invoked with CPS-style enabling custom async.

See [Async example project](https://github.com/metosin/compojure-api/tree/master/examples/async).

**TODO**: write this guide.

