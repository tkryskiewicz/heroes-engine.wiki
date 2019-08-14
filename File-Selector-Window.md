# File Selector Window

![](assets/ui/file-selector-window/screenshot.jpg)

Allows to select a file or enter a filename.

Available from:
- [New Game Window](New-Game-Window) by clicking on scenario selection (load scenario),
- [Game Options Window](Game-Options-Window) by clicking on save game (save file),
- [Game Type Menu](Game-Type-Menu) if load game was previously selected (load file).

Confirmable using **ENTER/RETURN** key and closable using **ESC** key.

## Background

![](assets/ui/file-selector-window/background.jpg)

## Title

![](assets/ui/file-selector-window/title-screenshot.jpg)

Displays the title of the operation.

## File List

![](assets/ui/file-selector-window/file-list-screenshot.jpg)

Displays a scrollable list of files. Clicking on a file selects it and sets the input value to its name. Clicking on a selected file confirms the operation. Clicking outside of any file clears the selection.

## Input

![](assets/ui/file-selector-window/input-screenshot.jpg)

Allows to enter or change a filename.

## Okay

![](assets/ui/file-selector-window/okay/disabled.png) ![](assets/ui/file-selector-window/okay/enabled.png)

Clicking confirms the file selection or entered filename. Disabled if no file is selected or the selection was cleared.

## Cancel

![](assets/ui/file-selector-window/cancel/disabled.png) ![](assets/ui/file-selector-window/cancel/enabled.png)

Clicking closes the window.

## Load File

![](assets/ui/file-selector-window/load-file-screenshot.jpg)

Allows to select a file to load.

### Title

![](assets/ui/file-selector-window/load-file-title-screenshot.jpg)

| Text          |
| ------------- |
| File to Load: |

### Input

![](assets/ui/file-selector-window/load-file-input-screenshot.jpg)

Displays the last selected files name.

### Load Scenario

![](assets/ui/file-selector-window/select-scenario-screenshot.jpg)

It is possible to load a scenario. In such case, additional scenario info panel is displayed.

#### Scenario Info Background

![](assets/ui/file-selector-window/scenario-info-background.jpg)

#### Size

![](assets/ui/file-selector-window/scenario-size-screenshot.jpg)

Displays selected scenarios size.

#### Difficulty

![](assets/ui/file-selector-window/scenario-difficulty-screenshot.jpg)

Displays selected scenarios difficulty.

#### Description

![](assets/ui/file-selector-window/scenario-description-screenshot.jpg)

Displays selected scenarios description.

## Save File

![](assets/ui/file-selector-window/save-file-screenshot.jpg)

Allows to select a file to save to or enter a filename manually.

### Title

![](assets/ui/file-selector-window/save-file-title-screenshot.jpg)

| Text          |
| ------------- |
| File to Save: |

### Input

![](assets/ui/file-selector-window/save-file-input-screenshot.jpg)

Contains the value "NEWGAME" by default. If a file was loaded or saved previously, then its name is used instead. Entering a valid filename enables confirmation. If an invalid value is entered, the previous value is restored. A maximum of 8 characters is allowed.
