### スタミナ自動補充

Refill_Enabled = 0, 1
```
AutoRefillのメインスイッチ。0はオフ、1はオン。
```
Refill_Resource = "SQ", "All Apples", "Gold", "Silver", "Bronze"
```
体力補充用の資源選択。
SQは聖晶石、Goldは黄金の果実、Silverは白銀の果実、Bronzeは赤銅の果実。
All Applesは使える果実を赤銅->白銀->黄金の順番で消費します。
```
Refill_Repetitions = 0
```
資源を使って体力を補充する回数。
All ApplesとBronzeの場合は資源を二倍を消費する可能性があります。
```

***

### サポートサーヴァント自動選択

こちらの詳細説明に参照してください： [https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#autosupportselection](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#autosupportselection)

***

### オートスキル

Enable_Autoskill = 0, 1
```
オートスキルのメインスイッチ。0はオフ、1はオン。
```
Skill_Confirmation = 0, 1
```
オフ = 0
(ゲーム中はスキル使用確認ウィンドウがある場合) オン = 1
```
Skill_Command = ""
```
オートスキル:
',' = ターン数
',#,' = BATTLE 数
'0' = 1回ターンスキップする

サーヴァントスキル = a b c d e f g h i
マスタースキル = j k l
スキルの使用対象 = 1 2 3
宝具使用 = 4 5 6

コマンドは "" の間に入力してください。

例:
Skill_Command = "bce,0,f3hi,#,j2d,#,4,a1g3"

BATTLE 1:
第1回 - サーヴァント 1 のスキル b, c, サーヴァント 2 のスキル e
第2回 - スキップする
第3回 - サーヴァント 2 のスキル f を使ってサーヴァント 3 を対象とする, サーヴァント 3 のスキル h, i

BATTLE 2:
第1回 - マスタースキル j を使ってサーヴァント 2 を対象とする, サーヴァント 2 のスキル d

BATTLE 3:
第1回 - サーヴァント 1 の宝具を使う
第2回 - サーヴァント 1 のスキル a を使って自分を対象とする, サーヴァント 3 のスキル g を使って自分を対象とする
```

***

### オートスキルリスト

Enable_Autoskill_List = 0, 1
```
Enable_Autoskill_List = 1の場合は、スクリプトが起動する際、
複数のオートスキル設定から一つを選択することができます。
```
Autoskill_List[i][j] = " "
```
Skill_Commandと同じ方法で予め設定してください。
リストの名前は変更できます。（Settings No.1, No.2, など）
```

***

### カード選択順位変更

Battle_CardPriority = "BAQ"
```
モードは二つがあります。

簡単モード:
例:"BAQ"の場合は
weak buster->buster->resist buster->weak arts->arts->resist arts
->weak quick->quick->resist quick
の順番でカードを選択します。

詳細モード:
例:"WA, WB, WQ, A, B, Q, RA, RQ, RB"の場合は
weak arts->weak buster->weak buster
->arts->buster->quick->resist arts->resist buster->resist quick
の順番でカードを選択します。
```
***

### 目標自動選択

Battle_AutoChooseTarget = 1
```
戦闘中にServantとDangerを優先的に目標として選択します。
1はオン、0はオフ。
```

### 宝具自動使用


