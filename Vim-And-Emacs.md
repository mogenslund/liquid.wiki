Here are some notes for those who wants Emacs or Vim keybindings.

*I will encourage to give the default keybinds a try though.* See [Cheatsheet](https://github.com/mogenslund/liquid/wiki/Cheat-Sheet)

# Running with bindings
To run with Vim bindings execute:

    java -jar liq.jar --vim

To run with Emacs bindings execute:

    java -jar liq.jar --emacs

# Contributing
Since I will be using the default key bindings, I will be quite cooperative if someone wants to make contributions to the Vim or Emacs keybindings. The files to editor are:

[vimkeys.clj](https://github.com/mogenslund/liquid/tree/master/src/dk/salza/liq/extensions/vimkeys.clj)  
[emacskeys.clj](https://github.com/mogenslund/liquid/tree/master/src/dk/salza/liq/extensions/emacskeys.clj)

Most function calls will point to a function (or collection of functions) here:

[editor.clj](https://github.com/mogenslund/liquid/tree/master/src/dk/salza/liq/editor.clj) 