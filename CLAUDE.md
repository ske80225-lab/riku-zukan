# キャラクター図鑑

**作業を始める前に必ず `git pull` して、GitHub の最新に合わせる（スマホやクラウドから直接 push されることがあるため）。**

手描きのキャラクターを、写真・ステータス・わざ・しんかつきで登録して見る図鑑アプリ。

## ファイル
- `index.html` … 本体（HTML・CSS・JS がすべてこの1ファイル。ビルドなし）
- `title.png` … タイトルロゴ
- `icon-192.png` … ホーム画面のアイコン兼 Favicon
- `sample01.png` … 画像（`index.html` からは使っていない）
- `backup/` … Firestore の `characters` を書き出した控え（JSON）。アプリは使わない
  - `characters_20261128_before_delete.json` … 重複を消す前（156件）
  - `characters_20261129_before_hp800.json` … HP を最大800に調整する前（117件）
- `重複リスト_20261128.md` … 2026-11-28 に起きた重複登録の調査記録

## 公開
- サイト：https://ske80225-lab.github.io/riku-zukan/
- リポジトリ：https://github.com/ske80225-lab/riku-zukan （public、`main` のルートを GitHub Pages で配信）
- `main` に push すると、そのまま公開される（`backup/` なども含む）。

## データ
- 名前・数値など：Firebase Firestore（プロジェクト `riku-zukan`、コレクション `characters`）
- 写真：Cloudinary にアップロードし、URL を `imageUrl` に入れる。古いキャラには data URI のものもある。
- おもなフィールド
  - `name` `description` `imageUrl` `createdAt`（並び順）
  - `atk` `hp` `def` `spd` `int` … 図鑑に表示する5ステータス
  - `maxHp` … バトル用のHP（10〜800）。`hp`（たいりょく）とは別のもの
  - `moves` … わざ `{name, damage}`、最大4つ
  - `heal` … `normal`（かいふく）／`big`（大かいふく）／なし
  - `evolutions` … しんか
- 「カードバトル」（リポジトリ `ske80225-lab/card-battle`）も同じデータを読んでいる。フィールドの名前や形を変えるときは、あちらも確認する。

## 注意
- **データは本番の1つだけ。** 動作確認のために保存・削除のボタンを押さない。
- データをまとめて書き換える・消すときは、先にユーザーに確認し、`backup/` に控えを書き出してから行う。
- 「空なら初期データを自動登録する」処理は戻さない。重複登録の事故があり、2026-11-28 に削除した。
- リポジトリは公開なので、パスワードや秘密のキーを書かない。
- 子どもも使うので、画面の言葉はひらがな中心のやさしい日本語にする。
- ユーザーへのメッセージは日本語で書く。
