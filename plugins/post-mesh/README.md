# post mesh — Claude プラグイン

Claude から YouTube、TikTok、Instagram、X、Threads、Facebook に投稿・予約投稿できる [post mesh](https://post-mesh.com) のプラグインです。post mesh の MCP コネクタと、投稿の手順を Claude に教えるスキルが1つにまとまっています。

## 入っているもの

- **MCP コネクタ**（`https://post-mesh.com/api/mcp`）: 連携済みSNSアカウントの一覧、投稿の作成・予約・下書き保存、投稿の一覧と状態の確認、予約の取り消し、メディアの取り込み、投稿の数値の取得ができます
- **スキル `post-mesh`**: 投稿先アカウントの確認、投稿前の最終確認（承認）、「下書き」の意味の確認、投稿後の状態確認など、安全に投稿するための手順です。スキルは手順書（Markdown）だけで、プログラムは含みません

## 必要なもの

1. [post-mesh.com](https://post-mesh.com) のアカウントと、投稿できる契約（またはトライアル）
2. post mesh でのSNSアカウントの連携（設定 > 連携）

プラグインを入れて初めて使うとき、post mesh のアカウントでOAuthログインします。APIキーは要りません。

## 使い方

ふだんの言葉で頼むだけです。

```
XとThreadsに「新しい記事を公開しました」と投稿して
```

```
来週月曜の朝9時に、Instagramにこの画像を予約投稿して（Google Driveの共有リンク: ...）
```

```
先週の投稿の状態を一覧で見せて
```

Claude は、投稿先のアカウントと内容、いつ出すかをまとめて見せて、あなたの承認を待ってから投稿します。

## 通信と保存するデータ

- 接続先は post mesh の MCP サーバー（`https://post-mesh.com/api/mcp`）だけです。認証は post mesh のOAuthで、認可とメタデータの取得（`https://post-mesh.com/.well-known/oauth-protected-resource` など）を含みます
- 投稿の本文・メディア・予約日時・投稿の設定を post mesh に送り、連携アカウントや投稿の状態・数値を受け取ります
- post mesh は、あなたが選んだSNSに投稿を配信します
- 画像・動画を Google Drive の共有リンクから取り込むときは、post mesh がそのリンクからファイルを取得します
- 手元のファイルをアップロードするときは、post mesh が発行する署名付きURL（Google Cloud Storage、`https://storage.googleapis.com/`）にファイル本体を送ります
- プラグイン自体は、あなたのパソコンにデータや認証情報を保存しません

post mesh での保存と削除は、[プライバシーポリシー](https://post-mesh.com/privacy)（11節「ChatGPT・Claude等のAIアシスタント連携（MCP）」）のとおりです。投稿内容やメディアはサービスの利用中は保存され、[お問い合わせ](https://post-mesh.com/contact)から削除を依頼できます。利用規約は [こちら](https://post-mesh.com/terms) です。

## サポート

- [post mesh](https://post-mesh.com)
- [お問い合わせ](https://post-mesh.com/contact)
- [Claude から post mesh で投稿する方法](https://post-mesh.com/articles/claude-mcp-sns-posting)

## ライセンス

MIT
