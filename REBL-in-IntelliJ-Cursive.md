# Prerequisites

* [Clojure installed](https://clojure.org/guides/getting_started)
* [Cursive Installed](https://cursive-ide.com/userguide/)
* A working internet connection

# Environment Verification

Java version 8 is currently required for REBL. Java 11 may be used following this information: https://github.com/cognitect-labs/REBL-distro/issues/10#issuecomment-451173909

1. Inside IntelliLJ open the `Project Structure->Platform settings->SDK` menu.
2. Verify JDK 8 (seen as 1.8) is available
    * If it is not then use your operating systems package manager to install Java 8 and add it to the available SDKs in Intellij
3. Go to `Project Settings->Project` and verify or set Java 8 as the project's SDK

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

# REBL

Add the following alias to your `deps.edn` file, replacing the path and filename of the REBL jar with the path to your local download of the jar:

```clj
{:deps {}
 :aliases
       {:rebl {:extra-deps {
                            org.clojure/clojure    {:mvn/version "1.10.0-RC4"}
                            org.clojure/core.async {:mvn/version "0.4.490"}
                            com.cognitect/rebl     {:local/root "/path/to/REBL/REBL-VERSION.jar"}}
               :main-opts  ["-m" "cognitect.rebl"]}}}
```

In the [REPL Configuration](https://cursive-ide.com/userguide/repl.html) dialog, choose `clojure.main`. Choose the `Run With Deps` option and specify the `rebl` alias in the text box:

<img src="https://docs.datomic.com/misc-images/rebl-cursive.png" width="600">

Now when you run your REPL, a REBL window will also start and will display values and input from the Cursive REPL.

# Troubleshooting

## REBL does not appear

[Java8 is currently necessary for REBL](#environment-verification).

## Stackoverflow!

You're probably using nRepl. In your repl build configuration, make sure you have `clojure.main` set.

## Repl starts with Clojure <1.10 (and REBL doesn't start)

Your deps.edn is incorrect. Try copying it to the project exactly as above in a new project to test. 

If that works then make sure your project's `org.clojure/clojure` `org.clojure/core.async` and `com.cognitect/rebl` deps are correct and that `:main-opts  ["-m" "cognitect.rebl"]` is in the `:rebl` value map and not in `:extra-deps`.