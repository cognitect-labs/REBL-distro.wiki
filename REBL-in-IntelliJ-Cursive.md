# Prerequisites

* [Clojure installed](https://clojure.org/guides/getting_started)
* [Cursive Installed](https://cursive-ide.com/userguide/)
* A working internet connection

# Environment Verification

Java version 8 or Java 11 may be used. The instructions differ, so please follow the appropriate sections.

1. Inside IntelliLJ open the `Project Structure->Platform settings->SDK` menu.
2. Verify the current JDK version.

The default settings for the rest of the project structure are sufficient.

Cursive 1.8 or higher is required.

1. Inside IntelliJ go to `Preferences->Plugins`
2. Click the "Installed" tab
3. Scroll to "Downloaded"
4. Click the title word "Cursive" in the listing
5. Verify that _at least_ Cursive 1.8 is installed.

# Project creation

You may use a current project if it was created similarly to the instructions below:

1. `File->New->Project`
2. Select Clojure in the left panel
3. Select Deps in the right panel
4. The default settings for the rest of the dialogs is fine. (You may want a project name more creative than "Untitled" though.)

## REBL - Java 8

Add the following alias to your `deps.edn` file, replacing the path and filename of the REBL jar with the path to your local download of the jar:

```clj
{:deps {}
 :aliases
       {:rebl {:extra-deps {
                            org.clojure/clojure    {:mvn/version "1.10.0"}
                            org.clojure/core.async {:mvn/version "0.4.490"}
                            com.cognitect/rebl     {:local/root "/path/to/REBL/REBL-VERSION.jar"}}
               :main-opts  ["-m" "cognitect.rebl"]}}}
```
## REBL - Java 11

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

### Repl configuration

In the [REPL Configuration](https://cursive-ide.com/userguide/repl.html) dialog, choose `clojure.main`. Choose the `Run With Deps` option and specify the `rebl` alias in the text box:

<img src="https://docs.datomic.com/misc-images/rebl-cursive.png" width="600">

Now when you run your REPL, a REBL window will also start and will display values and input from the Cursive REPL.

# Troubleshooting

## REBL does not appear

* If you're using Java 11, make sure you follow the Java 11 directions.
* Check that your local ```clj``` is up to date.
* Confirm the dependencies are correct

## Stackoverflow!

You're probably using nRepl. In your repl build configuration, make sure you have `clojure.main` set.

## Repl starts with Clojure <1.10 (and REBL doesn't start)

Your deps.edn is incorrect. Try copying it to the project exactly as above in a new project to test. 

If that works then make sure your project's `org.clojure/clojure` `org.clojure/core.async` and `com.cognitect/rebl` deps are correct and that `:main-opts  ["-m" "cognitect.rebl"]` is in the `:rebl` value map and not in `:extra-deps`.

## clj freezes and a java process hangs

Confirm that your local ```clj``` version is up to date. An early version contained a bug that would cause this behaviour.

## REBL hides expr when sending form from source

When doing things like "Send form before caret to REPL" from Cursive in a source file, REBL will show an expr that looks like `(clojure.lang.Compiler/load (clojure.lang.LineNumberingPushbackReader. (java.io.StringReader. "(in-ns 'foo)\n\n\n\n\n\n\n(+ 1 1) ...` instead of just `(+ 1 1)`. 

This is some internal Cursive stuff, see: https://github.com/cursive-ide/cursive/issues/2113 and vote for it to be addressed!