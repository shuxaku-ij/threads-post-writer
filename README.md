# Threads投稿ライター

一次情報（自分自身の直接の体験など、オリジナル情報のこと）をもとに、Threadsの単独投稿・連続投稿を作成・推敲するChatGPT／Codex用プラグインです。

専門的な設定は不要です。このページの「いちばん簡単なインストール方法」にある文章をCodexへコピーすれば、導入を依頼できます。

## できること

- 冒頭フックを3案作る
- Threadsの単独投稿を書く
- 長い内容を連続投稿へ分割する
- 既存原稿を、短い文と自然な改行に整える
- 本文とつながるCTAを作る
- 確認が必要な数字や実績を明示する

## できないこと

- Threadsへ自動投稿する
- 「必ずバズる」「必ず集客できる」と保証する
- 入力されていない体験、実績、数字、顧客の声を作る
- 投稿内容の法務・権利確認や、人による公開判断を代行する

## インストール前に用意するもの

- ChatGPTのCodexデスクトップアプリ、またはCodex CLI
- インターネット接続
- このGitHubリポジトリを閲覧できる権限

公開リポジトリとして配布されている場合、GitHubアカウントは必須ではありません。非公開リポジトリの場合は、閲覧権限とGitHub認証が必要です。

## いちばん簡単なインストール方法

### 1. Codexを開く

Codexデスクトップアプリを起動し、新しいタスクを開きます。

### 2. 次の文章をコピーして送る

下の枠内をすべてコピーし、Codexへ貼り付けてください。

```text
次のGitHubリポジトリをプラグイン・マーケットプレイスとして追加し、
threads-post-writer プラグインをインストールしてください。

https://github.com/shuxaku-ij/threads-post-writer

インストール後、正常に追加されたか確認してください。
必要なコマンド実行の承認が表示されたら、内容を確認して私に許可を求めてください。
```

### 3. 確認画面が出たら許可する

Codexからコマンド実行の確認が表示された場合は、対象がこのリポジトリと `threads-post-writer` であることを確認して許可します。

### 4. 新しいタスクを開く

インストール完了後、新しいタスクを開いてください。新しく導入したスキルが読み込まれます。

### 5. 動作確認する

次の文章を送ります。

```text
$threads-post-writer を使って、Threads投稿を作りたいです。
必要な情報を質問してください。
```

テーマ、読者、目的、一次情報などを聞かれたら、分かる範囲で回答してください。

## コマンドでインストールする方法

上の方法でうまくいかない場合は、Codexのターミナルで次の2行を順番に実行します。

```bash
codex plugin marketplace add shuxaku-ij/threads-post-writer
codex plugin add threads-post-writer@threads-post-writer
```

完了したらCodexで新しいタスクを開き、`$threads-post-writer` を呼び出します。

## 使い方

### 最小限の依頼

```text
$threads-post-writer を使って、Threads投稿を作ってください。

テーマ：
想定読者：
投稿の目的：
一番伝えたいこと：
自分の体験・観察・実績・失敗・具体例：
```

### 詳しく指定する場合

```text
$threads-post-writer を使って、次の入力からThreads投稿を作ってください。

テーマ：
想定読者：
投稿の目的：
一番伝えたいこと：
自分の体験・観察・実績・失敗・具体例：
投稿形式：単独／連続／おまかせ
読者に促したい行動：
紹介する固定投稿・商品・URL：
使ってよい数字と、その根拠・対象期間：
口調：
避けたい表現：
```

情報が足りず、原稿の正確性や方向性が変わる場合、スキルは推測で埋めずに確認質問をします。

## 更新方法

新しいバージョンが公開されたら、次を実行します。

```bash
codex plugin marketplace upgrade threads-post-writer
codex plugin add threads-post-writer@threads-post-writer
```

更新後は新しいタスクを開いてください。

## アンインストール方法

```bash
codex plugin remove threads-post-writer@threads-post-writer
```

## うまくいかないとき

### `codex: command not found` と表示される

Codex CLIが利用できる状態か確認してください。デスクトップアプリを利用している場合は、新しいタスクで次のように依頼できます。

```text
Codexのプラグインをインストールできる環境か確認してください。
まだコマンドは実行せず、必要な準備だけ説明してください。
```

### プラグインが見つからない

次を確認します。

```bash
codex plugin list
```

一覧に `threads-post-writer` があるか確認してください。表示されない場合は、マーケットプレイス追加からやり直します。

### インストールしたのに呼び出せない

- Codexで新しいタスクを開く
- `$threads-post-writer` と正確に入力する
- Codexを再起動する

### 非公開リポジトリへアクセスできない

GitHubへのログインと、このリポジトリの閲覧権限が必要です。管理者へアクセス権を確認してください。

## 安全上の注意

- このプラグインは原稿作成用であり、Threadsへ自動投稿しません。
- 投稿前に、事実、数字、顧客情報、権利、リンク先を人が確認してください。
- 強いフックが本文と一致しない場合は使用しないでください。
- 単一投稿の結果だけで、売上や反応との因果関係を断定しないでください。

## プラグインの構成

```text
.agents/plugins/marketplace.json
plugins/threads-post-writer/
├── .codex-plugin/plugin.json
└── skills/threads-post-writer/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        ├── input-template.md
        └── post-patterns.md
```

## 公式ドキュメント

- [OpenAI Docs：Build skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI Docs：Build plugins](https://learn.chatgpt.com/docs/build-plugins)

## ライセンス

[MIT License](LICENSE)

## 免責

このプラグインは投稿の成果を保証するものではありません。生成された原稿は、利用者が確認・修正したうえで公開してください。
