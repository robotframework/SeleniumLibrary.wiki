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
* **Who:** Is has been developed/designed by @HelioGuilherme66, @zephraph, @pekkaklarck and others...
* **How:** Example of use: `Press Keys    textarea    CONTROL+V`
* **Discussion:**
    * It will replace [Press Key]
    * It won't send mixed text with named keys
    * Separator for modifier keys is the plus sign ('+')
    * A modifier key followed by text, means holding down the modifier key while typing text and releasing afterwards
    * There will be no validation if the keys combinations are safe or problematic for the web page, browser or operating system (kind of "Use at your own risk!" clause)
 


 