# Recruit Troop Window

![](assets/ui/recruit-troop-window/screenshot.jpg)

Allows to recruit a troop.

Available from:
- [Town Window](Town-Window) after clicking on a dwelling,
- [Adventure Window](Adventure-Window) after clicking on a dwelling.

## Background

![](assets/ui/recruit-troop-window/background.jpg)

## Title

![](assets/ui/recruit-troop-window/title-screenshot.jpg)

Title of the window.

|          Text           |
| :---------------------: |
| Recruit [Creature Name] |

## Cost Per Troop

![](assets/ui/recruit-troop-window/cost-per-troop-screenshot.jpg)

Cost of recruiting a single troop.

|                Text                 |
| :---------------------------------: |
| Cost per troop:<br/>[Resource Cost] |

## Creature

![](assets/ui/recruit-troop-window/creature-screenshot.jpg)

An icon representing the recruited creature.

## Available

![](assets/ui/recruit-troop-window/available-screenshot.jpg)

Number of troops available to recruit.

|        Text        |
| :----------------: |
| Available: [Count] |

## Number To Buy

![](assets/ui/recruit-troop-window/number-to-buy-screenshot.jpg)

Number of troops to recruit. Must be between 0 and available count.

| Text                   |
| ---------------------- |
| Number to buy: [Input] |

## Max

![](assets/ui/recruit-troop-window/max/enabled.png) ![](assets/ui/recruit-troop-window/max/disabled.png)

Clicking sets the number to buy to maximum affordable value, but no more than available count.

## Total Resources Cost

![](assets/ui/recruit-troop-window/total-resource-cost-screenshot.jpg)

Total cost of recruiting selected troops.

|                   Text                   |
| :--------------------------------------: |
| Total resource cost:<br/>[Resource Cost] |

## Okay

![](assets/ui/recruit-troop-window/okay/enabled.png) ![](assets/ui/recruit-troop-window/okay/disabled.png)

Clicking confirms recruitment, closes the window, subtracts total cost from resources and adds troop to army. Disabled in no troops available. 

If there are no free slots in the army and troops can't be combined, the window is closed and the no room in garrison prompt is displayed.

### No Room In Garrison Prompt

![](assets/ui/recruit-troop-window/no-room-in-garrison-prompt-screenshot.jpg)

| Type |                      Text                       |
| ---- | :---------------------------------------------: |
| Okay | There is no room in the garrison for this army. |

## Cancel

![](assets/ui/recruit-troop-window/cancel/enabled.png) ![](assets/ui/recruit-troop-window/cancel/disabled.png)

Clicking closes the window.
