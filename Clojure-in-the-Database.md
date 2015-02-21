As a finale, we will persist data in Datomic and attempt some queries on the data-model. For a quick starter on Datomic, check out [[Datomic from the ground up]]

### Setting up Datomic

Follow the [instructions](http://docs.datomic.com/getting-started.html) to download Datomic (Select the "Datomic Pro Starter Edition" version) and set up. Use the steps under the section `Running the transactor with the dev storage protocol` to set up a local transactor. Once set up, the transactor will print a URI like `datomic:dev://localhost:4334/<DB-NAME>`

Also, add the following dependencies in project.clj to support Datomic API:

```clojure
[ch.qos.logback/logback-classic "1.1.2" :exclusions [org.slf4j/slf4j-api]]
[org.slf4j/jul-to-slf4j "1.7.7"]
[org.slf4j/jcl-over-slf4j "1.7.7"]
[org.slf4j/log4j-over-slf4j "1.7.7"]
[org.clojure/tools.namespace "0.2.9"]
[com.datomic/datomic-pro "0.9.5130"]
``` 

Let's add some entities for attribute definitions:

```clojure
; resources/db/schema.edn
[{:db/id #db/id[:db.part/db]
  :db/ident :video/title
  :db/valueType :db.type/string
  :db/cardinality :db.cardinality/one
  :db.install/_attribute :db.part/db}
 {:db/id #db/id[:db.part/db]
  :db/ident :video/url
  :db/valueType :db.type/string
  :db/cardinality :db.cardinality/one
  :db.install/_attribute :db.part/db}]
```

and some more entities to set up the initial set of videos:

```clojure
; resources/db/data.edn
[{:db/id #db/id[:db.part/db]
  :db/ident :video/title
  :db/valueType :db.type/string
  :db/cardinality :db.cardinality/one
  :db.install/_attribute :db.part/db}
 {:db/id #db/id[:db.part/db]
  :db/ident :video/url
  :db/valueType :db.type/string
  :db/cardinality :db.cardinality/one
  :db.install/_attribute :db.part/db}]
```

We also need some code to initialize the DB before the server starts - `src/clj/clj_stack/db.clj`

```clojure
(ns clj_stack.db
  (:require [datomic.api :as d]
            [clojure.java.io :as io]))


(def schema-tx
  (read-string (slurp (io/resource "db/schema.edn"))))

(def data-tx
  (read-string (slurp (io/resource "db/data.edn"))))


(def uri "datomic:dev://localhost:4334/clj_stack")

(defn init []
  (d/create-database uri)
  (let [conn (d/connect uri)]
    @(d/transact conn schema-tx)
    @(d/transact conn data-tx)
    (d/q '[:find ?vt :where [?v :video/title ?vt]] (d/db conn))))
```