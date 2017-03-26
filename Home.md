# Welcome to the swarm wiki!

## Story Structure

### 1. Stories are structured as an array of episodes

Every story has an index.js that contains some story metadata, as well as a list of episodes, which are references to individual story files contained in the same directory.

### 2. each episode has a linked list set of chapters

Every episode has a file that contains episode metadata, as well as a dictionary of chapters.

### 3. each chapter has a story text and at least one option

Every chapter has metadata, a body of text (which one is presented is based on overall alignment), and a array of options.

### 4. each option can set weighted alignment scores, and can choose which chapter is next

Every option has a it's metadata, text for the option button, an alignment this affects, a weight for it's impact of effect, and a route to the next chapter.

### 5. if there are no more chapters, then we proceed to the story screen

There is at least one chapter that has no options in a story that you want to end. When that happens, the paging system will present a "back to home" style link that takes you back to the episode list.