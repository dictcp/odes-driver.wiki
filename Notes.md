opendistro for ES
----
- https://opendistro.github.io/for-elasticsearch-docs/docs/sql/
- https://opendistro.github.io/for-elasticsearch-docs/docs/sql/operations/

setup
----
- https://opendistro.github.io/for-elasticsearch-docs/docs/install/docker/#configure-elasticsearch
- or
```
docker run \
-p 9200:9200 -p 9600:9600 \
-e "discovery.type=single-node" -e "opendistro_security.disabled=true" amazon/opendistro-for-elasticsearch:0.9.0
```
- test SQL API
```
http -j -v http://127.0.0.1:9200/_opendistro/_sql sql=="select count(*) from a where v=1"
```

clojure quick catch-up
----
- https://clojure.org/guides/learn/syntax
- http://mishadoff.com/blog/clojure-design-patterns/
- https://en.wikipedia.org/wiki/Clojure#Language_interoperability_with_Java
- https://clojure.org/reference/java_interop
- https://en.wikibooks.org/wiki/Clojure_Programming/Examples/API_Examples/Java_Interaction#genclass

known issue
- "SELECT 1" https://github.com/opendistro-for-elasticsearch/sql/issues/64
- "COMMENT in query"