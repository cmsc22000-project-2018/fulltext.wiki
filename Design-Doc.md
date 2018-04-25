Design for Full Text
Loosely following this guide to make this doc: https://people.eecs.berkeley.edu/~kubitron/courses/cs162-F06/design.html

We will be implementing the full-text search feature using a prefix trie by implementing the Aho-Corasick algorithm. (detailed https://www.geeksforgeeks.org/aho-corasick-algorithm-pattern-searching/) The search pattern would be implemented with regular expression. (reference https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference )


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

[Need for a procedure to determine the end of input string? Is findMatch() initiated after perhaps <enter> key? Should this be included as part of inputSearchStr() or inputCommands()?]
```void inputSearchStr(...);```
	Takes in user input search string. Initiates findMatch().

[Should inputCommands be a separate procedure or should the specific commands be inputs to displayNext() and displayPrevious()?]
```void inputCommands(...);```
	Takes in user input key strings. Helps user navigate between displayNext() and displayPrevious(). For example, “n” / “N” for next and “p” / “P” for previous.


[```void userInput(...);```]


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

