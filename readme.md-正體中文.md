# Fate-Grand-Order_Lua
**詳細說明還是請參照[英文版的readme.md](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)；雖然我會講三國語言+一個方言，但是我真的沒辦法同時維護三份文件。**

本腳本支援中國美國臺灣和日本伺服器，Android版本必須<Oreo 8.0，否則請使用模擬器。

[(如果我的手機>Android 8.1怎麼辦？)](#android-81以上)

有問題請在issue討論區發問，不要太害羞 xD

如果這個script有幫上你的忙，請考慮幫這個repo按一下星星以鼓勵我們！

<p align="center">
  <a href="https://imgur.com/a/c6vKI">
    <img alt="Chaldea" src="https://camo.githubusercontent.com/19a9a5e1023613c01ba79aa1d03cae17d201f610/68747470733a2f2f7669676e65747465312e77696b69612e6e6f636f6f6b69652e6e65742f666174656772616e646f726465722f696d616765732f322f32642f4368616c6465615f53656375726974795f4f7267616e697a6174696f6e5f4c6f676f2e706e672f7265766973696f6e2f6c61746573742f7363616c652d746f2d77696474682d646f776e2f323030303f63623d3230313631313139303833333437" width="400"/>
  </a>
</p>

[![Lua-5.1-Sikuli](https://cdn.rawgit.com/29988122/Fate-Grand-Order_Lua/ffdafd04/docs/Lua--Sikuli-5.1-blue.svg)](http://http://www.sikuli.org/)[![GitHub license](https://cdn.rawgit.com/29988122/Fate-Grand-Order_Lua/ffdafd04/docs/Fate-Grand-Order_Lua.svg)](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/LICENSE)

該死的我不想農了 - 我只想看香菇劇情！

在此隆重獻上： FGO automation script.

2018.12.30的今日，本腳本依然能夠**不需root執行** / 沒有被擋沒有被ban，雖然我**不能**為你的帳號安全作出任何保證！

[Disclaimer and concern about your account](ACCOUNT%20SAFETY.md)

***

# 目次:
* [安裝](#安裝)
  * [Android 8.1 以上](#android-81以上)
* [用法](#用法)
* [額外腳本](#額外腳本)
* [活動](#活動)
* [進階功能](#進階功能)
* [障礙排除](#障礙排除)
  * [Syntax error: unexpected symbol near '燎](#syntax-error-unexpected-symbol-near-燎)
* [希望腳本可以追加___功能！](#希望腳本可以追加___功能)

***

## 安裝:
1. **在Android上**安裝最新版本的AnkuLua。 https://play.google.com/store/apps/details?id=com.appautomatic.ankulua.trial
2. 下載本腳本的最新版本，[release](https://github.com/29988122/Fate-Grand-Order_Lua/archive/master.zip)，解壓縮到**電腦上**。
3. 把解壓縮好的資料夾整個複製到Android內。
4. **在Android上**，打開usb 除錯。
5. 把Android用usb線連到電腦上。之後在**電腦上的資料夾**執行```Fate-Grand-Order_Lua\ama_daemon```資料夾裡面的run.bat。
6. Daemon裝好之後，你就可以關掉usb除錯然後拔掉usb線了。 **每次重開機都要重新安裝Daemon。**
* 如果daemon安裝沒有成功，或是驅動程式有問題，請安裝這個： https://forum.xda-developers.com/showthread.php?t=2317790
7. 打開Ankulua，檢查Daemon有沒有裝好 - 之後載入手機裡正確伺服器版本的腳本就可以了 - 用自己喜歡的方式享受FGO吧。

## Android 8.1以上:
Android版本更新就是雷啊，安全越來越強越來越搞人，你想裝daemon還是幹嘛都不行，沒root寸步難行。雖然你還是可以用```Media Projection```跟```Android Accessibility Android協助工具```，就可以**不安裝daemon還能夠執行Ankulua**，在AnkuLua裡面調設定就可以了。

不過，我不太推薦。有問題的時候你必須到[這邊](http://ankulua-tw.boards.net/board/1/)去問。很不幸 QQ，因為這兩個方法還不太成熟，我們沒辦法幫忙你解決問題，要問AnkuLua的作者。

## 用法:
請根據你的所在伺服器選擇lua檔案:
* FGO 伺服器(中國/日本/臺灣/美國)
    * FGO_CN_REGULAR.lua
    * FGO_JP_REGULAR.lua
    * FGO_TW_REGULAR.lua
    * FGO_EN_REGULAR.lua

讓遊戲畫面進入:
* 選單畫面，想要農的關卡放在第一個（螢幕右上角）
* 戰鬥畫面

就可以開始執行腳本了。

本腳本會自動進入該戰鬥，幫你選卡，一直重複到體力耗盡。

## 額外腳本:
```_auto_friendgacha.lua```

如題，刷友抽轉蛋用的，會一直轉到包包滿為止。你也可以拿他來轉一般轉蛋啦，不過不是很建議...

```_auto_gift_exchange.lua```

尼祿祭或是聖誕換獎勵用的。DW的UX實在做的太爛了，只好我們自己來。
檔案裡面的```setImagePath(dir .. "image_JP")```要根據你的所在伺服器改成 ```image_JP``` ```image_EN``` ```image_TW``` ```image_CN```。

## 活動:
如果活動長得比較特別，有奇怪的系統:
* 戰鬥前要用道具上buff
* 戰鬥後有額外獎勵視窗要點

請把```isEvent```改成1。

這樣某些活動就可以正常跑了。

不過像是伊修塔爾賽車啦或是鬼島之類的活動需要一些特殊的腳本自訂才能跑。
真有需求，請洽issue討論版。

## 進階功能:

請看英文版，揪咪。
https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md#advanced-features

## 障礙排除
此處列出常見問題。

### Syntax error: unexpected symbol near '燎:
如果你用UTF-8 BOM格式來存設定檔FGO_XX_REGULAR.lua，就會壞掉。

請下載 [Notepad++](https://notepad-plus-plus.org/) 或是類似的文字編輯軟體，用UTF-8 **不含BOM** 來存檔就可以了。

![notepad-utf8](https://user-images.githubusercontent.com/4316326/48924293-944ab400-ee9d-11e8-869e-37a0a3456ff9.png)

## 希望腳本可以追加___功能！:
有功能需要加入，腳本有問題，請去上面的issue討論版發新的討論文章，我會盡力做到。

Enjoy the game!