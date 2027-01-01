# OPPESE Re;cords

Create. Push. Deploy.

独立レーベルの静的Web音楽プレイヤー。Bojigen Re;cords の再生・検索・ジャンル絞り込み・歌詞・音量操作を継承しています。旧サイトの曲は移行していません。

- 公開: https://ibojitch.github.io/op-rec/
- 並行公開: https://op-rec.pages.dev/ (Cloudflare Pages)
- GitHub Pages: main ブランチのルートを配信。ビルド不要。
- ローカル: このフォルダーで `python -m http.server 8080` を起動し、http://localhost:8080/ を開きます。`file://` では JSON を読み込めません。

## 楽曲を追加

1. 公開するMP3と同じベース名のジャケット（PNG/JPG/WebP）を `assets/` に置きます。例: `assets/新しい 曲.mp3` と `assets/新しい 曲.png`。
2. `node sync-tracks.mjs` を実行します（Windowsでは `sync-tracks.cmd` でも可）。既存曲の手入力メタデータは保たれます。新規曲には読み取れたMP3タグが使われます。
3. 必要に応じて `tracks.json` の曲名・アーティスト・ジャンル・説明・歌詞・曲順を編集します。
4. ローカルで確認し、MP3・ジャケットと `tracks.json` を一緒に main に反映します。

共有画面はBojigen Re;cordsと共通UIです。公開済みMP3のURLコピー・直接開く操作・対応ブラウザの端末共有と、展開式の曲ページURL共有を備えています。共有URLは起動元（ローカル、GitHub Pages、Cloudflare Pages）にかかわらず Cloudflare Pages の MP3 直リンク（https://op-rec.pages.dev/assets/…）を指します。MP3をブラウザ標準プレーヤーで直接開く場合は配信先のHTTP Range制約があるため、自由なシークが必要なときはサイト内プレーヤーを利用してください。新規音源のURLは、音源をデプロイしてから有効になります。

## 再生方式

選択した1曲のMP3をブラウザのストリーミング再生で開始し、全ファイルの取得を待ちません。初めてシークした場合のみ、現在曲をBlobとして取得してシークします。曲切替時は通信を中止し、前曲のBlob URLを解放します。公開用のMP3や共有リンクは従来どおりです。

回帰テスト（Chrome、Node.js 22以降）：`node tests/progressive-playback.mjs`。HTTP Rangeを無視する低速なローカル配信を再現し、全取得前の再生開始、シーク、曲切替と中止・再試行を確認します。
