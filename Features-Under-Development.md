# Overview

This page serves as a Wish and To Do lists, and definition of new features like, for example, new keywords. One of the objectives is to prepare development, designing a guiding path for the features to be implemented. This will allow developers (testers and programmers) to remove waste and prioritize features.

## Template for proposals

We want people to be free in the way they propose features, but a guiding model would act like a checklist. For example, by following these principles: What?, Why?, When?, Who?, How?

## Features List
(where we actually show proposals)

### [Press Keys]
* **What:** A keyword
* **Why:** To allow sending named keys, normal text, and use of modifiers keys like CONTROL, ALT and SHIFT.
* **When:** It started being designed in 2014. Hopefully will be released in v1.5.
* **Who:** Is has been developed/designed by @HelioGuilherme66, @zephraph, @pekkaklarck, @Tset-Noitamotua, @aaltat and others...
* **How:** Example of use: `Press Keys | textarea | CONTROL+V`
* **Discussion (live at [#498](https://github.com/rtomac/robotframework-selenium2library/issues/498)):**
    * It will replace [Press Key]
    * [1] It won't send mixed text with named keys (**open**) (see [2])
      * In this case the full mixed text must be split into new lines of `Press Keys`, or cells. Examples: `Press Keys | textarea | END` ==> Presses the key END because is in a single cell
`Press Keys | textarea | This is the END` == This is the END
    * Separator for modifier keys is the plus sign ('+')
    * There will be the option `separator=` or `sep=` (**open**)
    * A modifier key followed by separator and text, means holding down the modifier key while typing text and releasing afterwards
    * There will be no validation if the keys combinations are safe or problematic for the web page, browser or operating system (kind of "Use at your own risk!" clause)
    * There will be the option `clear=` with default value `False` (**open**)
    * [2] It would send mixed text with named keys (**open**) (see [1])
      * In this case the named keys must be enclosed by the separator. The separator must be escaped if wanted to be used as a normal character. Examples:
`Press Keys | textarea | Mixed t+BACKSPACE+SHIFT+t+ext` == Mixed Text (note the last + not printed)
`Press Keys | textarea | Type \\+BACKSPACE\\+SHIFT\\+t+ext` == Type +BACKSPACE+SHIFT+t+ext
`Press Keys | textarea | END` ==> Presses the key END because is in a single cell
`Press Keys | textarea | This is the END` == This is the END (because is not enclosed in +)
    * [3] It won't send numeric ASCII codes (\\09) (**open**) (see [4])
    * [4] It would send numeric ASCII codes (\\09) (**open**) (see [3] and [5])
    * [5] To escape numeric ASCII codes we enclose with separator (+09+) (**open**) (see [3] and [4])
    * There will be the option `delay=` with default value `0` (**open**)
      * This option will cause a delay in seconds between pressing the keys passed in different cells, or between keys if a single cell. Examples:
`Press Keys | textarea | Keys1 | Keys2 | delay= 0.5 seconds` == Types "Keys1", waits 0.5 seconds and types "Keys2"
`Press Keys | textarea | Keys1 | delay= 0.5 seconds` == Types "K" waits 0.5 seconds, types "e" waits 0.5 seconds, ..., types "1"




 