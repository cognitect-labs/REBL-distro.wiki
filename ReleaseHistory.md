* [Download latest](https://cognitect.com/dev-tools/index.html)

## 0.9.241

* consistently use lower-case in REBL artifact name to avoid problems on case-sensitive file systems

## 0.9.240

* packaging updated for inclusion in [Cognitect dev-tools](https://cognitect.com/dev-tools/index.html)

## 0.9.226

* added deps.edn files for supported Java/JavaFX versions to release
* latest OpenJavaFX 15-ea6 fixes NPEs in [#21](https://github.com/cognitect-labs/REBL-distro/issues/21)

## 0.9.220

* Improvement: Added copy functionality to the viewer.
* Improvement: Keep the cursor in view while navigating with selected text.

## 0.9.218

This version of REBL replaces the embedded code editor (formerly CodeMirror) with Monaco, the editor engine used in VS Code. While this was a good bit of work under the hood, superficially it might not seem like a lot. This will give us a framework for more features. The first of these is proper paredit support (replacing the parinfer we had before). Please see the [[Hotkeys]]  page for more details.

Monaco has a lot of features already, e.g. code folding (press F1 in the editor to see and search for commands and their keystrokes), and provides hooks for many language editing tasks which we hope to wire up over time.

At present the keybindings are still hardwired, but we plan to offer user-customized bindings.

Speaking of bindings there is a significant change to the default nav bindings - they now conform to the browser standards (Command-L/R, which was always intended but problematic before).

## 0.9.170

* fixed [incompatibility with Java 11](https://github.com/cognitect-labs/REBL-distro/issues/30)
* `nav->` to `nil` returns `nil` 

## 0.9.168

* add a path of keys or parenthesized expressions to browser "nav->" to transform the elements in the viewer 
* browser "path" shows the path your browsing took
* tap view has a "browse" button so that you can browse tap results as data
* column sorts now use Clojure's `compare` where possible
 
## 0.9.157

* new var nav now shows runtime deps (`:rebl.var/uses` and `:rebl.var/used-by`) and `:rebl/source` if available
* string expressions with code can now use the code viewer
* fixed nav for sets
* fixes https://github.com/cognitect-labs/REBL-distro/issues/24
* fixes https://github.com/cognitect-labs/REBL-distro/issues/23

## 0.9.149

* Datafy support for csv, edn, json, and yaml files.
* Tap pane now shows a list of recent `tap>` values.
* "def as..." now works correctly with unprintable/unreadable Objects. 

## 0.9.109

* Initial release.
