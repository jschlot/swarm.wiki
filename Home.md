# Welcome to the swarm wiki!

Swarm is a game based on personality quizzes, telltale games (especially The Walking Dead, Game of Thrones, and Batman games), the old choose your own adventures series of books, and the Dungeon & Dragons Role Playing system.

## Influences
* [Myers-Briggs Type Indicator - Wikipedia](https://en.wikipedia.org/wiki/Myers%E2%80%93Briggs_Type_Indicator)
* [Choose Your Own Adventures - Wikipedia](https://en.wikipedia.org/wiki/Choose_Your_Own_Adventure) 
* [Telltale Games - Wikipedia](https://en.wikipedia.org/wiki/Telltale_Games)
* [Dungeon &amp; Dragons Alignment - Wikipedia](https://en.wikipedia.org/wiki/Alignment_(Dungeons_%26_Dragons))

## Swarm Gameplay

Swarm works by presenting a `player` with a `story` that contains an `episode` list. Each `episode` has many "choose your own" style `chapter` objects. Each `choice` sets `alignment` scores and sends you to another location in the `chapter`. 

As the `player` progresses through the `story`, they are cast into their overall `player alignment`. Additional gameplay is then dictated based on alterations based on this `player alignment`.

**Core Concepts**

* [Alignments](/jschlot/swarm/wiki/Alignments)
* Story Structure

## Story Structure

### Stories are structured as an array of episodes

Every `story` has an `index.js` that contains some story `metadata`, as well as an `episode` list, which are references to individual `episode` files contained in the same directory. Every `episode` has a `start` chapter.

### Each episode has a chapter dictionary

Every `episode` has a file that contains a `chapter` dictionary.  

### Each chapter has a body of text and at least one option

Every `chapter` has metadata, a `body` of text and an `option` array.

**Body**

The text `body` is forked by either matching a player's `player alignment`, or displaying `default`.

**Option Array**

Unless this is the end `chapter`, a `chapter` must have at least one `option`. 

### Each option has the ability to updated a weighted alignment score

Every `option` has an `alignment` and a `weight` for it's impact of effect.

### Each option has the ability to set which chapter is next

Every `option` has a route to the next `chapter`. When you choose this `option`, it sends you to a next `chapter`, and will continue to do so, until the player lands on `chapter` that has no `option` list.

### If there are no options in a chapter, then it's considered the end of the episode.

If there is no `option` list in a `chapter`, a `back to home` link is presented, which takes the `player` to the `episode select screen`.

### If there are no episode ending chapters

If you set up an infinite loop, we'll let you.