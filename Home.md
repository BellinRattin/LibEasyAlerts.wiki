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

![](https://github.com/BellinRattin/images/blob/master/fake-achi.png?raw=true)
![](https://github.com/BellinRattin/images/blob/master/fake-achi-numbers.png?raw=true)
