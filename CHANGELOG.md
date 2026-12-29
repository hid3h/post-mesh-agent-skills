# Changelog

## 2026-12-29

### APIキーの設定ファイルを、保存したユーザーだけが読めるようにし、git に入らないようにした

- `setup` が保存する設定ファイル（APIキーが入る）は、同じマシンのほかのユーザーも読める権限（644）だった。macOS・Linuxでは、フォルダを700、ファイルを600にした。1つの設定ファイルを複数のユーザーで読んでいた場合は、ユーザーごとに `setup --global` か環境変数 `POST_MESH_API_KEY` で設定し直す
- カレントディレクトリに保存する設定（`.post-mesh/config.json`）は、その場所に `.gitignore` が無いと git の管理外にならず、`git add -A` でAPIキーがコミットに入った。`.post-mesh/` の中に `.gitignore`（中身は `*`）を置くようにした。プロジェクトに `.gitignore` が無くても、カレントディレクトリがリポジトリの直下でなくても効く。その場所に `.gitignore` があるときの `.post-mesh/` の追記は、今までどおり行う
- 前の版で保存した設定ファイルは、コマンドがその設定を読んだときに、権限と中の `.gitignore` を同じ形に直す。すでにコミットに入ったAPIキーは消えないので、ポストメッシュの画面で無効にして発行し直す

## 2026-12-25（2）

### プラグインのREADMEからコードの枠とURLを除いた（1.0.6）

- 1.0.5が「Text changed in a plugin with commands」（README.mdのコードブロック）で不可になったため。コードブロックやURLなどがあるプラグインは、文章を変えると自動審査で受け付けられない
- 頼み方の例はかぎかっこの箇条書きにし、URLは言葉での説明に替えた。リンクは `plugin.json` の `homepage`・`documentationUrl`・`privacyPolicyUrl`・`termsOfServiceUrl` に残っている

## 2026-12-25

### ディレクトリの自動審査に落ちた3つの理由を直した（1.0.5）

- 1.0.4が「Docs offer turning off or widening the sandbox」で不可になったため、アップロードが止まったときに許可ウェブサイトへホスト名を足してもらう案内を、スキルから除いた。止まったときは、Google Driveの共有リンクかWebアプリに切り替える。チャットに添付されたファイルをアップロードURLで送る手順（1.0.4で追加）は残した
- 1.0.2は表示名、1.0.3はコネクタの名前（`mcpServers`のキー）の変更が、自動審査では受け付けられず不可になった。公開中の1.0.1と同じ「post mesh」と `post-mesh` に戻した。説明文は日本語のまま

## 2026-12-14（2）

### プラグインのコネクタの名前を「ポストメッシュ」にした（1.0.3）

- Claudeでプラグインを追加すると、コネクタの名前として `plugin.json` の `mcpServers` のキー（`post-mesh`）が出ていたため。表示名と説明に続いて、コネクタの名前も日本語にした
- 接続先のURLは変えていない

## 2026-12-14

### プラグインの表示名と説明を日本語にした（1.0.2）

- ディレクトリに載った1.0.1の説明文が英語だったが、ポストメッシュは日本向けのサービスで、使う人は日本語で探して読むため
- `plugin.json` の `displayName` を「ポストメッシュ」、`description` を日本語にし、`keywords` に「ポストメッシュ」を足した
- プラグインのREADMEとスキルの「post mesh」を、サービス名の表記「ポストメッシュ」にそろえた。スキルの呼び出しの言葉には「post mesh」も残した

## 2026-12-11

### プラグインのスキルからURLとドメインの記述を除いた（1.0.1）

- Claudeのディレクトリの自動チェック（Directory policy）が、1.0.0を「Files with commands or web addresses」（`skills/post-mesh/SKILL.md`）として差し戻したため。プラグインのスキルの本文には、URL・ドメイン・コマンドの記述を置けない（置けるのはプラグイン直下のREADME・LICENSEと、`plugin.json` のリンク用の項目）
- `plugins/post-mesh/skills/post-mesh/SKILL.md` から、MCPコネクタのURL、post-mesh.com へのリンク、ドメインの記述を除いた。接続先は `plugin.json` の `mcpServers` に書いてあるので、スキルの動きは変わらない
- 手元のファイルのアップロードの説明から「シェル」という言い方を除いた（チェックは単語で判定するため）

## 2026-12-10（2）

### Claudeのプラグインを `plugins/post-mesh/` に作り直した

- ディレクトリの検証で、認証済みでない組織のプラグインにはスクリプト・`allowed-tools`・`CLAUDE.md`・APIキーを読むコードを入れられないと分かったため、CLI版のスキルを含まない形にした
- `plugins/post-mesh/` に、MCPコネクタの設定（`plugin.json`）、MCPのツールで投稿する手順のスキル、README、LICENSE、アイコンを置いた
- リポジトリ直下の `.claude-plugin/` を削除し、`.claude/CLAUDE.md` を `CLAUDE.md` に戻した

## 2026-12-10

### Claudeのプラグインとして使えるようにした

- `.claude-plugin/plugin.json` を追加。このスキルと post mesh のMCPコネクタ（`https://post-mesh.com/api/mcp`）を1つのプラグインにまとめた
- README に、プラグインとしての入れ方と、通信先・保存するデータの説明を追加
- SKILL.md の更新確認コマンドを `npx skills@1.10.1` に固定（プラグインの審査で、バージョン未固定の `npx` はブロック対象のため）
- 開発ガイダンスの `CLAUDE.md` を `.claude/CLAUDE.md` に移動（プラグイン直下の `CLAUDE.md` は検証で警告になるため）

## 2026-10-05

### 下書きに予約日時を付けられるようになったことを反映

- `draft: true` と `scheduled_at` の併用が400ではなくなり、予約日時つきの下書きとして保存されるようになった（その日時が来ても配信されない。過去の日時も指定できる）。`draft` と `scheduled_at` の説明、「下書きの作成」の節を更新し、投稿例を追加
- 「「下書き」という依頼の扱い」節に、日時つきで下書きを頼まれたときは予約日時つきの下書きにし、予約投稿（自動公開）にしないことを追記
- `posts list` の説明に、`--status` を省略した一覧に下書きが含まれないこと、`display_at` の新しい順に返ること、`display_at` の意味（予約済みと予約日時つきの下書きは予約日時、予約日時のない下書きは最後に保存した日時）を追記
- 下書きに予約日時があるかどうかは `posts get` の `scheduled_at` で確認することを追記

## 2026-08-27

### `account` コマンドを削除し、APIキー検証を `connections` に変更

- アカウント情報の取得はスキルの投稿フローに必須ではないため、APIの `GET /api/v1/account` 廃止に合わせて依存を外した
- `account` コマンドを削除（`scripts/post-mesh.js`、SKILL.md。README.mdには元から記載なし）
- `setup` のAPIキー有効性検証を `GET /account` から `GET /connections` に変更。成功時の出力は `account` から `connections` になる
- 「セットアップの確認」の実行例から `account` を削除し、`config show` のみに変更

## 2026-08-10

### TikTokの公開範囲とコメント・デュエット・ステッチの指定に対応

- `targets[].tiktok_privacy_level` を記載（この投稿を見せる相手。省略すると全員に公開。`tiktok_draft` との併用は400）
- 「TikTokの公開範囲」節を追加。post meshが扱うのは `PUBLIC_TO_EVERYONE` と `SELF_ONLY` の2つで、非公開アカウントでは前者を選べないことを明記
- 選べない値を指定すると投稿は作成されず `TIKTOK_PRIVACY_LEVEL_UNAVAILABLE` で400になること、エラーメッセージに選べる値が含まれるので選び直して再送できることを記載
- エラーが返ったときは勝手に値を選ばず、選べる値を示してユーザーに確認する手順を追加
- `targets[].tiktok_allow_comment` / `tiktok_allow_duet` / `tiktok_allow_stitch` を記載（`false`で禁止。デュエットとステッチは動画のみで、画像投稿での指定は400。アカウント側で無効な場合は`true`でも無効のまま投稿される）

## 2026-07-30

### 下書き保存（`draft: true`）を正式記載し「下書き」依頼の振り分けを更新

- `draft` フィールドを記載（`true` でSNSへ配信せずpost mesh内に下書き保存。`scheduled_at` との併用は400）
- 「下書きの作成」の投稿例を追加。下書きから公開への昇格はWebアプリの編集画面でのみ可能で、APIからはできないことを明記
- 「「下書き」という依頼の扱い」節を、post meshの下書き保存 / TikTokアプリの受信箱への下書き送信（`tiktok_draft`） / 予約投稿の3択を確認する内容に書き換え
- `posts list` のステータス値に `draft` を追加、`posts cancel` が下書きも対象であることを追記
- `targets[].caption` と `targets[].youtube_title` は下書きでのみ省略可、公開時は必須であることを明記（キャプションは1文字以上で空文字は400）

## 2026-07-29

### Xへの動画投稿に対応

- プラットフォーム対応表にXの動画投稿を追加（README.md、SKILL.md）
- 対応投稿タイプの動画投稿の一覧にXを追加（README.md）
- 推奨ワークフローの動画の投稿先にXを追加
- 投稿先ごとの動画の制約（長さ・ファイルサイズ）を表で追記。X（0.5〜140秒・512MB）、TikTok（180秒以内・ファイルサイズ制限なし）、Instagram（3〜900秒・300MB）、Threads（300秒以内・1GB・映像ビットレート100Mbps以内）、YouTube（長さ・サイズとも制限なし）。アップロード自体の上限は動画1GB
- 動画投稿の例にX宛のtargetを追加
- 対応画像形式から.gifを削除（実装のアップロードAPIがimage/gifを受け付けないため）

## 2026-07-10

### TikTokの画像投稿・下書き・おすすめ音楽の記載を追加

- プラットフォーム対応表にTikTokの画像投稿を追加（README.md、SKILL.md）
- `targets[].tiktok_draft` を記載（公開せずTikTokアプリの受信箱へ下書き送信。動画・画像対応、24時間あたり5件まで）
- `targets[].tiktok_auto_add_music` を記載（TikTokへの画像投稿でおすすめ音楽を自動追加。`image` 以外や `tiktok_draft` との併用は400）
- 未記載だった `targets[].is_ai_generated`（TikTokのAI生成ラベル）を記載
- SKILL.mdに `tiktok_draft` と `tiktok_auto_add_music` の投稿例を追加
- 投稿例からAPIが読まないトップレベル `caption` を削除、`media_ids` の枚数上限（投稿先のうち最も厳しいプラットフォームの上限）を明記

## 2026-04-13

### SKILL.mdの安全性・信頼性を改善

- 投稿先アカウントの確認を必須化（連携アカウントが1つでも省略しない）
- `posts create`に`--data`フラグ必須を明記（stdinパイプは動作しない）
- 長文キャプションのシェルエスケープ対策（Writeツール + `$(cat ...)`方式）
- ポーリングで`sleep`を使わず`posts get`を直接再実行する方式に変更
- プラットフォーム対応表を修正（Instagram画像対応を追加、X動画を削除）
- 429レート制限時のリトライ手順を明確化

### リポジトリ構成の整備

- CHANGELOG.md、CLAUDE.md、LICENSE（MIT）、.gitignoreを追加

## 2026-03-24

### 初回リリース

- SKILL.md: マルチプラットフォームSNS投稿スキル
- scripts/post-mesh.js: CLIラッパー（Node.js 18+、ゼロ依存）
- 対応プラットフォーム: YouTube、TikTok、Instagram、X、Threads、Facebook
- テキスト、画像、動画投稿に対応
- 予約投稿、マルチプラットフォーム同時投稿に対応
