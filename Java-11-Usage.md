# Prerequisites

* [Clojure installed](https://clojure.org/guides/getting_started)
* A working internet connection

## Java 11 deps

Make sure that your local tools are up to date first.

Add the following alias to your `deps.edn` file, replacing the path and filename of the REBL jar with the path to your local download of the jar:

```
{:deps {}
 :aliases
       {:rebl
        {:extra-deps
         {org.clojure/clojure {:mvn/version "1.10.0"}
          org.clojure/core.async {:mvn/version "0.4.490"}
          com.cognitect/rebl {:local/root "/path/to/REBL/REBL-VERSION.jar"}
          org.openjfx/javafx-fxml     {:mvn/version "11.0.1"}
          org.openjfx/javafx-controls {:mvn/version "11.0.1"}
          org.openjfx/javafx-swing    {:mvn/version "11.0.1"}
          org.openjfx/javafx-base     {:mvn/version "11.0.1"}
          org.openjfx/javafx-web      {:mvn/version "11.0.1"}}
         :main-opts  ["-m" "cognitect.rebl"]}}}
```

# REBL!

Replace your usual repl invocation with:

`clj -R:rebl -m cognitect.rebl`

# Troubleshooting

## REBL does not appear

* If you're using Java 11, make sure you follow the Java 11 directions.
* Check that your local ```clj``` is up to date.
* Confirm the dependencies are correct

## Repl starts with Clojure <1.10 (and REBL doesn't start)

Your deps.edn is incorrect. Try copying it to the project exactly as above in a new project to test. 

If that works then make sure your project's `org.clojure/clojure` `org.clojure/core.async` and `com.cognitect/rebl` deps are correct and that `:main-opts  ["-m" "cognitect.rebl"]` is in the `:rebl` value map and not in `:extra-deps`.

## clj freezes and a java process hangs

Confirm that your local ```clj``` version is up to date. An early version contained a bug that would cause this behaviour.