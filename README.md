# post mesh — Agent Skills

AIエージェントから YouTube、TikTok、Instagram、X、Threads、Facebook に投稿できる [post mesh](https://post-mesh.com) のスキルです。Claude Code はあくまで一例で、Codex・openclaw・Hermes Agent など、シェルコマンドを実行できるAIエージェントなら同様に使えます。

## インストール

このスキルは手順書（`SKILL.md`）とゼロ依存のNode CLI（`scripts/post-mesh.js`）でできています。スキル形式に対応したエージェントは手順書ごと読み込め、未対応でも CLI を直接呼び出せます。

多くのAIエージェントに対応した `skills` CLI（agentskills.io 標準）でインストールします。インストール済みのエージェントを検出し、それぞれのディレクトリ（`.claude/skills/` など）へ自動で入れてくれます:

```bash
npx skills add hid3h/post-mesh-agent-skills
```

特定のエージェントにだけ入れたいときは `-a` で指定します（例: `npx skills add hid3h/post-mesh-agent-skills -a claude-code`）。

### Claude のプラグインとして使う

このリポジトリは Claude のプラグインとしても使えます。プラグインには、このスキルと post mesh の MCP コネクタ（`https://post-mesh.com/api/mcp`）がまとめて入っています。Claude からは MCP コネクタを使うのがおすすめです。post mesh のアカウントでOAuthログインするので、APIキーを渡さずに投稿の作成・予約・一覧ができます。スキルの CLI（`scripts/post-mesh.js`）を使うときだけ、下の「セットアップ」のとおりAPIキーを設定します。

Claude Code でローカルに試すときは、取得したリポジトリを指定して起動します（その起動中だけ読み込まれます）:

```bash
git clone https://github.com/hid3h/post-mesh-agent-skills.git
claude --plugin-dir ./post-mesh-agent-skills
```

### 手動インストール

リポジトリを取得し、エージェントに手順書とCLIを参照させます（例: `skills/post-mesh/SKILL.md` を読ませ、`skills/post-mesh/scripts/post-mesh.js` を実行させる）:

```bash
git clone https://github.com/hid3h/post-mesh-agent-skills.git
```

スキル形式のディレクトリ（`.claude/skills/` など）へ手動で入れるならシンボリックリンクを張ります:

```bash
ln -s "$(pwd)/post-mesh-agent-skills/skills/post-mesh" ~/.claude/skills/post-mesh
```

## セットアップ

1. [post-mesh.com](https://post-mesh.com) でアカウントを作成
2. SNSアカウントを連携（設定 > 連携）
3. APIキーを発行（設定 > APIキー）
4. APIキーを設定します。使っているエージェント（Claude Code、Codex、openclaw、Hermes Agent など）に「post mesh のAPIキーを設定して: YOUR_API_KEY」と頼むか、CLI を直接実行します:

```bash
./scripts/post-mesh.js setup --key YOUR_API_KEY --global
```

キーは `~/.config/post-mesh/config.json` に保存されます。無効なキーの場合はエラーを返すので、設定 > APIキー で正しいキーを確認してください。

## できること

- **テキスト投稿** — X、Threads、Facebook
- **画像投稿** — Instagram、TikTok、X、Threads、Facebook
- **動画投稿** — YouTube、TikTok、Instagram、X、Threads
- **予約投稿** — 全プラットフォーム対応
- **下書き保存** — SNSへ配信せずpost meshに保存（公開はpost meshのWebアプリから）
- **マルチプラットフォーム同時投稿** — 1回の指示で複数のSNSに投稿

## 使い方

使っているAIエージェント（Claude Code、Codex、openclaw、Hermes Agent など）に、ふだんの言葉で頼むだけです:

```
> XとThreadsに「AIエージェントから投稿しています！」と投稿して
```

これだけです。スキルがアカウントの確認、投稿の作成、ステータスの確認まですべて行います。

## 対応プラットフォーム

| プラットフォーム | テキスト | 画像 | 動画 |
|------------------|----------|------|------|
| YouTube          |          |      | o    |
| TikTok           |          | o    | o    |
| Instagram        |          | o    | o    |
| X                | o        | o    | o    |
| Threads          | o        | o    | o    |
| Facebook         | o        | o    |      |

## 必要なもの

- Node.js 18以上
- シェルコマンドを実行できるAIエージェント（[Claude Code](https://claude.ai/claude-code)、Codex、openclaw、Hermes Agent など）。スキル形式に未対応のエージェントでも `scripts/post-mesh.js` を直接呼び出せます。

## 通信と保存するデータ

### MCP コネクタ

- 接続先は `https://post-mesh.com/api/mcp` だけです。認証は post mesh のOAuth（`https://post-mesh.com/.well-known/oauth-protected-resource` などの認可・メタデータの取得を含む）です
- 投稿の本文・メディア・予約日時などを post mesh に送り、連携アカウントや投稿の状態を受け取ります
- post mesh は、ユーザーが選んだ SNS（YouTube、TikTok、Instagram、X、Threads、Facebook）に投稿を配信します

### CLI（`scripts/post-mesh.js`）

- リクエストは post mesh のAPI（`https://post-mesh.com/api/v1`）に送ります。APIキー、投稿の本文と設定、アップロードするファイルの名前・サイズ・種類を送り、連携アカウント、投稿の詳細、配信の状態を受け取ります
- 画像・動画のファイル本体は、APIが返す署名付きURL（Google Cloud Storage、`https://storage.googleapis.com/`）に送ります。このリクエストにAPIキーは付けません
- APIキーは、環境変数 `POST_MESH_API_KEY`、コマンドを実行したフォルダの `.post-mesh/config.json`、`~/.config/post-mesh/config.json` の順に探して、最初に見つかったものを使います。キーは post mesh のAPIにだけ送ります
- `setup` はキーを平文のJSONで保存してから、キーが有効かを確かめます。保存先は、`--global` を付けると `~/.config/post-mesh/config.json`、付けないとコマンドを実行したフォルダの `.post-mesh/config.json` です。既存の設定は上書きし、キーが無効でもファイルは残ります。フォルダに保存するときは、そのフォルダに `.gitignore` があれば `.post-mesh/` を追記します。保存したファイルは自動では消えないので、不要になったら削除してください
- 長い本文を投稿するとき、スキルの手順では一時ファイル `/tmp/post-data.json` に投稿内容を書き出します

### post mesh 側での保存

投稿内容やメディアは、post mesh のサービスを使っている間保存され、問い合わせで削除を依頼できます。詳しくは [プライバシーポリシー](https://post-mesh.com/privacy) と [利用規約](https://post-mesh.com/terms) をご覧ください。

## リンク

- [post mesh](https://post-mesh.com)
- [APIドキュメント](https://post-mesh.com/api/openapi)
