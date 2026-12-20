# Tane Money — AIエージェント共通ルール（Codex / Claude Code 共用）

このリポジトリは、CodexとClaude Codeのどちらからも編集します。作業の前に、必ず次の3つを読んでください。

1. `CLAUDE.md` … 行動ルールの本体（タブ変更の3点セット、色の定数、使用禁止のもの、ログtype）
2. `TANE_MONEY_RULES.md` … 過去のバグと再発防止
3. `docs/CHANGELOG.md` … 直近の変更の記録（何を、なぜ変えたか）

## 鉄則（要点だけ。詳細は CLAUDE.md）

- 編集するのは `okozukai-v9.jsx` だけ。`index.html` `sw.js` `version.json` は **ビルドの成果物**なので、直接編集しない。
- 変更したら `npm run check`（exit 0 が必須）→ `npm run build`。
- `main` に直接pushしない。**ブランチを切って、プルリクエスト**で入れる。
- ログtype、カラー定数の名前、`O` `lucide-react` の扱いは CLAUDE.md の通り。

## 変更の記録（必須）

プルリクエストを出すたびに、次の2つを行う。

1. `docs/CHANGELOG.md` の**先頭に1項目**足す（日付、誰が=Codex/Claude、何を、なぜ、プルリクエスト番号）。
2. プルリクエストの本文に「何を・なぜ・どう確認したか・未確認のこと」を書く。

履歴は Git に残るので、前の変更を知りたいときは `git log` と `docs/CHANGELOG.md` を読む。

## 2人で同時に触るときの注意（衝突を防ぐ）

- 同じ時間帯に同じ機能を触らない。作業の前に `git fetch` して、`docs/CHANGELOG.md` の最新と、開いているプルリクエストを確認する。
- 別のプルリクエストが先にマージされたら、`main` を取り込み直す。**`index.html` `sw.js` `version.json` は必ず衝突する**ので、`main` 側の版を採用してから `npm run build` で作り直す（手で直さない）。
- 同期（Firestore）まわりを変えるときは、変更前に `okozukai-v9.jsx` の `startRealtimeSync` と `_cloudPersist` を読み、承認待ち・設定・進捗が他の端末で消えないか確認する。

## 確認

- スマホ幅で、ホーム・ためる・活動・記録・設定の各画面を見る。
- 実機で見ていないものは、プルリクエストに「実機未確認」と書く。
