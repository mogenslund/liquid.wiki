Liquid can be started in different ways depending on personal preferences. Liquid require the Java Runtime to be installed.

# Basic start

## Starting from liq.jar
The file [liq.jar](http://salza.dk/liq.jar) contains both Liquid and Clojure. Basic execution of Liquid is done with the command:

    java -jar liq.jar

On Linux and Mac Liquid will start in a terminal. On Windows a JFrame implementation will start.

## Starting from source
If Liquid is cloned from github into, e.g /home/mogens/proj/liquid, it can be started using the command:

    java -cp $HOME/proj/liquid/src:$HOME/proj/liquid/resources clojure.main -m dk.salza.liq.core


# Starting with extensions
To include some library to the classpath when Liquid is started just add the path on startup, like this:

    java -cp liq.jar:/path/libraries/mylibrary.jar clojure.main -m dk.salza.liq.core

The functions in the library will then be accessible from within Liquid. To include all Jar files on a path use:

    java -cp liq.jar:/path/libraries/* clojure.main -m dk.salza.liq.core

Clojure clj files can also be used. So to include the file /home/mogens/src/mydomain/myextension.clj with namespace mydomain.myextension use:

    java -cp liq.jar:$HOME/src clojure.main -m dk.salza.liq.core

If Liquid is started from source use:

    java -cp $HOME/proj/liquid/src:$HOME/proj/liquid/resources:$HOME/src clojure.main -m dk.salza.liq.core

See [.liq](Dot-Liq) for further details about how to use extensions.

# Starting with leiningen
Any leiningen project can be started together with Liquid, like `lein repl`, a `lein liq` command can be created. Assume the project is named my-project. In the project.clj file change the line

```clojure
    :profiles {:uberjar {:aot :all}
```

to

```clojure
  :profiles {:uberjar {:aot :all}
             :liq {:main dk.salza.liq.core
                   :dependencies [[mogenslund/liquid "0.8.0"]]}}
  :aliases {"liq" ["with-profile" "liq" "run" "--load=.liq"]})
```

In the same folder as project.clj add a file .liq with the content:

```clojure
(ns user)

;; Not needed after version 0.8.0
(editor/add-searchpath (.getCanonicalPath (clojure.java.io/file "")))
```

Now running `lein liq` will start Liquid and C-space will provide typeahad to navigate the files in the project.
