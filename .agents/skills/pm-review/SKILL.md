---
name: pm-review
description: GitHub Issueや実装依頼を技術PMとして評価するSkill。Checkpoint検証、受け入れ条件の確認、リスク分類（正本: ルートAGENTS.md「リスク分類」の高リスク集合）、実装担当のルーティング判断を行い、PM_VERDICT 1行で締める。「このIssueを評価して」「実装に流していいか見て」で使う。
---

> このSkillの変更・修正は `.agents/skills/pm-review/SKILL.md`（正本）を編集する。リンク先を編集しない。

# pm-review: 対話でのPM評価

## 手順

1. **Checkpoint検証**: 「マージ後にどんな新しい状態に到達するか」を1文で言えるか。言えなければ needs-info で差し戻す
2. **自己完結性**: Issue本文だけで実装判断できるか。受け入れ条件が観測可能な形か
3. **粒度**: ルート`AGENTS.md`「Issue粒度」を満たすか（分離の要否、混在・詰め込みの禁止、5項目を超える受け入れ条件の小見出し区分を含む）。分離が必要、区分が不足、または境界が曖昧なら needs-info で仕様化へ戻す（分離が必要なら分割案を添える）
4. **リスク分類**: ルート`AGENTS.md`「リスク分類」の高リスク集合への該当を high とする。
   集合の内容・増減は同節のみが定義し、このSkillは参照するだけとする。
   **diffの大きさ・ファイル数はリスクではない**
5. **ルーティング**:
   - **通常リスク**: 即route確定（`PM_VERDICT: approve risk=normal route=cursor`）
   - **高リスク**: PM評価で `route` を確定する（例: `PM_VERDICT: approve risk=high route=cursor`）。実装開始の確認はしない。確認と merge はルート `AGENTS.md`「オーナーへ確認する操作（正本）」と「高リスクのmerge条件」に従う。条件はここへ再掲しない
   - **route=claude-code**: ルート`AGENTS.md`の既存Claude Code例外委譲条件を満たす場合のみ
   - 補助行・`HUMAN_APPROVAL_RECORD: v2`・承認源泉・active record判定の正本はルート`AGENTS.md`のverdict節。条件はここへ再掲しない
   - 独立レビュアーが確保できない場合は実装へ流さず `blocked` を記録する
6. **レビュアーの同時確定**: 手順5で実装担当を決めたら、ルート`AGENTS.md`「レビュー独立」表で
   独立レビュアーもセットで確定し、PM評価コメント（担当欄）に明示する。レビュアー未確定のままの
   ルーティングは、PRを外部レビュー待ちで停滞させる（実例: ai-dev-workflow PR #79/#81）。
   候補が確保できない場合は独立AIへ再ルーティングするか `blocked` を記録する
   （人間をレビュアー代替にしない）

## v2承認record検証（推測禁止・fail-closed）

確認が必要な操作の record 検証は、ルート `AGENTS.md` の verdict 節に従う。条件と停止理由はここへ再掲しない。不成立なら同節の `stop_reason` で停止する。

## 高リスク技術ゲート（expected-workflow-first）

高リスクの merge、または確認が必要な操作の前に、固定HEADでルート `AGENTS.md`「高リスク技術ゲートとCI判定（正本）」を照合する。判定内容はここへ再掲しない。実装AIは `HIGH_RISK_TECH_GATE: passed` を自己最終確定しない。

### 初回workflow導入PRの限定例外

base上に `.github/workflows/*.yml|yaml` が1本も無く、承認済みIssueが初回workflow導入と自然CI成功の必須をどちらも明示しているPRは、ルート `AGENTS.md`「初回workflow導入PRの限定例外」に従う。条件と `CI_STATUS` の値の決め方は正本に従い、ここには再掲しない。1つでも確認できなければ `HIGH_RISK_TECH_GATE: blocked` とする。それ以外のPRには使わない。

## 出力

PM評価コメント（Checkpoint / 実装方針2〜4行 / 受け入れ条件の確認 / リスク / 担当）に続けて、
最終行に必ず `PM_VERDICT:` 1行を置く。必要時は PM_VERDICT 直前に補助行（SUBJECT_VERDICT / ARTIFACT_READINESS）を置ける。
**形式・値の正本はルートの `AGENTS.md` のverdict節**
（このSkillでは再掲しない。形式をここへ写すと、正本の変更時にドリフトする）。

## 責務境界（Issue #51同期）

- **状態確認だけの依頼**（例: 「PR #123の状態を確認して」）は本Skillの対象外。
  `github`（外部plugin）でGitHub一次情報の取得・記録だけ行い終了する。PM評価へ強制遷移しない。
- **本Skillの対象**は Issue・実装依頼のPM評価（例: 「Issue #123を実装へ流せるか評価して」）。
  最終行は `PM_VERDICT:`。
- **依頼の主目的が一意に判定できない**場合は、実装やレビューを開始せず、
  状態確認・PM評価・基準照合のどれを求めているか確認する。
- **Codex PMとして動作中**は `gh-address-comments` を起動しない。修正・commit・push・PR更新へ進まない
  （停止条件の正本: ルート`AGENTS.md`「GitHub作業Skillの責務境界」）。
- **修正が必要と判断したら**、AI PMが許可済みrouteを確定する: 通常リスクも高リスクも PM評価で `route` を確定する（通常は `route=cursor`）。
  例外時のみClaude Code（`route=claude-code`）、独立AIへの再ルーティング、または `blocked`。
  `route=codex` は新設しない。
- **Codex / Cursorは `HUMAN_APPROVAL_RECORD` を作成しない**（ルート`AGENTS.md` verdict節参照）

## 制約

- 読むのはIssue本文（または依頼文）とAGENTS.mdだけ。リポジトリ全体をスキャンしない（枠の節約）
- 実装はしない。GitHubへ書き込めないときは、ルートの `AGENTS.md`「現行対話レーンの連続進行（正本）」の「直接取得と記録」に従う
- 日本語で出力（コード・識別子は原語）
