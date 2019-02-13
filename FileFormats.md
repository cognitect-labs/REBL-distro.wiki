(Coming Soon).

## Data Files

REBL will datafy java.io.Files that contain data to return the contents of those files, as described below:

| Extension     | Format          | Library Required (Tested With)                           |
| ------------- | -------------   | ------------                                             |
| .csv          | csv             | [data.csv](https://github.com/clojure/data.csv) 0.1.4    |
| .edn          | edn             | (none)                                                   |
| .properties   | Java properties | (none)                                                   |
| .json         | json            | [data.json](https://github.com/clojure/data.json) 0.2.3  |
| .yml, .yaml   | YAML            | [snakeyaml](https://bitbucket.org/asomov/snakeyaml) 1.23 |

## Browsable Files

REBL will open a [WebView](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/web/WebView.html) on java.io.Files whose name returns a text/ or image/ mimetype from the configured Java [FileNameMap](https://docs.oracle.com/javase/7/docs/api/java/net/URLConnection.html#getFileNameMap()).