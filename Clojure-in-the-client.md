### Technologies
* [ClojureScript](https://github.com/clojure/clojurescript) compiles Clojure code, but instead of bytecode for the JVM, emits Javascript that can run on the browser. 
* [ReactJS](http://facebook.github.io/react/) is a Javascript framework that breaks up the client-side application into an application model and views that work upon the model to produce UI in the form of a DOM
* [Om](http://facebook.github.io/react/) is a ClojureScript adapter to ReactJS. It guides the UI to become a set of stateless functions that transact only on the mutable application state.

### Create an OM project

The easiest way to create an Om project is to use the `mies-om` template, as follows:

    lein new mies-om clj-stack

Browsing through the files, `project.clj` looks like this:

    (defproject clj-stack "0.1.0-SNAPSHOT"
      :description "FIXME: write this!"
      :url "http://example.com/FIXME"

      :dependencies [[org.clojure/clojure "1.6.0"]
                     [org.clojure/clojurescript "0.0-2755"]
                     [org.clojure/core.async "0.1.346.0-17112a-alpha"]
                     [org.omcljs/om "0.8.8"]]

      :plugins [[lein-cljsbuild "1.0.4"]]

      :source-paths ["src" "target/classes"]

      :clean-targets ["out/clj_stack" "out/clj_stack.js"]

      :cljsbuild {
        :builds [{:id "clj-stack"
                  :source-paths ["src"]
                  :compiler {
                    :output-to "out/clj_stack.js"
                    :output-dir "out"
                    :optimizations :none
                    :cache-analysis true
                    :source-map true}}]})

* `core.async` is included as a dependency, because it helps in asynchronous communication between UI components, as we shall see later
* The `cljsbuild` specifies the source-path and the `js` file to which the source needs to be compiled to

Let's build the project with:

    lein cljsbuild once clj-stack


Now, when you open the project's `index.html` in your browser, you'll see a cheerful greeting of "Hello World!"

