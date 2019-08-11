# Adventure Options Window

![](assets/ui/adventure-options-window/screenshot.jpg)

Contains various actions to perform in game.

Available from:
- [Adventure Buttons](Adventure-Buttons) by clicking on adventure options,
- [Adventure Window](Adventure-Window) using **A** key.

Closable using **ESC** key.

## Background

![](assets/ui/adventure-options-window/background.jpg)

## View World

![](assets/ui/adventure-options-window/view-world/enabled.png) ![](assets/ui/adventure-options-window/view-world/disabled.png)

Displays the detailed [World Map Window](World-Map-Window).

Available using **V** key.

## View Puzzle

![](assets/ui/adventure-options-window/view-puzzle/enabled.png) ![](assets/ui/adventure-options-window/view-puzzle/disabled.png)

Opens [Puzzle Window](Puzzle-Window).

Available using **P** key.

## Cast Spell

![](assets/ui/adventure-options-window/cast-spell/enabled.png) ![](assets/ui/adventure-options-window/cast-spell/disabled.png)

Closes the window, opens [Spell Book Window](Spell-Book-Window) and allows to cast an adventure spell. If hero doesn't own a spell book or no adventure spells are available, no spells prompt is displayed instead.

Available using **C** key.

### No Spells Prompt

![](assets/ui/adventure-options-window/no-spells-prompt.jpg)

| Type |        Text        |
| ---- | :----------------: |
| Okay | No spells to cast. |

## Dig/Search

![](assets/ui/adventure-options-window/dig-search/enabled.png) ![](assets/ui/adventure-options-window/dig-search/disabled.png)

Searches at the active heroes position for the ultimate artifact.

* If heroes mobility is not full, then the full mobility prompt is displayed,
* If hero is not on clear grounds (no map objects), then the clear grounds prompt is displayed,
* If the ultimate artifact is not burried at this position, then the nothing found prompt is displayed,
* If the ultimate artifact is found, then the congratulations prompt is displayed, closing it opens artifact details prompt.

Available using **D** key.

### Full Mobility Prompt

![](assets/ui/adventure-options-window/full-mobility-prompt-screenshot.jpg)

| Type |                              Text                              |
| ---- | :------------------------------------------------------------: |
| Okay | Digging for artifacts requires a full day, try again tomorrow. |

### Clear Grounds Prompt

![](assets/ui/adventure-options-window/full-mobility-prompt-screenshot.jpg)

| Type |              Text               |
| ---- | :-----------------------------: |
| Okay | Try searching on clear grounds. |

### Nothing Found Prompt

![](assets/ui/adventure-options-window/nothing-found-prompt-screenshot.jpg)

| Type |                 Text                 |
| ---- | :----------------------------------: |
| Okay | Nothing here.<br/>Where could it be? |

### Congratulations Prompt

![](assets/ui/adventure-options-window/congratulations-prompt-screenshot.jpg)

| Type |                                              Text                                               |
| ---- | :---------------------------------------------------------------------------------------------: |
| Okay | Congratulations! After spending many hours digging here, you have uncovered the [Artifact Name] |

## Okay

![](assets/ui/adventure-options-window/okay/enabled.png) ![](assets/ui/adventure-options-window/okay/disabled.png)

Closes the window.
