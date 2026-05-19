# 薬剤表管理アプリ — PWA セットアップ手順

このフォルダ内のファイルだけで、ホーム画面に追加できる PWA として動きます。

## 同梱ファイル
- `index.html` … 本体（PWA 用タグと SW 登録を追加済み）
- `manifest.json` … アプリ名・アイコン・テーマ色などの定義
- `sw.js` … Service Worker（オフライン起動・キャッシュ）
- `icons/` … アプリアイコン一式
- `index.html.bak` … 編集前の元ファイル（必要なら復元用）

## 重要：PWA は file:// では動きません
ダブルクリックで開いた場合（`file://` で始まる URL）は、Service Worker が
登録できず、ホーム画面への追加もできません。**必ず HTTP(S) サーバー経由**
でアクセスしてください。

---

## いちばん簡単：ローカルでお試し

このフォルダで以下を実行：

```bash
# Python が入っていれば（macOS は標準で入っています）
cd "/Users/tokunouyuko/Documents/claude/medication "
python3 -m http.server 8000
```

ブラウザで開く：
- http://localhost:8000/index.html

Chrome なら、アドレスバー右側に「インストール」ボタンが出ます。
押すと独立アプリとして起動できるようになります。

> ローカルの場合 `http://localhost` は HTTPS 扱いされるため、PWA として
> インストール可能です。

---

## 同じ LAN の他端末（スマホなど）から使う

```bash
# 自分のマシンの IP を確認
ifconfig | grep "inet " | grep -v 127.0.0.1
```

そのアドレス（例 `192.168.1.10`）に対して、

```bash
cd "/Users/tokunouyuko/Documents/claude/medication "
python3 -m http.server 8000
```

スマホ側で `http://192.168.1.10:8000/index.html` を開きます。

> ⚠️ ただし `localhost 以外は HTTPS でないと PWA としては動きません`。
> LAN の他端末でホーム画面追加まで行いたい場合は、後述の HTTPS 公開
> （Cloudflare Tunnel / Tailscale / 自前 HTTPS）が必要です。

---

## 自分のサーバーに置く場合

`index.html` / `manifest.json` / `sw.js` / `icons/` をそのまま
同じディレクトリにアップロードしてください。HTTPS で配信されていれば、
PC・スマホともに「ホーム画面に追加 / インストール」できます。

iPhone (Safari)：共有 → 「ホーム画面に追加」
Android (Chrome)：メニュー → 「ホーム画面に追加」または「インストール」

---

## アプリを更新したいとき

`index.html` を編集したあと、`sw.js` の先頭にある

```js
const CACHE_NAME = 'yakuzai-app-v1';
```

の `v1` を `v2`, `v3` … と上げてください。次回起動時に新しい
バージョンが取り込まれます。
