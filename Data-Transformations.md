This document shows by example how text is stored inside Liquid and how the text is transformed internally through the system from entered text to displayed text.

Examples of the different data structures involved from entered text to rendered text

## Screenshot
![Screenshot](datatransformation.png)

## Text typed
```clojure
(defn myfun
  []
  (println "This is a long line"))
       ^
```

## Slider

```clojure

        {:before ("n" "i" "r" "p" "(" " " " " "\n" "]" "[" " " " " "\n" "n" "u" "f" "y" "m" " " "n" "f" "e" "d" "(")
         :after ("t" "l" "n" " " "\"" "T" "h" "i" "s" " " "i" "s" " " "a" " " "l" "o" "n" "g" " " "l" "i" "n" "e" "\"" ")" ")")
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
         " " " " "(" "p" "r" "i" "n" {:face :plain, :bgface :cursor2} "t" {:face :plain, :bgface :plain}
         "l" "n" " " {:face :string, :bgface :plain} "\"" "T" "h" "i" "s" " " "i" "s" " " "\n"
         {:face :string, :bgface :plain} "a" " " "l" "o" "n" "g" " " "l" "i" "n" "e" "\""
         {:face :plain, :bgface :plain} ")" ")")
 :point 0
 :linenumber 1
 :totallines 4
 :marks {"cursor" 27}}
```


## With console escape codes