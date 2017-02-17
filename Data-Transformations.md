This document shows, by example, how text is stored inside Liquid and how the text is transformed, internally, through the system from the text is entered to the displayed text.

The purpose is to explain the structure of the code that handles and manipulates the text, but also to have some samples to use, when improvements or extensions are writtin to the program. If someone needs to display the text in a different format, knowing the internal representations is useful.

## Screenshot
This screenshot shows what is displayed in Liquid. The following sections shows the stages the content undergoes to be displayed like this.

![Screenshot](datatransformation.png)

## Text typed
The characters below are those that were typed into Liquid:

```
(defn myfun\n  []\n  (println "This is a long line"))
```

(The cursor is then placed just before the "t" in "println".)

## Slider
The slider is the name of the data structure containing the text that was entered. It consist of two list of characters, some metadata and a map of marks.

The ```:before``` keyword contains the list of characters before the cursor in reverse order.

The ```:after``` keyword contains the list of characters after the cursor in normal order.

(So moving the cursor one character is the same as moving the first element from one list to the other.)

```:point```, ```:linenumber```, ```:totallines``` are just meta information to make lookup faster. Their values can be derived from ```:before``` and ```:after```.

```:marks``` is a map of strings to positions, it is used to "save" points when moving around the slider. Those points may be related to selection or temporary points used when analysing the text structure for syntax highligting e.t.c.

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
When the text is wrapped, a new slider is created with "\n" characters placed were the wrap is calculated.

Also the text is moved in relation to the tow (top-of-window) which is were the first visual charater is located.

In short: This a restructuring of the text to fit a window, with only some parts of the text being visible. For later syntax highlighting only the visual parts are needed.

The real cursor position is captured in ```:marks```, so the cursor glyph can be drawn at the right place.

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
Syntax highlight information is inserted into the slider. They are small maps with keys ```:face``` and ```:bgface```, to specify changes to foreground and background color.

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
The slider with highlighted text is split into a list of lines, where the number of lines matches the number of rows on the window, where the text is displayed. So this is close the finel representation of the window content.

Each lines can be compared to the lines of what is currently displayed, so only different lines are needed to be redrawn.

```clojure
(
   (  "(" {:face :type1, :bgface :plain} "d" "e" "f" "n"
      {:face :type2, :bgface :plain} " " "m" "y" "f" "u" "n")

   (  {:face :plain, :bgface :plain} " " " " "[" "]")

   (  " " " " "(" "p" "r" "i" "n" {:face :plain, :bgface :cursor2} "t"
      {:face :plain, :bgface :plain} "l" "n" " "
      {:face :string, :bgface :plain} "\"" "T" "h" "i" "s" " " "i" "s" " ")

   (  {:face :string, :bgface :plain} "a" " " "l" "o" "n" "g"
      " " "l" "i" "n" "e" "\"" {:face :plain, :bgface :plain} ")" ")")

   (  "")
)
```

## Rendered lines
The rendered lines are generated from the lines split above and the information from the window, containing display information. The result is a list of lines with information about which row and which column on the display the line should be printed.

```clojure
({:column 44, :row 1, :line ("(" {:face :type1, :bgface :plain} "d" "e" "f" "n"
                             {:face :type2, :bgface :plain} " " "m" "y" "f" "u" "n")}
 {:column 44, :row 2, :line ({:face :plain, :bgface :plain} " " " " "[" "]")}
 {:column 44, :row 3, :line (" " " " "(" "p" "r" "i" "n" {:face :plain, :bgface :cursor2} "t"
                             {:face :plain, :bgface :plain} "l" "n" " "
                             {:face :string, :bgface :plain} "\"" "T" "h" "i" "s" " "
                             "i" "s" " ")}
 {:column 44, :row 4, :line ({:face :string, :bgface :plain} "a" " " "l" "o" "n" "g"
                             " " "l" "i" "n" "e" "\"" {:face :plain, :bgface :plain} ")" ")")}
 {:column 44, :row 5, :line ("")})

```

A complete display will be determined by a list of rendered lines structures.

## With console escape codes