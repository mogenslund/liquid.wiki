This section is for regular users on how to do stuff in Liquid.

# The .liq file
If there is a file named `.liq` in the home directory, the code will be loaded right after the editor has been loaded on startup.

Another file can be loaded using the commandline parameter `--load=`. So if you want to load `/tmp/tmp.clj` on startup using the parameter `--load=/tmp/tmp.clj`.

To avoid loading any files use `--no-init-file`. (I use that for testing.)

## Examples

### Emacs mode
This is just an example of, how to modify the .liq file to make the editor behave more like Emacs.  
These are only sample mappings, feel free to modify or add your favorite Emacs keymappings

```clojure
(ns user
  (:require [dk.salza.liq.editor :as editor]
            [dk.salza.liq.mode :as mode]
            [dk.salza.liq.modes.textmode :as textmode]
            [dk.salza.liq.syntaxhl.clojuremdhl :as clojuremdhl]
            [clojure.string :as str]))

;; Creating a new mode by modifying textmode
(def mode
  (-> (textmode/create clojuremdhl/next-face)
    (mode/swap-actionmapping)
    (mode/set-actions
      {:tab #(editor/insert "\t")
       :C-f editor/forward-char
       :C-b editor/backward-char
       :C-p editor/backward-line
       :C-n editor/forward-line
       :C-x {:C-s editor/save-file
             :C-f editor/find-file
             :k editor/kill-buffer
            }
       :C-k editor/delete-line
       :C-w editor/delete-selection
       :C-e editor/end-of-line
       })))

;; Making the new mode the default
(editor/set-default-mode mode)
```