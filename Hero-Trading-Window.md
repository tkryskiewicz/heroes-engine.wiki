# Hero Trading Window

![](assets/ui/hero-trading-window/screenshot.jpg)

Allows friendly heroes to exchange troops and artifacts.

## Background

![](assets/ui/hero-trading-window/background.jpg)

## Title

![](assets/ui/hero-trading-window/title-screenshot.jpg)

Displays window title.

| Text                                         |
| -------------------------------------------- |
| [Trading Hero Name] meets [Traded Hero Name] |

## Hero Portrait

![](assets/heroes/lord-kilburn/portrait.jpg) ![](assets/heroes/rebecca/portrait.jpg)

Clicking opens [Hero Window](Hero-Window) for the selected hero (without the ability to dismiss).

## Army

![](assets/ui/hero-trading-window/army-screenshot.jpg)

Displays hero armies.

### Empty Slot

![](assets/ui/hero-trading-window/empty-slot-screenshot.jpg)

An empty troop slot.

| Image                                             |
| ------------------------------------------------- |
| ![](assets/ui/hero-trading-window/empty-slot.jpg) |

### Troop

![](assets/ui/hero-trading-window/troop-screenshot.jpg)

Displays the creature and count of a given troop.

### Selecting Troop

![](assets/ui/hero-trading-window/select-troop-screenshot.jpg) 

![](assets/ui/hero-trading-window/selected-troop-screenshot.jpg)

Clicking on a troop selects it.

| Selection Image                                        |
| ------------------------------------------------------ |
| ![](assets/ui/hero-trading-window/troop-selection.png) |

### Troop Details

![](assets/ui/hero-trading-window/troop-details-screenshot.jpg)

Clicking on a selected troop opens [Troop Details Window](Troop-Details-Window).

#### Dismissing Troop

Hero's army must have at least one troop. Troop dismissal is not available when viewing details for the only troop in the army.

### Moving Troop

![](assets/ui/hero-trading-window/move-troop-screenshot.jpg)

![](assets/ui/hero-trading-window/moved-troop-screenshot.jpg)

Clicking on an empty slot while a troop is selected moves it to that slot. Moving is possible within one army, as well as between both armies.

### Exchanging Troops

![](assets/ui/hero-trading-window/exchange-troops-screenshot.jpg)

![](assets/ui/hero-trading-window/exchanged-troops-screenshot.jpg)

Clicking on a troop while a different troop is selected swaps those troops slots. Exchanging is possible within one army, as well as between both armies.

### Redistributing Troops

![](assets/ui/hero-trading-window/redistribute-troops-screenshot.jpg)

![](assets/ui/hero-trading-window/redistributed-troops-screenshot.jpg)

If **SHIFT** key is pressed when moving or exchanging troops opens redistribute troops prompt. Confirming moves entered troop count to target army. Canceling closes the prompt and unselects the troop.

#### Redistribute Troops Prompt

![](assets/ui/hero-trading-window/redistribute-troops-prompt-screenshot.jpg)

| Type        |                                                 Text                                                  |
| ----------- | :---------------------------------------------------------------------------------------------------: |
| Okay/Cancel | Move how many peassant troops from [Trading Hero Name] to [Traded Hero Name]?<br/><br/>[Number Input] |

## Artifacts

## Exit

![](assets/ui/hero-trading-window/exit/enabled.png) ![](assets/ui/hero-trading-window/exit/disabled.png)

Closes the window.
