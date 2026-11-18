# muse

`muse_tarot_reading.html` だけでできたタロット占いアプリ（Claude API を使う）。

## Claude と Codex の役割分担

| 担当 | 役割 |
|---|---|
| **Claude（メイン）** | まみたそと相談する窓口。仕様決め、実装、デザイン、占いの文章・プロンプト、コミット |
| **Codex（サブ）** | セカンドオピニオン。Claude が書いた変更のレビュー、バグ探し、別案出し |

### 進め方
1. Claude が変更を実装する
2. 変更がそれなりに大きいときは、コミット前に Codex にレビューさせる
   `codex exec -s read-only "<レビュー依頼>"`
3. Codex の指摘は Claude が判断して取り込み、何を採用して何を見送ったかをまみたそに短く報告する
4. まみたそが「Codexに書かせて」と言ったときだけ、Codex に実装させる（`-s workspace-write`）

### Codex を使うときの注意
- 新しいセッションでは `codex` が入っていないことがある：`npm install -g @openai/codex` → `codex login --device-auth`（コードはまみたそに入れてもらう）
- Codex にファイルを書き換えさせたら、Claude が必ず差分を確認してからコミットする
