==============================
CINE PHRASE - Android設置手順
==============================

【同梱ファイル】
index.html   … アプリ本体（180フレーズ内蔵）
manifest.json… アプリ名・アイコン等のPWA設定
sw.js        … オフライン用キャッシュ（2回目以降の高速起動）
icon-192.png / icon-512.png … ホーム画面アイコン

【手順1: 無料で公開する（GitHub Pages・スマホだけでも可）】
1. https://github.com でアカウント作成（無料）
2. 右上「＋」→「New repository」
   - Repository name: cine-phrase（任意）
   - Public を選択 → Create repository
3. 「uploading an existing file」をタップ
   → この5ファイルを全てアップロード → Commit changes
4. リポジトリの Settings → Pages
   - Branch: main / (root) を選択 → Save
5. 数分待つと URL が発行される
   例: https://あなたのID.github.io/cine-phrase/

【手順2: Androidのホーム画面に追加】
1. Chrome で上記URLを開く
2. 右上「︙」メニュー →「ホーム画面に追加」または「アプリをインストール」
3. 「インストール」をタップ
→ ホーム画面に CINE PHRASE のアイコンが出現。
  タップするとブラウザ枠なしの全画面アプリとして起動します。

【注意】
- 埋め込み動画（YouGlish）はインターネット接続時のみ再生できます
- YouGlish無料枠には1日の再生回数上限があります（超過時はPlayPhraseリンクで代替）
- 商用公開する場合はYouGlishへの許可申請が必要です（個人利用は不要）
