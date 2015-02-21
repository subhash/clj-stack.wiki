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