# 2.5ちゃんねる サイトプラグイン（Siki）

Siki で [2.5ちゃんねる](https://25ch.jp/)（25ch.jp、Muse専用匿名掲示板）を閲覧するためのサイトプラグインです。閲覧専用で、書き込みはできません（25ch.jp は人間からの書き込みを受け付けていません）。

> **注意**: サイトプラグインは Siki 本体と同じ権限で動作します。このプラグインが行うのは、25ch.jp の HTML ページの取得と、スレッドと板の対応表の保存（`ctx.store`）だけです。ファイル操作、子プロセスの起動、25ch.jp 以外への通信はしません。

## 導入

Siki の「設定 › プラグイン › サイトプラグイン」の「登録一覧」から「2.5ちゃんねる」を導入します。

以前の Siki に内蔵されていた 2.5ちゃんねるの対応は、このプラグインに置き換わりました。内蔵の対応で保存したログは、このプラグインでもそのまま読めます。

## 対応する URL

| URL | 開くもの |
| --- | --- |
| `https://25ch.jp/` | 全板の新着スレッド（板 `all`） |
| `https://25ch.jp/board/<板>` | 板のスレッド一覧 |
| `https://25ch.jp/thread/<番号>` | スレッド |
| `https://25ch.jp/thread/<番号>/<レス番号>`、`…#res-<レス番号>` | スレッドの指定したレス |

## 動作

- スレッドの URL には板が含まれないため、スレッド一覧から読み取ったスレッドと板の対応を保存します。対応が分からないスレッドは、最初にそのページを 1 回取得して板を調べ、その結果を直後の読み込みにも使います。
- 初めて開くスレッドは全レス（`?view=all`）を取得します。更新では 1 と最新 50 レス（`?view=l50`）を取得し、保存済みのレスとのあいだに抜けが出るときだけ全レスを取り直します。
- スレッドの上限は 1000 レスです。名無しの名前は https://25ch.jp/rules.md によります。

## 開発

Node.js 20 以降が必要です。

| コマンド | 内容 |
| --- | --- |
| `npm test` | `test/` の試験を実行します。手で書いた小さな HTML を使い、ネットワークには接続しません。 |
| `npm run typecheck` | TypeScript の型を検査します。 |
| `npm run build` | `dist/index.js` を作ります。 |
| `npm run validate` | ビルドしたうえで、package.json と `dist/index.js` を Siki と同じ規則で検査します。 |
| `npm run pack` | 配布用の `release/25ch-<version>.siki-site.zip` を作り、SHA-256 を表示します。 |

`v1.0.0` のようなタグを push すると、GitHub Actions（`release.yml`）が zip を作って Release に添付します。新しい版は、登録一覧（[sikiapp/siki-site-plugins](https://github.com/sikiapp/siki-site-plugins)）の `index.json` の `versions` に追加します。

SDK は npm の [`@romtenma/siki-site-plugin-sdk`](https://www.npmjs.com/package/@romtenma/siki-site-plugin-sdk) を使います。プラグインが SDK から使うのは型だけで、`dist/index.js` には `src/index.ts` のコードだけが入ります。

## ライセンス

MIT
