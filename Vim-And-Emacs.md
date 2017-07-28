Here are some notes for those who wants Emacs or Vim keybindings.

Emacs and Vim key bindings have been removed from the core of the editor. They files to use are still available here:

[vimkeys.clj](https://github.com/mogenslund/liquid/tree/master/misc/vimkeys.clj)  
[emacskeys.clj](https://github.com/mogenslund/liquid/tree/master/misc/emacskeys.clj)

To load e.g the vimkeys load vimkeys.clj through the .liq file and call (vimkeys/init).

Most function calls will point to a function (or collection of functions) here:

[editor.clj](https://github.com/mogenslund/liquid/tree/master/src/dk/salza/liq/editor.clj) 