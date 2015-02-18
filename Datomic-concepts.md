Data models differ based on the way you view the data. For eg, consider the data of a `person` - `name` and `age`. Traditional object systems tend to model the `person` as a complex structure of data, consisting of smaller data-parts, namely `name` and `age`. The `person` would be of a complex type `Person` and the individual "attributes" would be of inbuilt types - `string` and `integer` respectively.

### Pitfalls of SQL models

Now, consider an Entity-Relationship view like in SQL systems. Here, the focus is turned on to the real units of information, which are `name` and `age`. These become "attributes" and the `person` is viewed an "Entity" who holds these attributes. Entities are connected to each other through "Relationships" which are implicit in the attributes they hold. Therefore, the data model is based on what constitutes an entity - eg. SQL schema definition may look like `Person (name string, age integer)`. Note that this essentially freezes the definition of an entity. Many problems may arise because of a rigid schema:

* In an entity-class, some entities may have extra attributes. To accommodate this, we need to associate those attributes will all entities in that class and fill them with `NULL`s wherever not applicable. Eg. Some people may have addresses and others might not, but that might mean altering the schema definition to `Person (name string, age integer, address string)`, thus applying it to all entities.

* The entity-class might itself change as business requirements change. This means overhauling the data-model and adapting all existing data to the new definition

* New relationships cannot be discovered. We need to analyze and model all entity relationships a priori. For eg, I cannot relate a `Person` and an `Employee` though they may be the same entity if I had not designed for this relationship within either entity definition. i.e. there is no way to insert a row in `Person` and `Employee` and assert that it's the same entity if those definitions did not include a foreign-key relationship between the two entities


### Relational view of data

In his [pathbreaking paper](http://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf), E.F. Codd defines a relation as an n-tuple over n sets of values. For example, when we pick a value from the set of possible ages `{0, 1, 2 ..}` and a value from the set of possible names `{"Fred", "Simon" ..}` we can construct a relation like `{32, "Lucy"}` which can represent an entity in our system. The great thing about such a model is that I could also construct a relation `{44, "Jerry", "32 Hounds St"}` and that can represent a new entity without affecting other entities provided I have a set of addresses to pick from.

These sets of values are the primary focus in this system of data modeling. The definition of such a set (or an "attribute") involves giving it a name, and specifying the codomain (or the range of values it can take). 




[Install Datomic](http://docs.datomic.com/getting-started.html#install) and open the repl by running `bin/repl` in the directory where datomic was installed. Then,

```bash
user=> (use '[datomic.api :only [q db] :as d])
nil
user=> (def uri "datomic:mem://trial")
#'user/uri
user=> (d/create-database uri)
true
user=> (def conn (d/connect uri))
#'user/conn
```