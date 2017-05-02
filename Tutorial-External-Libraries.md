This tutorial will guide you through how to integrate other sources together with Liquid.

In this case we will modify Liquid, so the `f6` key will send the current buffer content through the external library `markdown-clj` to convert from markdown to html.

The steps are designed to work on Linux, but something similar can be done on Mac and Windows.

# Steps
Open a terminal

Navigate to `/tmp`:

    cd /tmp

Download markdown-clj:

    curl -O https://clojars.org/repo/markdown-clj/markdown-clj/0.9.99/markdown-clj-0.9.99.jar

Download Liquid:

    curl -O http://salza.dk/liq.jar

Run Liquid with markdown-clj:

    java -cp liq.jar:markdown-clj-0.9.99.jar clojure.main -m dk.salza.liq.core

Open Find File:

    C-f

Type filename:

    user.clj

And press `enter` to choose the file.  
You have now opened /tmp/user.clj

Press `tab` to switch to insert mode (green cursor). Then type:

```clojure
(ns user
  (:require [dk.salza.liq.editor :as editor]
            [markdown.core :as md]))

(defn buffer-to-html
  []
  (let [content (editor/get-content)]
    (editor/prompt-set (md/md-to-html-string content))))

(editor/set-global-key :f6 buffer-to-html)
```

Press `tab` to switch back to navigation mode (blue cursor) and press `s` to save the buffer.

Evaluate the buffer by pressing `E` (shift+e).

Now the key `f6` will take the content of the current buffer, pass it through md-to-html and send the result to the prompt buffer.

Open Find File:

    C-f

Type filename:

    test.md

And press `enter` to choose the file.  
You have now opened /tmp/test.md

Press `tab` to switch to insert mode (green cursor).

Type:

```markdown
# Headline 1

* Bullet 1
* Bullet 2
```

Use the new function by typing:

    f6

If everything worked well, the corresponding html is written to the prompt buffer.

This is just an example. you can use anything from the classpath you specify when starting Liquid.

If the file had been saved as `/home/<user>/.liq` the keybinding would be loaded automatically when Liquid is started (with the dependend libraries on the classpath).