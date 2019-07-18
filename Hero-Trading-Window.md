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

## Armies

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

Clicking on an empty slot while a troop is selected moves it to that slot and unselects. Moving is possible within one army, as well as between both armies.

### Exchanging Troops

![](assets/ui/hero-trading-window/exchange-troops-screenshot.jpg)

![](assets/ui/hero-trading-window/exchanged-troops-screenshot.jpg)

Clicking on a troop while a different troop is selected swaps those troops slots and clears the selection. Exchanging is possible within one army, as well as between both armies.

### Redistributing Troops

![](assets/ui/hero-trading-window/redistribute-troops-screenshot.jpg)

![](assets/ui/hero-trading-window/redistributed-troops-screenshot.jpg)

If **SHIFT** key is pressed when moving or exchanging troops opens redistribute troops prompt. Confirming moves entered troop count to target army. Canceling closes the prompt and unselects the troop.

#### Redistribute Troops Prompt

![](assets/ui/hero-trading-window/redistribute-troops-prompt-screenshot.jpg)

Maximum possible count is redistributed troop count or, when redistributing heroes only troop, troop count - 1. 

| Type        |                                                 Text                                                  |
| ----------- | :---------------------------------------------------------------------------------------------------: |
| Okay/Cancel | Move how many peassant troops from [Trading Hero Name] to [Traded Hero Name]?<br/><br/>[Number Input] |

## Artifacts

![](assets/ui/hero-trading-window/artifacts/artifacts-screenshot.jpg)

Displays artifacts owned by both heroes.

### Empty Slot

![](assets/ui/hero-trading-window/artifacts/empty-slot-screenshot.jpg)

An empty artifact slot.

| Image                                                       |
| ----------------------------------------------------------- |
| ![](assets/ui/hero-trading-window/artifacts/empty-slot.jpg) |

### Artifact

![](assets/ui/hero-trading-window/artifacts/artifact-screenshot.jpg)

Displays an artifact.

### Selecting Artifact

![](assets/ui/hero-trading-window/artifacts/select-artifact-screenshot.jpg)

![](assets/ui/hero-trading-window/artifacts/selected-artifact-screenshot.jpg)

Clicking on an artifact selects it. Clicking on a non-tradable artifact opens item not tradable prompt.

### Artifact Details

![](assets/ui/hero-trading-window/artifacts/artifact-details-screenshot.jpg)

Clicking on a selected artifact opens artifact details prompt.

#### Artifact Details Prompt

![](assets/ui/hero-trading-window/artifacts/artifact-details-prompt-screenshot.jpg)

### Moving Artifact

![](assets/ui/hero-trading-window/artifacts/move-artifact-screenshoot.jpg) 

![](assets/ui/hero-trading-window/artifacts/moved-artifact-screenshot.jpg)

Clicking on an empty slot, while an artifact is selected, moves the artifact to that slot and unselects it.

#### Moving Artifact Between Heroes

![](assets/ui/hero-trading-window/artifacts/move-artifact-heroes-screenshot.jpg) 

![](assets/ui/hero-trading-window/artifacts/moved-artifact-heroes-screenshot.jpg) 

Moving artifacts between heroes is also possible. Same rules apply.

### Exchanging Artifacts

![](assets/ui/hero-trading-window/artifacts/exchange-artifacts-screenshot.jpg)

![](assets/ui/hero-trading-window/artifacts/exchanged-artifacts-screenshot.jpg)

Clicking on an artifact, while another artifact is selected, swaps those artifacts slots. Clicking on a non-tradable artifact opens item not tradable prompt.

#### Exchanging Artifacts Between Heroes

![](assets/ui/hero-trading-window/artifacts/exchange-artifacts-heroes-screenshot.jpg)

![](assets/ui/hero-trading-window/artifacts/exchanged-artifacts-heroes-screenshot.jpg)

Exchanging artifacts between heroes is also possible. Same rules apply.

### Item Not Tradable Prompt

![](assets/ui/hero-trading-window/artifacts/item-not-tradable-prompt.jpg)

| Text                       |
| -------------------------- |
| This item can't be traded. |

## Exit

![](assets/ui/hero-trading-window/exit/enabled.png) ![](assets/ui/hero-trading-window/exit/disabled.png)

Closes the window.
