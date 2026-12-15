# Tsuifuda Passkey Vault（対札）のスライド

[English](README.md)

**いつもの作業はそのまま。守りたい情報だけを暗号化。**

問い合わせの受付日や対応状況は、チームでいつも通り確認。氏名や返信先メールアドレスは暗号化し、許可された担当者だけがパスキーで開きます。既存のデータベースで、守りたい項目だけを対札で保護する考え方を紹介します。

[![Tsuifuda Passkey Vaultの紹介スライド表紙](decks/intro/assets/intro-cover.png)](https://www.docswell.com/s/tsuifuda/KY82QD-tsuifuda-intro-ja/1)

**紹介スライドを読む：** [日本語 · ドクセル](https://www.docswell.com/s/tsuifuda/KY82QD-tsuifuda-intro-ja/1) · [日本語 · Speaker Deck](https://speakerdeck.com/tsuifuda/tsuifuda-intro-ja) · [English · Speaker Deck](https://speakerdeck.com/tsuifuda/tsuifuda-intro-en)

全8枚。インストール不要で、スライドだけで読めます。

## 対札をもっと知る

- [公開デモを試す](https://demo.tsuifuda.batako.net/)：問い合わせを開き、保護した項目の見え方を確かめられます。
- [公式サイトを見る](https://tsuifuda.batako.net/)：対札の概要を紹介しています。
- 実装を見る：[JavaScript SDK](https://github.com/tsuifuda/sdk) · [復号を補助するRelayサーバー](https://github.com/tsuifuda/relay) · [Drizzleプラグイン（任意）](https://github.com/tsuifuda/drizzle)

<details>
<summary>Slidevのソースとローカルプレビュー</summary>

[英語版ソース](decks/intro/en.md) · [日本語版ソース](decks/intro/ja.md) · [デザイン比較見本](previews.md)

```sh
npm ci
npm run dev        # 英語版をプレビュー
npm run dev:ja     # 日本語版をプレビュー
npm run export:en  # 英語版PDFをdist/に出力
npm run export:ja  # 日本語版PDFをdist/に出力
```

PlaywrightのChromiumがない場合は、出力コマンドに `-- --executable-path "/path/to/chrome"` を付けて、インストール済みのChromeを指定できます。公開デモは架空の問い合わせと簡易版Relayを使っており、本番構成の導入例ではありません。狛犬のイラストは[公式サイトのリポジトリ](https://github.com/tsuifuda/website)の素材です。

</details>
