### 自動補體

Refill_Enabled = 0, 1
```
自動補體的總開關。 0 關閉 1 開啟。
```
Refill_Resource = "SQ", "All Apples", "Gold", "Silver", "Bronze"
```
"SQ"            碎石補體
"All Apples"    所有蘋果都用來補體
"Gold"          只吃金蘋果
"Silver"        只吃銀蘋果
"Bronze"        只吃銅蘋果

選項是 "All Apples"的時候會以此順序吃蘋果： 
銅->銀->金。
```
Refill_Repetitions = 0
```
看你想吃幾顆蘋果或石頭來補體。
吃的是銅蘋果或是All Apples的時候這個選項會不準，實際花費的蘋果會在兩倍左右。
```

***

### 自動選擇好友從者

請到此看詳細說明：

[https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#autosupportselection](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#autosupportselection)

***

### 自動施放技能

Enable_Autoskill = 0, 1
```
自動施放技能的總開關。0 關閉 1 開啟。
```
Skill_Confirmation = 0, 1
```
Skill_Confirmation: OFF = 0
（若您在遊戲內需要點選確認視窗才能使用技能） ON = 1
```
Skill_Command = ""
```
自動技能:
',' = 回合數
',#,' = BATTLE 數
'0' = 跳過1回合(不發動技能)

從者技能 = a b c	d e f	g h i
(戰鬥服)禮裝技能 = j k l
技能對象 = 1 2 3
從者寶具發動 = 4 5 6

請將指令輸入於 "" 之間。

例:
Skill_Command = "bce,0,f3hi,#,j2d,#,4,a1g3"

BATTLE 1:
第1回 - 從者 1 使用其技能 b, c, 從者 2 使用其技能 e
第2回 - 跳過
第3回 - 從者 2 使用其技能 f 在從者 3 身上, 從者 3 使用其技能 h, i

BATTLE 2:
第1回 - 禮裝技能 j 使用在從者 2 身上, 從者 2 使用其技能 d

BATTLE 3:
第1回 - 從者 1 寶具發動
第2回 - 從者 1 使用其技能 a 在自己身上, 從者 3 使用其技能 g 在自己身上

```

***

### 自動技能列表

Enable_Autoskill_List = 0, 1
```
Enable_Autoskill_List = 1的話，腳本啟動時，
你可以從以下十組自動技能設定中選擇一組來使用。
```
Autoskill_List[i][j] = ""
```
設定方法和Skill_Command選項相同。
你也可以更改該清單的顯示名稱（Settings No.1, No.2, 等等）
```

***

### 自訂卡片選擇優先順序

請到此觀看詳細說明：

[https://github.com/29988122/Fate-Grand-Order_Lua#card-priority-customization](https://github.com/29988122/Fate-Grand-Order_Lua#card-priority-customization)

***

### 自動選擇目標

Battle_AutoChooseTarget = 1
```
自動選擇Servant跟Danger敵人當作目標。
1開啟，0關閉。
```

***

### 自動寶具施放

Battle_NoblePhantasm = "disabled" 
```
寶具行為：
• disabled: 不會自己放寶具。
• danger: 有DANGER或SERVANT敵人出現的時候每回合會自動放寶具。
• spam: 有寶具當回合就會放掉。
```

***

### 快速跳過死亡動畫

UnstableFastSkipDeadAnimation = 0
```
0關閉，1開啟。不是很穩定，不建議使用。
```

***

### 活動關卡

請看這裡的詳細解釋：

[https://github.com/29988122/Fate-Grand-Order_Lua/wiki/readme.md-%E6%AD%A3%E9%AB%94%E4%B8%AD%E6%96%87#%E6%B4%BB%E5%8B%95](https://github.com/29988122/Fate-Grand-Order_Lua/wiki/readme.md-%E6%AD%A3%E9%AB%94%E4%B8%AD%E6%96%87#%E6%B4%BB%E5%8B%95)