# Hero Window

- [Introduction](#introduction)
- [Background](#background)
- [Title](#title)
- [Status Text](#status-text)
- [Hero Portrait](#hero-portrait)
- [Hero Statistics](#hero-statistics)
  - [Attack Skill](#attack-skill)
    - [Background](#background-1)
    - [Attack Skill Details Prompt](#attack-skill-details-prompt)
  - [Defense Skill](#defense-skill)
    - [Background](#background-2)
    - [Defense Skill Details Prompt](#defense-skill-details-prompt)
  - [Spell Power](#spell-power)
    - [Background](#background-3)
    - [Spell Power Details Prompt](#spell-power-details-prompt)
  - [Knowledge](#knowledge)
    - [Background](#background-4)
    - [Knowledge Details Prompt](#knowledge-details-prompt)
  - [Additional Characteristics](#additional-characteristics)
    - [Morale](#morale)
      - [Bad Morale](#bad-morale)
        - [Bad Morale Details Prompt](#bad-morale-details-prompt)
      - [Neutral Morale](#neutral-morale)
        - [Neutral Morale Details Prompt](#neutral-morale-details-prompt)
      - [Good Morale](#good-morale)
        - [Good Morale Details Prompt](#good-morale-details-prompt)
    - [Luck](#luck)
      - [Bad Luck](#bad-luck)
        - [Bad Luck Details Prompt](#bad-luck-details-prompt)
      - [Neutral Luck](#neutral-luck)
        - [Neutral Luck Details Prompt](#neutral-luck-details-prompt)
      - [Good Luck](#good-luck)
        - [Good Luck Details Prompt](#good-luck-details-prompt)
    - [Experience](#experience)
      - [Experience Details Prompt](#experience-details-prompt)
- [Crest](#crest)
- [Army](#army)
  - [Empty Slot](#empty-slot)
  - [Troop](#troop)
  - [Selecting Troop](#selecting-troop)
  - [Troop Details](#troop-details)
    - [Dismissing Troop](#dismissing-troop)
  - [Moving Troop](#moving-troop)
  - [Exchanging Troops](#exchanging-troops)
- [Artifacts](#artifacts)
  - [Empty Slot](#empty-slot-1)
  - [Artifact](#artifact)
  - [Spell Book](#spell-book)
    - [No Spells Prompt](#no-spells-prompt)
  - [Ultimate Artifact](#ultimate-artifact)
- [Dismiss](#dismiss)
  - [Dismiss Hero Prompt](#dismiss-hero-prompt)
- [Exit](#exit)
- [Viewing Only](#viewing-only)

## Introduction

![](assets/ui/hero-window/screenshot.jpg)

Shows hero details.

Available from:
- [Adventure Window](Adventure-Window), by clicking on selected hero,
- [Locators](Locators), by clicking on selected hero,
- [Hero Trading Window](Hero-Trading-Window), by clicking on hero portrait,
- [Recruit Hero Window](Recruit-Hero-Window), by clicking on hero portrait (for viewing only).

Closable using **ESC** key.

## Background

![](assets/ui/hero-window/background.jpg)

## Title

![](assets/ui/hero-window/hero-title-screenshot.jpg)

Displays hero title.

## Status Text

![](assets/ui/hero-window/status-text-screenshot.jpg)

Default value is "Hero Screen".

## Hero Portrait

![](assets/heroes/lord-kilburn/portrait.jpg)

Shows hero portrait.

## Hero Statistics

![](assets/ui/hero-window/skills/skills-screenshot.jpg)

Shows various hero statistics. Clicking on any of them opens a prompt with its description.

### Attack Skill

![](assets/ui/hero-window/skills/attack-skill-screenshot.jpg)

Displays hero's attack skill value. Hovering changes status text to "View Attack Skill Info".

#### Background

![](assets/ui/hero-window/skills/attack-skill-background.jpg)

#### Attack Skill Details Prompt

![](assets/ui/hero-window/skills/attack-skill-prompt-screenshot.jpg)

| Type |                                           Text                                            |
| ---- | :---------------------------------------------------------------------------------------: |
| Okay | Attack Skill<br/><br/>Your attack skill is a bonus added to each creature's attack skill. |

### Defense Skill

![](assets/ui/hero-window/skills/defense-skill-screenshot.jpg)

Displays hero's defense skill value. Hovering changes status text to "View Defense Skill Info".

#### Background

![](assets/ui/hero-window/skills/defense-skill-background.jpg)

#### Defense Skill Details Prompt

![](assets/ui/hero-window/skills/defense-skill-prompt-screenshot.jpg)

| Type |                                             Text                                             |
| ---- | :------------------------------------------------------------------------------------------: |
| Okay | Defense Skill<br/><br/>Your defense skill is a bonus added to each creature's defense skill. |

### Spell Power

![](assets/ui/hero-window/skills/spell-power-screenshot.jpg)

Displays hero's spell power value. Hovering changes status text to "View Spell Power Info".

#### Background

![](assets/ui/hero-window/skills/spell-power-background.jpg)

#### Spell Power Details Prompt

![](assets/ui/hero-window/skills/spell-power-prompt-screenshot.jpg)

| Type |                                       Text                                       |
| ---- | :------------------------------------------------------------------------------: |
| Okay | Spell Power<br/><br/>Your spell power determines the length or power of a spell. |

### Knowledge

![](assets/ui/hero-window/skills/knowledge-screenshot.jpg)

Displays hero's knowledge value. Hovering changes status text to "View Knowledge Info".

#### Background

![](assets/ui/hero-window/skills/knowledge-background.jpg)

#### Knowledge Details Prompt

![](assets/ui/hero-window/skills/knowledge-prompt-screenshot.jpg)

| Type |                                          Text                                           |
| ---- | :-------------------------------------------------------------------------------------: |
| Okay | Knowledge<br/><br/>Your knowledge is the number of each spell you are able to memorize. |

### Additional Characteristics

![](assets/ui/hero-window/additional-characteristics-screenshot.jpg)

Hovering changes status text to "Additional hero characteristics".

#### Morale

Opens morale details prompt.

##### Bad Morale

![](assets/ui/hero-window/morale/bad-morale-screenshot-1.jpg) ![](assets/ui/hero-window/morale/bad-morale-screenshot-2.jpg) ![](assets/ui/hero-window/morale/bad-morale-screenshot-3.jpg)

Hovering changes status text to "View Bad Morale Info".

| Image                                            |
| ------------------------------------------------ |
| ![](assets/ui/hero-window/morale/bad-morale.png) |

###### Bad Morale Details Prompt

![](assets/ui/hero-window/morale/bad-morale-prompt-screenshot.jpg)

| Type |                                                                Text                                                                 |
| ---- | :---------------------------------------------------------------------------------------------------------------------------------: |
| Okay | Bad Morale<br/><br/>Bad morale may cause your armies to freeze in combat.<br/><br/>Current Morale Modifiers:<br/>[Morale Modifiers] |

##### Neutral Morale

![](assets/ui/hero-window/morale/neutral-morale-screenshot.jpg)

Hovering changes status text to "View Neutral Morale Info".

| Image                                                |
| ---------------------------------------------------- |
| ![](assets/ui/hero-window/morale/neutral-morale.png) |

###### Neutral Morale Details Prompt

![](assets/ui/hero-window/morale/neutral-morale-prompt-screenshot.jpg)

| Type |                                                                                Text                                                                                |
| ---- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| Okay | Neutral Morale<br/><br/>Neutral morale means your armies will never be blessed with extra attacks or freeze in combat.<br/><br/>Current Morale Modifiers:<br/>none |

##### Good Morale

![](assets/ui/hero-window/morale/good-morale-screenshot-1.jpg) ![](assets/ui/hero-window/morale/good-morale-screenshot-2.jpg) ![](assets/ui/hero-window/morale/good-morale-screenshot-3.jpg)

Hovering changes status text to "View Good Morale Info".

| Image                                             |
| ------------------------------------------------- |
| ![](assets/ui/hero-window/morale/good-morale.png) |

###### Good Morale Details Prompt

![](assets/ui/hero-window/morale/good-morale-prompt-screenshot.jpg)

| Type |                                                                   Text                                                                   |
| ---- | :--------------------------------------------------------------------------------------------------------------------------------------: |
| Okay | Good Morale<br/><br/>Good morale may give your armies extra attacks in combat.<br/><br/>Current Morale Modifiers:<br/>[Morale Modifiers] |

#### Luck

Opens luck details prompt.

##### Bad Luck

NOTE: Although bad luck is not possible in game, assets and texts are still present.

Hovering changes status text to "View Bad Luck Info".

| Image                                        |
| -------------------------------------------- |
| ![](assets/ui/hero-window/luck/bad-luck.png) |

###### Bad Luck Details Prompt

| Type |                                                                                   Text                                                                                   |
| ---- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| Okay | Bad Luck<br/><br/>Bad luck sometimes falls on your armies in combat, causing their attacks to only do half damage.<br/><br/>Current Luck Modifiers:<br/>[Luck Modifiers] |

##### Neutral Luck

![](assets/ui/hero-window/luck/neutral-luck-screenshot.jpg)

Hovering changes status text to "View Neutral Luck Info".

| Image                                            |
| ------------------------------------------------ |
| ![](assets/ui/hero-window/luck/neutral-luck.png) |

###### Neutral Luck Details Prompt

![](assets/ui/hero-window/luck/neutral-luck-prompt-screenshot.jpg)

| Type |                                                                         Text                                                                         |
| ---- | :--------------------------------------------------------------------------------------------------------------------------------------------------: |
| Okay | Neutral Luck<br/><br/>Neutral luck means your armies will never get lucky or unlucky attacks on the enemy.<br/><br/>Current Luck Modifiers:<br/>none |

##### Good Luck

![](assets/ui/hero-window/luck/good-luck-screenshot-1.jpg) ![](assets/ui/hero-window/luck/good-luck-screenshot-2.jpg) ![](assets/ui/hero-window/luck/good-luck-screenshot-3.jpg)

Hovering changes status text to "View Good Luck Info".

| Image                                         |
| --------------------------------------------- |
| ![](assets/ui/hero-window/luck/good-luck.png) |

###### Good Luck Details Prompt

![](assets/ui/hero-window/luck/good-luck-prompt-screenshot.jpg)

| Type |                                                                             Text                                                                             |
| ---- | :----------------------------------------------------------------------------------------------------------------------------------------------------------: |
| Okay | Good Luck<br/><br/>Good luck sometimes lets your armies get lucky attacks (double strength) in combat.<br/><br/>Current Luck Modifiers:<br/>[Luck Modifiers] |

#### Experience

![](assets/ui/hero-window/experience-screenshot.jpg)

Opens experience details prompt. Hovering changes status text to "View Experience Info".

##### Experience Details Prompt

![](assets/ui/hero-window/experience-prompt-screenshot.jpg)

| Type |                                                     Text                                                      |
| ---- | :-----------------------------------------------------------------------------------------------------------: |
| Okay | Level [Current Level]<br/><br/>Current experience [Current Experience]<br/>Next level [Next Level Experience] |

## Crest

Opens [Kingdom Overview Window](Kingdom-Overview-Window). Hovering changes status text to "Kingdom Overview".

## Army

![](assets/ui/hero-window/army/army-screenshot.jpg)

Displays hero's army. There are 5 available troop slots total.

### Empty Slot

![](assets/ui/hero-window/army/empty-slot-screenshot.jpg)

Hovering changes status text to "Empty".

| Image                                          |
| ---------------------------------------------- |
| ![](assets/ui/hero-window/army/empty-slot.jpg) |

### Troop

![](assets/ui/hero-window/army/troop-screenshot.jpg)

Displays the creature and count of a given troop.

### Selecting Troop

![](assets/ui/hero-window/army/select-troop-screenshot.jpg)

Hovering over a troop changes status text to "Select [Creature Name]". Clicking selects that troop.

| Selection Image                                     |
| --------------------------------------------------- |
| ![](assets/ui/hero-window/army/troop-selection.png) |

### Troop Details

![](assets/ui/hero-window/army/troop-details-screenshot.jpg)

Clicking on a selected troop opens [Troop Details Window](Troop-Details-Window).

#### Dismissing Troop

Hero's army must have at least one troop. Troop dismissal is not available when viewing details for the only troop in the army.

### Moving Troop

![](assets/ui/hero-window/army/move-troop-screenshot.jpg)

Hovering over an empty slot, while a troop is selected, changes status text to "Move [Creature Name]". Clicking on empty slot moves troop to that slot.

### Exchanging Troops

![](assets/ui/hero-window/army/exchange-troops-screenshot.jpg)

Hovering over a troop, while another troop is selected, changes status text to "Exchange [Selected Creature Name] with [Creature Name]". Clicking swaps troop slots.

## Artifacts

![](assets/ui/hero-window/artifacts/artifacts-screenshot.jpg)

Displays artifacts owned by hero. There are 14 slots in total.

| Border Image                                                  |
| ------------------------------------------------------------- |
| ![](assets/ui/hero-window/artifacts/artifact-slot-border.png) |

### Empty Slot

![](assets/ui/hero-window/artifacts/artifact-slot-empty-screenshot.jpg)

Hovering changes status text to "Empty".

| Image                                                        |
| ------------------------------------------------------------ |
| ![](assets/ui/hero-window/artifacts/artifact-slot-empty.jpg) |

### Artifact

![](assets/ui/hero-window/artifacts/artifact-screenshot.jpg)

Hovering changes status text to "View [Artifact Name] Info". Clicking opens artifact details prompt.

### Spell Book

![](assets/ui/hero-window/artifacts/spell-book-screenshot.jpg)

Hovering changes status text to "View Spells". Clicking opens [Spell Book Window](Spell-Book-Window). If there are no spells in the spell book, no spells prompt opens instead.

#### No Spells Prompt

![](assets/ui/hero-window/artifacts/no-spells-prompt-screenshot.jpg)

| Type |        Text        |
| ---- | :----------------: |
| Okay | No spells to cast. |

### Ultimate Artifact

![](assets/ui/hero-window/artifacts/ultimate-artifact-screenshot.jpg)

Ultimate artifacts recieve a special border.

| Border Image                                                           |
| ---------------------------------------------------------------------- |
| ![](assets/ui/hero-window/artifacts/artifact-ultimate-slot-border.png) |

## Dismiss

![](assets/ui/hero-window/dismiss/enabled.png) ![](assets/ui/hero-window/dismiss/disabled.png)

Opens a prompt to dismiss the hero. Confirming closes the window and dismisses the hero, canceling closes the prompt. Hovering changes status text to "Dismiss [Hero Title]".

### Dismiss Hero Prompt

![](assets/ui/hero-window/dismiss-hero-prompt-screenshot.jpg)

| Type   |                    Text                     |
| ------ | :-----------------------------------------: |
| Yes/No | Are you sure you want to dismiss this Hero? |

## Exit

![](assets/ui/hero-window/exit/enabled.png) ![](assets/ui/hero-window/exit/disabled.png)

Closes the window. Hovering changes status text to "Exit Hero Screen".

## Viewing Only

It's possible to open this window for viewing only. When doing so, the hero dismissal is unavailable and troops can't be moved between slots (clicking on an empty slot does nothing and clicking on a troop will always make it selected).
