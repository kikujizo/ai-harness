# AI協働ハーネス v3.1（テンプレートリポジトリ版）

> このリポジトリ（`kikujizo/ai-harness`）が本ハーネスの正本。ローカル・Vault内のコピーは作業用であり、矛盾時はこのリポジトリが勝つ。
> （SSOT原則）

4AI協働体制（ChatGPT=仕様化・起票・オーナー窓口（高リスク承認record作成・結果説明） / Codex=技術PM・受け入れ条件照合を先に行う独立レビュー / Cursor=実装 / Claude Code=フェールセーフ・条件付き追加レビュー、通常フローの既定レビュアーではない。追加レビューの条件はルートの [AGENTS.md](AGENTS.md) を参照）を、
どのGitHubリポジトリにも置ける形にした汎用ルール＋Skill集。
**リポジトリの形＝導入後の形**（テンプレートリポジトリ）。配布物と実運用の二重構造は持たない。

## 30秒ガイド

- **導入する** → [docs/harness/setup.md](docs/harness/setup.md)（Use this template →`setup-links`→貼付2件で導入）
- **ルールの正本** → [AGENTS.md](AGENTS.md)（役割分担・リスク分類・出力契約はここが唯一の正本）
- **AI別の設定** → [docs/harness/roles/](docs/harness/roles/)（chatgpt / codex / claude-code / cursor）
- **ループを作る・直す** → [docs/harness/loops/principles.md](docs/harness/loops/principles.md)＋[.agents/skills/loop-design/](.agents/skills/loop-design/SKILL.md)
- **知見をルールに育てる** → [docs/harness/knowledge/reflux.md](docs/harness/knowledge/reflux.md)＋[.agents/skills/knowledge-reflux/](.agents/skills/knowledge-reflux/SKILL.md)

## 導入

### For Humans

1. GitHubの **Use this template** で自分のリポジトリを作る（またはclone/丸コピー）
2. リポジトリルートで `setup-links.bat`（Windows）/ `sh setup-links.sh`（macOS/Linux）を実行
   → `.agents/skills` への `.claude/skills` ジャンクション（リンク）が張られる
3. 貼付2件（ツール制約による手動同期）:
   [docs/harness/roles/chatgpt.md](docs/harness/roles/chatgpt.md) → ChatGPTの Project instructions、
   [docs/harness/roles/codex.md](docs/harness/roles/codex.md) → Codexのカスタム指示
4. [docs/risk-dial.md](docs/risk-dial.md) の記入欄を埋める

詳細手順・導入後チェックは [docs/harness/setup.md](docs/harness/setup.md)。

### For LLM Agents

このリポジトリをClaude Code等のエージェントに開かせ、[docs/harness/setup.md](docs/harness/setup.md) を読ませて
セットアップ（リンク生成・チェック）を実行させる。貼付2件（ChatGPT / Codex）はリポジトリ外ツールへの
手動同期のため人間が行う。

## 構成マップ

隠しフォルダ（`.`始まり）も含めて、すべて導入後の実配置そのもの。

| 場所 | 役割 |
|---|---|
| `AGENTS.md`・`CLAUDE.md` | 全AI共通の正本 / Claude Code実効ルール（ルート直下の実効ファイル） |
| `.claude/settings.json` | Claude Codeの権限（読み取り許可・破壊/秘匿deny）の実JSON |
| `.cursor/rules/ai-workflow.mdc` | Cursorの実効ルール（`alwaysApply`） |
| `.agents/skills/*/SKILL.md` | **Skillの正本（SSOT）**。本数は固定しない。実在は `.agents/skills/*/SKILL.md` で確認。Codexは直接読む。Claude Codeは `setup-links` のリンク経由 |
| `.claude/skills` | `setup-links` が張るジャンクション（macOS/Linuxはシンボリックリンク。`.gitignore` 済み・コミットしない） |
| `setup-links.bat`・`setup-links.sh` | リンク生成・検証（`--check`） |
| `docs/templates.md`・`docs/criteria/`・`docs/risk-dial.md`・`docs/loop-ledger.md` | **運用正本**（導入先で記入して育てる） |
| `docs/harness/` | 静的リファレンス（setup / roles解説 / loops / knowledge / ops） |
| `docs/inbox/` | 未消化の外部参考。正本ではない。消化の可否は ChatGPT が判断し、昇格の確定には実装AIと別の主体によるレビューの approve を要する |

## 設計原則（このハーネス自体が従うルール）

1. **正本1箇所**: 同じ定義を複数ファイルに書かない。他ファイルは正本への参照で扱う。実効ファイルが正本、`docs/harness/roles/` は解説
2. **経緯レス正本**: 旧版・移行済み・制作経緯を正本に置かない。経緯は Decision Log が担う（[docs/harness/knowledge/ssot.md](docs/harness/knowledge/ssot.md)）
3. **役割と自動化の分離**: 役割分担（4AI）と自動化の有無（対話 / CI/CD）は独立した軸。
   本ハーネスは対話運用がベースで、CI/CD自動レーンは「承認の第2の源泉（状態機械）」として追加できる
4. **実績ベースの昇格**: ルール・基準・ループの自律度は、実績（参照回数・×検出・完走実績）でのみ昇格し、インシデントで即降格する

## Skillティア・責務境界・発動優先順位

Skill本数は固定しない。**実在Skill**は `.agents/skills/*/SKILL.md` を正とする。
以下の表は人間向け索引であり、**導入予定Skillは未導入**である（ディレクトリが存在しない）。
lab 規則の規範的正本は [AGENTS.md](AGENTS.md)「Skills」節（AI判断発動・宣言・実績記録・Archive含む）。本節は規範全文を重複定義しない。

### 現存Skill（`.agents/skills/` に実在）

| Skill（ディレクトリ名） | ティア | 主責務 | 発動 |
|---|---|---|---|
| `design-check` | core | 実装前の設計チェック（5行） | description トリガー |
| `handoff-report` | core | セッション引き継ぎ資料 | description トリガー |
| `knowledge-reflux` | core | 知見の正本還流 | description トリガー |
| `loop-design` | core | 品質ループ設計 | description トリガー |
| `orchestrate` | core | 作業の分解・下位モデルへの委譲設計 | description トリガー |
| `pm-review` | core | Issue/依頼のPM評価・ルーティング | description トリガー |
| `recursive-review` | core | 基準照合レビュー | description トリガー |
| `recursive-writing` | core | 基準照合執筆 | description トリガー |
| `assessment-first` | lab | レビュー指摘・提案への実行前評価 | 明示指定、または AI 判断（宣言必須） |
| `route-pm-model` | lab | PM作業の候補route・安全停止・実績記録 | 明示指定、または AI 判断（宣言必須） |
| `lateral-sweep` | lab | 失敗クラスの横断走査と後続Issue提案 | 明示指定、または AI 判断（宣言必須） |
| `plan-gate` | lab | 実行境界を越える計画の可読性ゲート（最弱読者復唱） | 明示指定、または AI 判断（宣言必須） |
| `reframe-question` | lab | 依頼の前提検証と問いの再定義 | 明示指定、または AI 判断（宣言必須） |
| `stall-rescue` | lab | 停滞案件の安全な診断と最小再開手順（同種失敗2回以上など） | 明示指定、または AI 判断（宣言必須） |

### Archive済みSkill（`.agents/skills-archive/`）

現時点で Archive 済みの Skill はない。Archive へ移した Skill は本表へ移し、`.agents/skills/` の発動候補から外す（規範は [AGENTS.md](AGENTS.md)）。

### 導入予定・候補Skill（未導入。Issue 完了後に `.agents/skills/` へ追加）

| Skill（ディレクトリ名） | 状態 | ティア（予定） | 主責務 | 発動（予定） | 導入Issue |
|---|---|---|---|---|---|
| ChatGPTアダプタ6本 | 未導入 | 常設移送外 | ChatGPT Projects 向け写し | 手動貼付のみ | 常設移送対象外 |

**発動優先順位**（重複・曖昧時。詳細は [AGENTS.md](AGENTS.md)）:

1. 人間またはIssueの明示指定（Skill名・工程名）
2. core Skill の description 一致
3. lab Skill の AI 判断発動（宣言・実績記録必須。同一対象では core の補助のみ）
4. 複数 core が候補のときは [AGENTS.md](AGENTS.md) の標準フロー（仕様化→PM→実装→レビュー）に沿い、最上流の工程Skillを優先する

Archive 済み Skill は上記優先順位の対象外とし、通常業務では提案・実行しない。

**責務境界（重複時の原則）**:

- 仕様化・Issue起票: ChatGPT（ロール）＋ `pm-review`（Skill）
- 実装前設計: `design-check`（core）。lab の分析系Skillは補助としてのみ重ねられる
- コードレビュー: `recursive-review`（core）
- 横断走査・還流: `lateral-sweep`（lab）と `knowledge-reflux`（core）
- 停滞案件の立て直し: `stall-rescue`（lab）。通常デバッグ・`pm-review` を代替しない


## 既知の負債

- **ファイルの参照と設定への反映は別**: [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) はプロジェクトルートから作業ディレクトリまで、各階層で `AGENTS.override.md` を `AGENTS.md` より優先して探索する（プロジェクト文書は合計で既定32 KiB）。[ChatGPT](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) が必要に応じて参照できるのは、対応する利用環境でGitHub接続に許可された範囲。実環境で全文が読み込まれたとは限らない。
  [ChatGPT用](docs/harness/roles/chatgpt.md)・[Codex用](docs/harness/roles/codex.md) の貼付元2件は正本、ツール側はその写し。貼付は [ルートの承認規則](AGENTS.md) に従い、対象・revision・実行者を固定し、別途 `settings_apply` の承認後に行い、独立確認と読み戻しを行う。
  **旧手順に注意**: 対象外の [setup.md](docs/harness/setup.md) には「自動で読めない」という旧説明と旧貼付手順が残る。旧手順を参照する場合も [ルートAGENTS.mdの現行規則](AGENTS.md) を優先する。設定反映の確認が必要かは「オーナーへ確認する操作（正本）」に従い、`settings_apply` は別 scope である。[PR #132](https://github.com/kikujizo/ai-harness/pull/132) が同ファイルを変更対象に含むことは、この不整合が解消済み、または今後解消されることの根拠にはならない。
- **Skill一覧の同期**: README の表は計画・境界の人間向け索引（現存と導入予定を分離）。実在Skillは `.agents/skills/` を正とし、追加・削除後は表と setup の実在確認手順で整合を取る。
