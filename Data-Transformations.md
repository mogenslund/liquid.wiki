This document shows by example how text is stored inside Liquid and how the text is transformed internally through the system from entered text to displayed text.

Examples of the different data structures involved from entered text to rendered text

## Screenshot
What is seen on the screen:

![Screenshot](datatransformation.png)

## Text typed
What text was typed into the program:

```
(defn myfun\n  []\n  (println "This is a long line"))
```
(The cursor is then placed just before the "t" in "println".)
## Slider
How the entered text is stored.

The ```:before``` keyword contains the list of characters before the cursor in reverse order.

The ```:after``` keyword contains the list of characters after the cursor in normal order.

(So moving the cursor one character is the same as moving the first element from one list to the other.)

```:point```, ```:linenumber```, ```:totallines``` are just meta information to make lookup faster. Their values can be derived from ```:before``` and ```:after```.

```:marks``` is a map of strings to positions, so it will be possible to movearound the slider and keep track of needed points.

```clojure
{:before ("n" "i" "r" "p" "(" " " " " "\n" "]" "[" " " " " "\n" "n" "u" "f" "y" "m"
          " " "n" "f" "e" "d" "(")
 :after ("t" "l" "n" " " "\"" "T" "h" "i" "s" " " "i" "s" " " "a"
         " " "l" "o" "n" "g" " " "l" "i" "n" "e" "\"" ")" ")")
 :point 24
 :linenumber 3
 :totallines 3
 :marks {}} 

```

## Wrapped text
```clojure
{:before ()
 :after ("(" "d" "e" "f" "n" " " "m" "y" "f" "u" "n" "\n"
         " " " " "[" "]" "\n"
         " " " " "(" "p" "r" "i" "n" "t" "l" "n" " " "\"" "T" "h" "i" "s" " " "i" "s" " " "\n"
         "a" " " "l" "o" "n" "g" " " "l" "i" "n" "e" "\"" ")" ")")
 :point 0
 :linenumber 1
 :totallines 4
 :marks {"cursor" 24}}
```


## With Syntax highlight
```clojure
{:before ()
 :after ("(" {:face :type1, :bgface :plain} "d" "e" "f" "n" {:face :type2, :bgface :plain}
         " " "m" "y" "f" "u" "n" "\n" {:face :plain, :bgface :plain} " " " " "[" "]" "\n"
         " " " " "(" "p" "r" "i" "n" {:face :plain, :bgface :cursor2}
         "t" {:face :plain, :bgface :plain} "l" "n" " "
         {:face :string, :bgface :plain} "\"" "T" "h" "i" "s" " " "i" "s" " " "\n"
         {:face :string, :bgface :plain} "a" " " "l" "o" "n" "g" " " "l" "i" "n" "e" "\""
         {:face :plain, :bgface :plain} ")" ")")
 :point 0
 :linenumber 1
 :totallines 4
 :marks {"cursor" 27}}
```

## Split into lines


## With console escape codes