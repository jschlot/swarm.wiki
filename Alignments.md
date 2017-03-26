## Alignments

The `story` presents prose and asks the `player` to make decisions; each `option` in a set of decisions rate a weighted `alignment` score. When a player chooses an `option`, the associated `alignment score` is updated. A player is always reduced down to a single `player alignment`. (e.g. A character is `good` or `evil`).

### Alignments are individual variables

There are no inherent connections between the different `alignment` options. For example, `good` and `evil` alignments are not mutually exclusive. It's recommended to stick with a low set of alignments so your choices can easily aggregate a `player alignment`.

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

### A player always reduces down to a single player alignment

A `player` is always assigned an `alignment` which is the `alignment` with the highest `overall score`. In the event of a tie, the last altered alignment will win.

### Chapters can be forked by player alignment

The `body` text can vary based on `player alignment`. When a `body` is evaluated for display, we check first if there is a specified match for `player alignment`, and display that when present; otherwise, we display the default.