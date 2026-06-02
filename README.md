# review-pr

`review-pr` はチーム内で共有するための Codex Plugin です。

## インストール

1. このリポジトリを clone します。
2. Codex でこのリポジトリの marketplace を追加します。

```sh
codex plugin marketplace add /Users/sunagaku/Desktop/codexbook/.agents/plugins/marketplace.json
```

3. Codex で `review-pr` Plugin を有効化します。

## 使い方

- PR や差分をレビューしたいときに `review-pr` を使います。
- `review` Skill を含んでいるので、指摘の抽出、リスク整理、テスト観点の確認に使えます。
- レビュー結果は、重要度の高い順に、必要ならファイル名や行番号つきでまとめます。
