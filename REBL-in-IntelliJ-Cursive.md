You can use REBL with a [Cursive](https://cursive-ide.com/) `clojure.main` REPL if you're using Cursive version `1.8.0` or newer.

Add the following alias to your `deps.edn` file, replacing the path and filename of the REBL jar with the path to your local download of the jar:

```clj
{:rebl {:extra-deps {org.clojure/clojure {:mvn/version "1.10.0-RC4"}
                     org.clojure/core.async {:mvn/version "0.4.490"}
                     com.cognitect/rebl {:local/root "/path/to/REBL/REBL-VERSION.jar"}}
        :main-opts ["-m" "cognitect.rebl"]}}
```

In the [REPL Configuration](https://cursive-ide.com/userguide/repl.html) dialog, choose `clojure.main`. Choose the `Run With Deps` option and specify the `rebl` alias in the text box:

<img src="https://docs.datomic.com/misc-images/rebl-cursive.png" width="600">

Now when you run your REPL, a REBL window will also start and will display values and input from the Cursive REPL.