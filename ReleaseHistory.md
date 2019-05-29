* [Download latest](http://rebl.cognitect.com/download.html)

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
