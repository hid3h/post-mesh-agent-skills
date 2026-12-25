# post mesh Agent Skills — 開発ガイダンス

## リポジトリ構成

```
skills/post-mesh/
├── SKILL.md          ← スキル本体（frontmatter + 手順）
└── scripts/
    └── post-mesh.js  ← CLIラッパー（Node.js 18+、ゼロ依存）
plugins/post-mesh/    ← Claudeプラグイン（ディレクトリに申請するのはこのフォルダ）
├── .claude-plugin/
│   ├── plugin.json   ← MCPコネクタ（https://post-mesh.com/api/mcp）の設定
│   └── icon.png
├── skills/post-mesh/SKILL.md  ← MCPのツールで投稿する手順（CLI版とは別）
├── README.md
└── LICENSE
```

## プラグイン（plugins/post-mesh）のルール

- 認証済み（Verified）でない組織は、ディレクトリにスクリプト・`allowed-tools`・`CLAUDE.md`・認証情報を読むコードを入れられない。プラグインのフォルダには Markdown・JSON・画像・LICENSE だけを置く
- CLI版のスキル（`skills/post-mesh/`）をプラグインに入れない。プラグインのスキルはMCPのツールを使う
- プラグインのスキルの本文に、URL・ドメイン・メールアドレス・コマンド（インストール手順、シェルのコマンド、`npm` などの名前）を書かない。ディレクトリの自動チェック（Directory policy）は単語で判定し、1.0.0はスキルの中のURLとドメインで差し戻された（2026-12-11）。プラグイン直下のREADMEも同じで、コードブロックも置かない（1.0.5がREADMEのコードブロックで不可。2026-12-25）。URLを書けるのは `plugin.json` のリンク用の項目と `mcpServers` だけ
- 説明文・スキルなど画面に出る文言は日本語で書き、サービス名は「ポストメッシュ」と書く（識別子の `post-mesh` は変えない）
- `plugin.json` の `name`・`displayName`・`author` と `mcpServers` は、公開中の版と同じにする。変えると自動審査で不可になる（1.0.2は表示名、1.0.3は `mcpServers` のキーで不可。2026-12-14）
- プラグインに、許可ウェブサイトへの追加など、Claudeの通信の制限をゆるめる案内を書かない（1.0.4がDirectory policyで不可。2026-12-24）
- MCPのツールが変わったら、`plugins/post-mesh/skills/post-mesh/SKILL.md` も合わせる
- リリースするときは `plugin.json` の `version` を上げること（上げないと既存ユーザーに更新が届かない）
- 変更後は `claude plugin validate plugins/post-mesh` を通すこと（`icon` や `documentationUrl` などディレクトリ掲載用の項目の警告は想定どおり）

## SKILL.md（CLI版）編集のルール

- `last-updated`を変更日に更新すること
- `allowed-tools`を変更しないこと（`Bash(./scripts/post-mesh.js:*)`のみ）
- 500行以内を維持すること
- コマンド例は実際に動作するものだけ記載すること

## scripts/post-mesh.jsのルール

- 外部依存なし（Node.js built-in fetchのみ）
- すべてのコマンドはJSONを出力すること
- APIキーをログに出力しないこと

## コミットメッセージ

日本語で記述。変更内容が明確にわかるようにする。

## テスト

SKILL.mdを変更した場合、以下の観点で動作確認すること:

- 投稿先アカウントの確認フローが正しく動くか
- コマンド例が正しい形式か
- 推奨ワークフローのステップに抜け漏れがないか
