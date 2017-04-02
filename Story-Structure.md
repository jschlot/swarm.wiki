# Story Structure

## Stories contains metadata

Story metadata includes:

* `title` - shows up in the `episode selection screen`, as well as the `choose a story screen` (TBD)
* `keywords` - used for search matching
* `description` - shows up under the title on the `episode selection screen`


## Stories are structured as an array of episodes

Every `story` is installed inside of the `stories` folder in `index.js` that contains some story `metadata`, as well as an `episode` list, which are references to individual `episode` files contained in the same directory. Every `episode` has a `start` chapter.

## Each episode has a chapter set

Every `episode` has a file that contains a `chapter` set. Each set lives in it's own file, for readability.  

## Each chapter has a body of text and at least one option

Every `chapter` has metadata, a `body` of text and an `option` array.

### Body

The text `body` is forked by either matching a player's `player alignment`, or displaying `default`.

### Option Array

Unless this is the end `chapter`, a `chapter` must have at least one `option`. 

### Each option has the ability to updated a weighted alignment score

Every `option` has an `alignment` and a `weight` for it's impact of effect.

### Each option has the ability to set a toggle switch

Every `option` can have an optional `toggle` to set if chosen.

### Each option has the ability to be conditionally shown

Every `option` can have a conditional` block that sets rules for display

### The Rules

* `alignment` equals current `player alignment`
* `contains` matches one or more `toggle`, all that are referenced must matched

### Each option has the ability to set which chapter is next

Every `option` has a route to the next `chapter`. When you choose this `option`, it sends you to a next `chapter`, and will continue to do so, until the player lands on `chapter` that has no `option` list.

### If there are no options in a chapter, then it's considered the end of the episode.

If there is no `option` list in a `chapter`, a `back to home` link is presented, which takes the `player` to the `episode select screen`.

### If there are no episode ending chapters

If you set up an infinite loop, we'll let you.