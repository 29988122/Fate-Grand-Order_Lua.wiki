### AutoRefill Stamina

Refill_Enabled = 0, 1
```
The main switch of AutoRefill module. 0 to disable, 1 to enable.
```
Refill_Resource = "SQ", "All Apples", "Gold", "Silver", "Bronze"
```
"SQ"            Use Saint Quartz for refills
"All Apples"    Use all available Apples for refills
"Gold"          Use only Gold Apples for refills
"Silver"        Use only Silver Apples for refills
"Bronze"        Use only Bronze Apples for refills

When choosing "All Apples", it will consume apples 
in the following order: Bronze->Silver->Gold.
```
Refill_Repetitions = 0
```
Represents the amount of times a refill will happen.
Is NOT a counter for number of Apples used when Bronze apples are included.
```

***

### AutoSupportSelection

Please check here for detailed explaination：

[https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#autosupportselection](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#autosupportselection)

***

### AutoSkill

Enable_Autoskill = 0, 1
```
The main switch of AutoSkill. 0 to disable, 1 to enable.
```
Skill_Confirmation = 0, 1
```
Off = 0
(When you need to confirm skill use) On = 1
```
Skill_Command = ""
```
AutoSkill:
',' = Turn counter
',#,' = Battle counter
'0' = Skip 1 turn

Servant skill = a b c	d e f	g h i
Master skill = j k l
Target Servant = 1 2 3
Activate Servant NP = 4 5 6

Please insert your command in between the "".

eg:
Skill_Command = "bce,0,f3hi,#,j2d,#,4,a1g3"

Battle 1:
Turn 1 - Servant 1 skill b, c, Servant 2 skill e
Turn 2 - No skill
Turn 3 - Servant 2 skill f on servant 3, Servant 3 skill h, i

Battle 2:
Turn 1 - Master skill j on servant 2, Servant 2 skill d

Battle 3:
Turn 1 - Activate NP servant 1
Turn 2 - Servant 1 skill a on self, Servant 3 skill g on self
```

***

### AutoSkillList

Enable_Autoskill_List = 0, 1
```
When Enable_Autoskill_List = 1, the script starts 
with a dialogue for you to choose Autoskill settings from 
one of the predefined list entry.
```
Autoskill_List[i][j] = ""
```
Configure this option the same way as you configured Skill_Command.
You can change the display name of the list. (Settings No.1, No.2, etc)
```

***

### Card Priority Customization

Please check here for detailed explaination:

[https://github.com/29988122/Fate-Grand-Order_Lua#card-priority-customization](https://github.com/29988122/Fate-Grand-Order_Lua#card-priority-customization)

***

### AutoChooseTarget

Battle_AutoChooseTarget = 1
```
Choose Servant and Danger enemies as the priority target.
1 to enable, 0 to disable.
```

***

### NoblePhantasm Casting

Battle_NoblePhantasm = "disabled" 
```
Noble Phantasm Behavior:
• disabled: Will never cast NPs automatically.
• danger: Will cast NPs only when there are DANGER or SERVANT enemies on the screen.
• spam: Will cast NPs as soon as they are available.
```

***

### FastSkipDeadAnimation

UnstableFastSkipDeadAnimation = 0
```
0 to disable, 1 to enable. Not stable, so I won't recommend using it.
```

***

### Event Stage

Please check here for detailed explaination:

[https://github.com/29988122/Fate-Grand-Order_Lua#events](https://github.com/29988122/Fate-Grand-Order_Lua#events)