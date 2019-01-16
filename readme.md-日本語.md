# Fate-Grand-Order_Lua
**詳しい説明は[英語バージョン](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)を参照してください。私はtrilingualですが、3つのヘルプファイルを同時に更新するのは手に余る。**

このスクリプトは米国、台湾、日本、中国のFGOサーバーをサポートしています。Androidバージョンには<8.0 oreoが必須、あるいはエミュレーターを使ってください。

[携帯はAndroid > 8.0 だったら？](#android-81-以上)

問題があったら、issueフォラムで提出してください。恥ずかしいことではないです！

スクリプトが役に立ったら、このrepoにstarサインをつけてください、私達の原動力になります！

<p align="center">
  <a href="https://imgur.com/a/c6vKI">
    <img alt="Chaldea" src="https://camo.githubusercontent.com/19a9a5e1023613c01ba79aa1d03cae17d201f610/68747470733a2f2f7669676e65747465312e77696b69612e6e6f636f6f6b69652e6e65742f666174656772616e646f726465722f696d616765732f322f32642f4368616c6465615f53656375726974795f4f7267616e697a6174696f6e5f4c6f676f2e706e672f7265766973696f6e2f6c61746573742f7363616c652d746f2d77696474682d646f776e2f323030303f63623d3230313631313139303833333437" width="400"/>
  </a>
</p>

[![Lua-5.1-Sikuli](https://cdn.rawgit.com/29988122/Fate-Grand-Order_Lua/ffdafd04/docs/Lua--Sikuli-5.1-blue.svg)](http://http://www.sikuli.org/)[![GitHub license](https://cdn.rawgit.com/29988122/Fate-Grand-Order_Lua/ffdafd04/docs/Fate-Grand-Order_Lua.svg)](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/LICENSE)

もう周回したくない～きのこストーリーだけがみたい～

ここで進呈：FGO automation script!

2018.12.30の現在では**rootはいらない**・ブロックされてない・banされてない、が、アカウントの安全は100%保証されない。自我責任で。

[Disclaimer and concern about your account](ACCOUNT%20SAFETY.md)

***

# 目次:
* [インストール](#インストール)
  * [Android 8.1 以上](#android-81-以上)
* [使い方](#使い方)
* [他のスクリプト](#他のスクリプト)
* [イベント](#イベント)
* [上級者機能](#上級者機能)
* [トラブルシューティング](#トラブルシューティング)
  * [Syntax error: unexpected symbol near '燎](#syntax-error-unexpected-symbol-near-燎)
* [機能要望](#機能要望)

***

## インストール:

1.**Androidで**AnkuLuaの最新バージョンをインストールしてください。https://play.google.com/store/apps/details?id=com.appautomatic.ankulua.trial

2.当スクリプトの最新バージョン[release](https://github.com/29988122/Fate-Grand-Order_Lua/archive/master.zip)をダウンロードし、**パソコンに**解凍してください。

3.解凍されたフォルダをAndroidに丸ごとコピーしてください。

4.**Android**でusb debuggingをオンにしてください。

5.AndroidとパソコンをUSBケーブルで繋がってください。**パソコンのフォルダ**にて```Fate-Grand-Order_Lua\ama_daemon```の中のrun.batを実行してください。

6.daemonのインストールが終わったら、usb debuggingをオフにして、USBケーブルを取り外してもいいです。**携帯が再起動したらDaemonを再インストールする必要はあります。**

7.AnkuLuaを起動して、Daemonをチェックしてください。サーバーに対応するスクリプトをロードし、準備は終わり。ゲームを自分のやり方で楽しんでください！

### Android 8.1 以上:
Androidの安全機能はバージョンアップ毎に厳しくなり、rootなしのDaemonやtweakの適用はだんだん難しくなっています。AnkuLuaの設定をいじって、```Media Projection``` と ```Android Accessibility```を使ったら**daemonなしで**実行可能ですが、お勧めはできません。

もし問題があったら、こちらではサポートの対応はできませんので、AnkuLuaの作者に[直接問い合わせてください。](http://ankulua.boards.net/board/1/general-discussion) 手に余るissueですので、残念です。

## 使い方:
サーバーに基づいてluaファイルを選択してください:
* FGO サーバー（中国、日本、台湾、米国）
    * FGO_CN_REGULAR.lua
    * FGO_JP_REGULAR.lua
    * FGO_TW_REGULAR.lua
    * FGO_EN_REGULAR.lua

ゲームをこれらの画面に:
* クエスト選択、周回したいクエストを一番右上にしてください。
* 戦闘画面

そしたらスクリプトを起動してください。
スクリプトは自動的に戦闘に入り、カードを選択し、繰り返し、体力を使い果たしてまで実行します。

## 他のスクリプト:
[英語バージョン](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)を参照してください。

## イベント:
[英語バージョン](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)を参照してください。

## 上級者機能:
[英語バージョン](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)を参照してください。

## トラブルシューティング:
[英語バージョン](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)を参照してください。

### syntax-error-unexpected-symbol-near-燎:
[英語バージョン](https://github.com/29988122/Fate-Grand-Order_Lua/blob/master/README.md)を参照してください。

## 機能要望:
バグとか機能要望とかは大歓迎。issue掲示板で新たなスレを立ち上げてください。

Enjoy the game!