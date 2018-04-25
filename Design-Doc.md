Design for Full Text
Loosely following this guide to make this doc: https://people.eecs.berkeley.edu/~kubitron/courses/cs162-F06/design.html

We will be implementing the full-text search feature using a prefix trie by implementing the Aho-Corasick algorithm. (detailed https://www.geeksforgeeks.org/aho-corasick-algorithm-pattern-searching/)

To implement this, we will need the following:

### For the shell:

```<return type> loadFile(<~path/file.txt>);```

Loads texts file from path into program.

```<return type> displayNext();```


Displays the next match. Includes wrap-around (after match 10/10, go back to 1/10).


```<return type> displayPrevious();```


Displays the previous match. Includes wrap-around (after match 1/10, go to 10/10).


```<return type> showMatch(int lines_before, int lines_after);```


Displays the current match and x lines before and y lines after the matched word.


```void userInput(...);```


**[please expand methods for user input]**


Displays the 
### For the search:

```<return type> preprocess();```



Builds the tries. Has a thing to store failed attempts and successes. Returns match(es).


```<return type> findMatch();```


Calls `preprocess()`. Calls `showMatch()` to show first match. Iterates through matches with user input via `displayNext()` and `displayPrevious()`.

### For output:

```void output(<object type> output, FILE out1);```

Outputs to either stdout or into another file (as required by project specifications).

