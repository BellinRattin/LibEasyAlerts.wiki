Welcome to the LibEasyAlerts wiki!

## What is LibEasyAlerts
LibEasyAlerts is a small library for World of Warcraft.  
The aim for this library is to simplify (or even trivialize) the displaying of ingame alerts (those small windows that pop out sometimes).   
The library audience target is AddOn developers.  

***

### Quick Start
Bootstrap `LibStub` and `LibEasyAlerts` in your addon TOC file:
```
Libs\LibStub\LibStub.lua
Libs\LibEasyAlerts\LibEasyAlerts.xml
```
Then in your lua file:

```
local LEA = LibStub("LibEasyAlerts")

-- show an achievement alert
LEA:DisplayAchievement("FAKE ACHIEVEMENT", "this is fake")

-- show a criteria alert
LEA:DisplayCriteria("FAKE CRITERIA", "this is fake")

-- show a legendary alert
LEA:DisplayLEGENDARY("FAKE LEGENDARY")
```

***

### Achievement
How to display Achievement alerts. Call the follow function when you want your achievement to pop out.
```
LEA:DisplayAchievement(unlocked, name, points, icon, onClickFunction)
```
![](https://github.com/BellinRattin/images/blob/master/fake-achi-numbers.png?raw=true)
| Field           | type     | # | note                          |
| --------------- | -------- | - | ----------------------------- |
| unlocked        | string   | 1 | [optional] default ""         |
| name            | string   | 2 | [optional] default ""         |
| points          | number   | 3 | [optional] default 0          |
| icon            | icon     | 4 | [optional] default money icon |
| onClickFunction | function |   | [optional] default nil        |

Example:
```
LEA:DisplayAchievement("NOT REAL", "this is a fake achievement", 15, LEA.Helper.GetIconFromItem(32946)
```
![](https://github.com/BellinRattin/images/blob/master/fake-achi.png?raw=true)

***

### Criteria
How to display Criteria alerts. Call the follow function when you want your criteria to pop out.
```
LEA:DisplayCriteria(unlocked, name, icon)
```

| Field           | type     | note                          |
| --------------- | -------- | ----------------------------- |
| unlocked        | string   | [optional] default ""         |
| name            | string   | [optional] default ""         |
| icon            | icon     | [optional] default money icon |

Example:
```
LEA:DisplayCriteria( "NOT REAL", "this is fake")
```
![](https://github.com/BellinRattin/images/blob/master/fake-criteria.png?raw=true)

***

### Helpers
Functions that will help filling the fields
The names are self explanatory
```
-- Get the icon (for the icon field oc) 
LEA.Helper.GetIconFromItem(itemID or itemString or itemName or itemLink) 
LEA.Helper.GetIconFromSpell(spellID or spellLink or SpellName)
LEA.Helper.GetIconFromAchievement(achievementID)

-- other things that could be usefull
LEA.Helper.GetNameFromItem(itemID or itemString or itemName or itemLink)
LEA.Helper.GetNameFromSpell(spellID or spellLink or SpellName)
LEA.Helper.GetNameFromAchievement(achievementID)

LEA.Helper.GetLinkFromItem(itemID or itemString or itemName or itemLink)
```