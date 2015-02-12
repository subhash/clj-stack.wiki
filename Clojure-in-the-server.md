Now that we have things working within the browser, let's hit the highway and set up the project to work from a server, shall we? First, for some reorg:

### Code reorganization

* First, let's make space for the Clojure code that we will soon be creating. Create new folders `src/clj` and `src/cljs` and move the existing `clj_stack` under `src/cljs`
* Create a new folder for holding static files and resources - `resources/public`
* Modify `project.clj` to:

```clojure
(defproject clj-stack "0.1.0-SNAPSHOT"
  :description "FIXME: write this!"
  :url "http://example.com/FIXME"

  :dependencies [[org.clojure/clojure "1.6.0"]
                 [org.clojure/clojurescript "0.0-2755"]
                 [org.clojure/core.async "0.1.346.0-17112a-alpha"]
                 [org.omcljs/om "0.8.8"]]

  :plugins [[lein-cljsbuild "1.0.4"]]

  :source-paths ["src/clj" "src/cljs" "target/classes"]

  :clean-targets ["resources/public/clj_stack" "resources/public/clj_stack.js"]

  :cljsbuild {
    :builds [{:id "clj-stack"
              :source-paths ["src/cljs"]
              :compiler {
                :output-to "resources/public/clj_stack.js"
                :output-dir "resources/public"
                :optimizations :none
                :cache-analysis true
                :source-map true}}]})

```