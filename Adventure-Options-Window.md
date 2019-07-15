# Adventure Options Window

![Adventure Options Window screenshot](assets/ui/adventure-options-window/screenshot.jpg)

Contains various actions to perform in game.

Closable using **ESC** key.

## Background

![Adventure Options Window background](assets/ui/adventure-options-window/background.jpg)

## View World

![enabled View World button](assets/ui/adventure-options-window/view-world/enabled.png) ![disabled View World button](assets/ui/adventure-options-window/view-world/disabled.png)

Displays the detailed world map. 

Available using **V** key.

## View Puzzle

![enabled View Puzzle button](assets/ui/adventure-options-window/view-puzzle/enabled.png) ![disabled View Puzzle button](assets/ui/adventure-options-window/view-puzzle/disabled.png)

Opens the puzzle window. 

Available using **P** key.

## Cast Spell

![enabled Cast Spell button](assets/ui/adventure-options-window/cast-spell/enabled.png) ![disabled Cast Spell button](assets/ui/adventure-options-window/cast-spell/disabled.png)

Opens the spell book and allows to cast an adventure spell. 

Available using **C** key.

## Dig/Search

![enabled Dig/Search button](assets/ui/adventure-options-window/dig-search/enabled.png) ![disabled Dig/Search button](assets/ui/adventure-options-window/dig-search/disabled.png)

Searches at the active heroes position for the ultimate artifact. 

* If heroes mobility is not full, then the full mobility prompt is displayed,
* If hero is not on clear grounds (no map objects), then the clear grounds prompt is displayed,
* If the ultimate artifact is not burried at this position, then the nothing found prompt is displayed,
* If the ultimate artifact is found, then the congratulations prompt is displayed, closing it opens artifact details prompt.

Available using **D** key.

### Full Mobility Prompt

![Full Mobility Prompt screenshot](assets/ui/adventure-options-window/full-mobility-prompt-screenshot.jpg)

| Type |                              Text                              |
| ---- | :------------------------------------------------------------: |
| Okay | Digging for artifacts requires a full day, try again tomorrow. |

### Clear Grounds Prompt

![Clear Grounds Prompt screenshot](assets/ui/adventure-options-window/full-mobility-prompt-screenshot.jpg)

| Type |              Text               |
| ---- | :-----------------------------: |
| Okay | Try searching on clear grounds. |

### Nothing Found Prompt

![Nothing Found Prompt screenshot](assets/ui/adventure-options-window/nothing-found-prompt-screenshot.jpg)

| Type |                 Text                 |
| ---- | :----------------------------------: |
| Okay | Nothing here.<br/>Where could it be? |

### Congratulations Prompt

![Congratulations Prompt screenshot](assets/ui/adventure-options-window/congratulations-prompt-screenshot.jpg)

| Type |                                              Text                                               |
| ---- | :---------------------------------------------------------------------------------------------: |
| Okay | Congratulations! After spending many hours digging here, you have uncovered the [Artifact Name] |

## Okay

![enabled Okay button](assets/ui/adventure-options-window/okay/enabled.png) ![disabled Okay button](assets/ui/adventure-options-window/okay/disabled.png)

Closes the window.
