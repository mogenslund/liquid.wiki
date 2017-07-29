This is a complete example of how Liquid can be extended with an external jar. For convenience everything is downloaded and created in the /tmp folder. This will unsure the example to be able to run regardsless of your current configuration and to keep the example simple and out of the way. Of cause you will need to adjust the concept to fit your own setup for real usage.

# Preliminaries
Only assumption is Java to be installed. The example is based on Linux / Mac and need to be adjusted to fit the Windows case.

# Download files
Download [http://salza.dk/liq.jar](http://salza.dk/liq.jar) to /tmp.  
Download [http-kit-2.1.4.jar](http://clojars.org/repo/http-kit/http-kit/2.1.4/http-kit-2.1.4.jar) to /tmp.

# Create temporary .liq file
Create the file `/tmp/tmpliq.clj` with the content:

```clojure
(ns user
  (:require [clojure.string :as str]
            [dk.salza.liq.editor :as editor]
            [org.httpkit.client :as http]))

(defn print-cursor-url-content
  []
  (let [url ((editor/get-context) :value)
        response (http/get url)]
    (editor/prompt-set (@response :body))))
     
(editor/set-global-key :f5 print-cursor-url-content)
```

The function `print-cursor-url-content` will get the url from the cursor position. Using the external Jar http-kit the content of the url will be retrieved with `get` method.

The last line sets a global shortcut `F5` for the function.

# Start Liquid with the external Jar and temporary .liq file
Run the following command in the `/tmp` folder:

    java -cp http-kit-2.1.4.jar:liq.jar clojure.main -m dk.salza.liq.core --load=/tmp/tmpliq.clj

Type an url like `http://salza.dk` and move the cursor over. Hit F5. The content of the url will now be written to the prompt buffer.
