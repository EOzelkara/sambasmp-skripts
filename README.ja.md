<h1 align="center">SambaSMP Skripts</h1>

<p align="center">Minecraft サバイバルサーバー SambaSMP を動かす 13 個の Skript ファイル。</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README.tr.md">🇹🇷 Türkçe</a> |
  <a href="README.de.md">🇩🇪 Deutsch</a> |
  <a href="README.es.md">🇪🇸 Español</a> |
  <a href="README.ja.md">🇯🇵 日本語</a> |
  <a href="README.ar.md">🇸🇦 العربية</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skript-2.17.1-blue?style=for-the-badge" alt="Skript 2.17.1">
  <img src="https://img.shields.io/badge/Minecraft-1.21.11-green?style=for-the-badge" alt="Minecraft 1.21.11">
  <img src="https://img.shields.io/badge/server-Paper-yellow?style=for-the-badge" alt="Paper server">
  <img src="https://img.shields.io/badge/scripts-13-purple?style=for-the-badge" alt="13 scripts">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-all%20rights%20reserved-red?style=for-the-badge" alt="All rights reserved"></a>
</p>

Paper サーバーに経済、プレイヤー市場、クラン、イベント、チート対策を追加します。SambaSMP のために書かれましたが、他のサーバーにも合わせられます。

## 機能

- **経済：** お金、売却、メニュー式ショップ、注文付きプレイヤー市場（`/sell`、`/shop`、`/ah`、`/order`）。
- **コミュニティ：** クラン、賞金首、安全な取引、テレポート申請、ランク（`/klan`、`/bounty`、`/takas`、`/tpa`）。
- **イベント：** ブラッドムーン、エアドロップ、ボス戦、チャットゲーム、墓。
- **チート対策：** スパム、オートトーテム、オートクリスタル、ボート飛行、速度、飛行に対する疑惑ポイントと段階的な処罰。
- **ロビー：** サバイバルとスカイブロックで別々のインベントリ。
- **負荷対策：** 定期的なアイテム掃除とモブ数の制限（`/lag`）。

## インストール

Paper 1.21.11、[Skript](https://github.com/SkriptLang/Skript) 2.17.1、SkBee 3.25.4 で動作確認しています。それより古いバージョンは未確認です。期限付き BAN には EssentialsX、スカイブロックには `/is` を提供するプラグイン、スコアボードには [SkBee](https://github.com/ShaneBeee/SkBee) が必要です。

```bash
git clone https://github.com/EOzelkara/sambasmp-skripts.git
```

## 使い方

`skripts/` から必要なファイルを `plugins/Skript/scripts/` にコピーし、サーバーで次を実行します：

```bash
/sk reload all
```

`sambasmp.sk` の `discord` に自分の招待リンクを設定し、`sambalobi.sk` の座標を確認してください。

## プロジェクト構成

```text
skripts/
  samba_anticheat.sk
  sambaekstra.sk
  sambakit.sk
  sambalobi.sk
  sambamekanik.sk
  sambapazar.sk
  sambashop.sk
  sambasistem.sk
  sambasmp.sk
  sistem.sk
  ayarlar.sk
  optimizasyon.sk
  tabrank.sk
```

## 既知の制限

- まずテスト用サーバーで試してください。自動テストはありません。
- メッセージとほとんどのコマンドはトルコ語です。
- ログイン機能はパスワードを平文で保存していたため含まれていません。保守されているログインプラグインを使ってください。
- `sambakit.sk` は `sambalobi.sk` がサバイバルモードを設定した後にのみ初期キットを渡します。

## クレジット

制作：Efe。プロジェクトとドキュメントの準備に AI ツールを使用しました。 Mojang および Microsoft とは関係ありません。

## ライセンス

無断転載・使用を禁じます。コードはここで閲覧できますが、書面による許可なく複製、変更、配布、販売することはできません。詳細は [LICENSE](LICENSE) をご覧ください。

---

<sub>この翻訳は機械翻訳です。</sub>
