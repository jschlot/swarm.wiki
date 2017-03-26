# Welcome to the swarm wiki!

Swarm is a game based on buzzfeed style quizzes, telltale games, the old choose your own adventures series of books, and 1980s pop culture. 

Swarm works by presenting a `player` with a `story` that contains an `episode` list. Each `episode` has many "choose your own" style `chapter` objects. Each `choice` sets `alignment` scores and sends you to another location in the `chapter`. 

As the `player` progresses through the `story`, they are cast into their overall `champion alignment`. Additional gameplay is then dictated based on alterations based on this `champion alignment`.

## Alignments

Story progress and optional sets of text (or decisions) that are presented to the player are governed by the alignment system.  A player is always reduced down to a single `champion alignment`. (e.g. A character is `good` or `evil`).

### Alignments are individual variables

There are no inherent connections between the different `alignment` options. For example, `good` and `evil` alignments are not mutually exclusive. It's recommended to stick with a low set of alignments so your choices can easily aggregate a `champion alignment`.

**Defaults**

The default `alignment` list is a holdover from Dungeon and Dragons: 

* `Good`
* `Evil`
* `Lawful`
* `Chaotic`
* `Neutral`

### Alignments increment over time

When a `player` makes choices in the `story`, a `choice` will be assigned an `alignment` and a `weight`. Making this `choice` will increment the count of choices made by `alignment`, and an `alignment score` will be computed based on a choice `weight` added to the `alignment score`. 

**Overall Calculation by Alignment (pseudocode)**

`alignment previous score` + `choice weight` = `new alignment score`

### A player always reduces down to a single champion alignment

A `player` is always assigned an `alignment` which is the `alignment` with the highest `overall score`. In the event of a tie, the last altered alignment will win.

### Chapters can be forked by champion alignment

The `body` text can vary based on `champion alignment`. When a `body` is evaluated for display, we check first if there is a specified match for `champion alignment`, and display that when present; otherwise, we display the default.

## Story Structure

### Stories are structured as an array of episodes

Every `story` has an `index.js` that contains some story `metadata`, as well as an `episode` list, which are references to individual `episode` files contained in the same directory. Every `episode` has a `start` chapter.

### Each episode has a chapter dictionary

Every `episode` has a file that contains a `chapter` dictionary.  

### Each chapter has a body of text and at least one option

Every `chapter` has metadata, a `body` of text and an `option` array.

**Body**

The text `body` is forked by either matching a player's `champion alignment`, or displaying `default`.

**Option Array**

Unless this is the end `chapter`, a `chapter` must have at least one `option`. 

### Each option has the ability to updated a weighted alignment score

Every `option` has an `alignment` and a `weight` for it's impact of effect.

### Each option has the ability to set which chapter is next

Every `option` has a route to the next `chapter`. When you choose this `option`, it sends you to a next `chapter`, and will continue to do so, until the player lands on `chapter` that has no `option` list.

### If there are no options in a chapter, then it's considered the end of the episode.

If there is no `option` list in a `chapter`, a `back to home` link is presented, which takes the `player` to the `episode select screen`.

### If there are no `episode end` chapters

If you set up an infinite loop, we'll let you.