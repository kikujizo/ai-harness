# Decision Log

抜本変更・高リスク変更・方針転換の記録。形式は `docs/templates.md` の「Decision Log」に従う。

---

# Decision: PR #151 順序逸脱の是正と high-risk scope=merge readback-before-effect 契約（Issue #169）

Date: 2026-09-10
Status: Accepted
Related Issues: #169, #147
Related PRs: #151

## 決定事項

1. 高リスク `scope=merge` では、人間の直接 approve 観測だけでは merge 実行条件を満たさない。canonical proposal に紐づく active `HUMAN_APPROVAL_RECORD: v2` を merge 前に GitHub から readback し、必須field＋復唱確認の完全一致を検証した場合だけ merge を許可する（`AGENTS.md` / `docs/harness/roles/chatgpt.md` / `docs/templates.md` へ同期）。
2. PR #151（https://github.com/kikujizo/ai-harness/pull/151）の成果物は維持し、revert しない。
3. Issue #147（https://github.com/kikujizo/ai-harness/issues/147）は本是正完了まで close しない。

## 背景・課題

PR #151（https://github.com/kikujizo/ai-harness/pull/151）はカテゴリ③ `risk=high` の `scope=merge` 案件である。
2026-09-10T01:33:24Z に canonical merge proposal（https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611320167）が投稿された後、
2026-09-10T01:36:15Z に merge が実行された。merge 前の active v2 record は canonical proposal を指しておらず
（https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611220058 は `proposal_url` が `HIGH_RISK_TECH_GATE` を指す）、
readback 証跡も存在しない。merge 後の逸脱記録（https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611344146）と
事後 attestation（https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611345561）は merge より後に投稿された。

Issue #169（https://github.com/kikujizo/ai-harness/issues/169）で、record-before-effect + readback-before-effect の
fail-closed 契約を正本へ追記する。

## 採用する方針

- `scope=merge` 発効点は write → readback → validate → merge の順序を省略しない（同一AI連続実行でも同様）
- record 投稿API success を readback の代替にしない
- merge 後の record / 事後 attestation を事前承認として遡及利用しない
- PR #151 の merge 成果物は維持（HEAD 取り違えではなく、契約逸脱の是正はドキュメント追記で行う）
- Issue #147 は本是正完了まで open を維持

## 採用しない方針 / 却下した代替案

- **事後 attestation を遡及承認扱いする**: 監査時系列を破壊するため却下
- **PR #151 を自動 revert する**: 成果物の HEAD 取り違えではなく、PM も revert 不要と判定したため却下
- **人間 approve 観測のみで merge 許可を継続する**: record-before-effect + readback-before-effect を満たさず fail-closed を破るため却下

## 判断理由

- PR #151 は canonical proposal 投稿後に merge されたが、当該 proposal に紐づく merge 前 v2 record と readback 証跡が一次資料上確認できない
- 事後 record は `merged_at < approval_record.created_at` で事前ゲートに使えない
- 同型逸脱の再発防止には正本契約の明示と限定監査の記録が必要
- revert は契約逸脱の是正手段ではなく、成果物維持＋契約追記が PM 判断

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

- 本 Decision の差分は `AGENTS.md` / `docs/harness/roles/chatgpt.md` / `docs/templates.md` / `docs/decisions.md` の追記のみ（カテゴリ③該当）
- 本エントリは merge / settings_apply / execution の承認を意味しない
- 過去 incident の自動 revert は行わない（不可逆操作の追加を避ける）

## 影響範囲

- 正本4ファイル（`AGENTS.md` / `docs/harness/roles/chatgpt.md` / `docs/templates.md` / `docs/decisions.md`）
- 高リスク `scope=merge` の全後続案件（readback 必須）
- PR #151 成果物（維持、revert なし）
- Issue #147（close 保留）

## 取り消し手順

- 本 Decision を採用した PR を `git revert` し、本エントリを `Superseded` とする
- PR #151 の merge 自体を取り消す場合は別 Checkpoint とし、PM の明示判断と高リスクゲートを新規に成立させる（本 Decision では revert しない）

## 見直す条件

- GitHub readback の機械検証手段が別 Checkpoint で導入されたとき
- `HUMAN_APPROVAL_RECORD: v2` の field 定義が変更されたとき
- 限定監査で新たな incident が確認されたとき

## 次アクション

- [ ] 本 Decision 同期 PR のレビュー・高リスクゲート成立
- [ ] Issue #147 の残是正項目の完了確認後に close 判断
- [ ] 後続 high-risk `scope=merge` 案件で readback 4field 付き監査を実施

### 限定監査（起点 commit 08c6c7fb 以降・high-risk scope=merge）

起点commit: https://github.com/kikujizo/ai-harness/commit/08c6c7fb0a42b637bceea9edbe0aeb0b8e2816fc（2026-08-10T06:46:58Z、PR #135 merge 自身を含む）
検索条件: 起点以降に merged された PR を `gh pr list --state merged` で全件 account する（path で候補から落とさない）。
high-risk かどうかはルート `AGENTS.md`「リスク分類（正本）」および同ファイル「自動マージ条件」G1 に従う。
path 列挙は非網羅的な例示/補助フィルタに限定し、path に一致しないことだけを理由に対象外にしない。
`risk=high`・`APPROVAL_SCOPE: merge`・`HUMAN_APPROVAL_RECORD: v2` の一次資料で high-risk `scope=merge` 発効点を判定する。
対象外にする場合は一次資料から `risk=normal` または high-risk `scope=merge` 不成立を説明し、下記「対象外」節に理由と URL を残す。証跡不足を `pass` にしない。

監査対象: 8件（pass 0 / incident 2 / unknown 6）。対象外: 6件（#143 / #155 / #157 / #163 / #167 / #168）。

再照合（2026-09-10、ルート AGENTS.md「リスク分類/G1」正本、path非フィルタ）: 起点以降 merged PR は14件で追加漏れ・欠落なし。
high-risk かつ `scope=merge` 発効点が一次資料で成立した8件を監査対象とし、件数・verdict に変化なし
（pass 0 / incident 2 = #152・#151 / unknown 6）。対象外6件は path非該当を理由にせず、一次資料で
`risk=normal` または high-risk `scope=merge` 不成立を説明して維持する。証跡不足を pass にしていない。

| PR | canonical_proposal_created_at | canonical_proposal_url | human_approval_source | v2_approval_record | readback 4field | merge_created_at | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #135 | 2026-08-10T06:20:16Z | https://github.com/kikujizo/ai-harness/pull/135#issuecomment-5236600504 | なし | https://github.com/kikujizo/ai-harness/pull/135#issuecomment-5236713503 (2026-08-10T06:34:00Z, merge前, proposal一致) | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし（叙述read-back: https://github.com/kikujizo/ai-harness/pull/135#issuecomment-5236717105 2026-08-10T06:34:28Z） | 2026-08-10T06:46:58Z | unknown |
| #136 | 2026-08-12T00:54:10Z | https://github.com/kikujizo/ai-harness/pull/136#issuecomment-5260798749 | なし | https://github.com/kikujizo/ai-harness/pull/136#issuecomment-5260821625 (2026-08-12T00:57:53Z, merge前, proposal一致) | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-08-12T01:02:06Z | unknown |
| #141 | なし | なし | なし | なし（PR issue comments 0件、`gh api issues/141/comments`） | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-08-18T03:06:38Z | unknown |
| #142 | 2026-08-18T04:52:05Z | https://github.com/kikujizo/ai-harness/pull/142#issuecomment-5323767815 | なし | https://github.com/kikujizo/ai-harness/pull/142#issuecomment-5323851137 (2026-08-18T05:04:40Z, merge前13秒, proposal一致) | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-08-18T05:04:53Z | unknown |
| #152 | 2026-08-20T06:25:34Z | https://github.com/kikujizo/ai-harness/pull/152#issuecomment-5352234224 | なし | https://github.com/kikujizo/ai-harness/pull/152#issuecomment-5352353466 (2026-08-20T06:40:24Z, **merge後**, proposal一致) | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-08-20T06:40:12Z | incident |
| #161 | 2026-09-07T07:41:40Z | https://github.com/kikujizo/ai-harness/pull/161#issuecomment-5567057714 | なし | scope=merge の v2 record なし（implementation_start record 参照のみ） | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-09-07T07:45:03Z | unknown |
| #165 | 2026-09-08T06:40:27Z | https://github.com/kikujizo/ai-harness/pull/165#issuecomment-5580475298 | なし | https://github.com/kikujizo/ai-harness/pull/165#issuecomment-5580688673 (2026-09-08T06:58:31Z, merge前, proposal一致) | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-09-08T06:58:54Z | unknown |
| #151 | 2026-09-10T01:33:24Z | https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611320167 | なし | merge前 v2 は proposal 不一致（https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611220058 → TECH_GATE URL）。merge後 record: https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611344146 / https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611345561 | readback_evidence_url=なし / readback_at=なし / head_at_readback=なし / field_match=なし | 2026-09-10T01:36:15Z | incident |

#### 対象外（全14件を account したうえで、一次資料により risk=normal または high-risk scope=merge 不成立）

| PR | 理由 | 一次資料 |
| --- | --- | --- |
| #143 | PR本文が通常リスク（chatgpt.md 1ファイル、revert相当で復帰可能）と自己申告。G1の観測対象（secret/課金/CI/`AGENTS.md`/`CLAUDE.md`/`.agents/`/`.claude/`/`.codex`/schema/新規依存/hooks）に該当すると一次資料から説明できない。`APPROVAL_SCOPE: merge` 不成立。path非該当だけを理由にしない | https://github.com/kikujizo/ai-harness/pull/143 （PR本文「通常リスク」） / https://github.com/kikujizo/ai-harness/pull/143/files |
| #168 | PR本文が `risk=normal`、`HIGH_RISK_TECH_GATE: 不要`。変更は導入・運用参照面4ファイル。G1観測対象の正本資産変更なし。`APPROVAL_SCOPE: merge` 不成立 | https://github.com/kikujizo/ai-harness/pull/168 （PR本文） / https://github.com/kikujizo/ai-harness/pull/168/files |
| #155 | PR本文: Codex判定 `risk=normal`、親PR #152 の merge 承認ではない。変更は `docs/decisions.md` のみ。包括規則は Decision Log 書き込みを high-risk 例示するが、本監査は high-risk かつ `scope=merge` 発効点成立に限定。本PRは `APPROVAL_SCOPE: merge` 不成立 | https://github.com/kikujizo/ai-harness/pull/155 （PR本文） / https://github.com/kikujizo/ai-harness/pull/155/files |
| #157 | PR本文: 不可逆4カテゴリ①②③④なし、本記録は PR #151 の merge 承認ではない。`APPROVAL_SCOPE: merge` 不成立。path非該当だけで除外しない | https://github.com/kikujizo/ai-harness/pull/157 （PR本文） / https://github.com/kikujizo/ai-harness/pull/157/files |
| #163 | PR本文: `risk=normal`、親PR #161 の merge 承認ではない。`APPROVAL_SCOPE: merge` 不成立 | https://github.com/kikujizo/ai-harness/pull/163 （PR本文） / https://github.com/kikujizo/ai-harness/pull/163/files |
| #167 | PR本文: 通常リスク、新しい merge/settings_apply/execution 承認ではない。`APPROVAL_SCOPE: merge` 不成立 | https://github.com/kikujizo/ai-harness/pull/167 （PR本文） / https://github.com/kikujizo/ai-harness/pull/167/files |

各 PR 詳細（一次資料）:

**PR #135**（起点 merge 自身）— G1: `AGENTS.md` 変更。HIGH_RISK_TECH_GATE 系: https://github.com/kikujizo/ai-harness/pull/135 。
merge 前 v2（06:34:00Z）と叙述 read-back（06:34:28Z）は merge（06:46:58Z）より前だが、
readback 4field（`readback_evidence_url` / `readback_at` / `head_at_readback` / `field_match=passed`）が
一次資料コメント本文に機械的に揃わない → `unknown`（`incident` ではない）。

**PR #136** — HIGH_RISK_TECH_GATE: https://github.com/kikujizo/ai-harness/pull/136#issuecomment-5238418730 。
merge 前 v2 は canonical proposal と一致するが、approval record readback 4field なし → `unknown`。

**PR #141** — G1: `.agents/skills/**` 削除 + `AGENTS.md` 変更（カテゴリ③）。PR issue comments 0件
（`gh api repos/kikujizo/ai-harness/issues/141/comments` → `[]`）。canonical proposal / v2 / readback 証跡を
特定不能 → `unknown`（`pass` 禁止）。

**PR #142** — G1: `AGENTS.md` 変更。HIGH_RISK_TECH_GATE: https://github.com/kikujizo/ai-harness/pull/142#issuecomment-5323637202 。
v2（05:04:40Z）は merge（05:04:53Z）13秒前・proposal 一致。readback 4field なし → `unknown`
（merge 前 record のため `incident` ではない）。

**PR #152** — HIGH_RISK_TECH_GATE: https://github.com/kikujizo/ai-harness/pull/152#issuecomment-5339855020 。
v2 record が merge 12秒後（06:40:24Z > 06:40:12Z）→ `incident`（事後 record）。

**PR #161** — HIGH_RISK_TECH_GATE 参照: https://github.com/kikujizo/ai-harness/pull/161#issuecomment-5406168900 。
canonical merge proposal は v2 record を含まず、scope=merge の active v2 なし → `unknown`（`approval_record_missing` 相当）。

**PR #165** — HIGH_RISK_TECH_GATE: https://github.com/kikujizo/ai-harness/pull/165#issuecomment-5580302520（HEAD readback は技術レビュー用。
approval record readback 4field ではない）。merge 前 v2 あり、readback 4field なし → `unknown`。

**PR #151** — HIGH_RISK_TECH_GATE: https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611159808 。
canonical merge proposal 後に merge。merge 前 v2 は proposal 不一致。merge 後逸脱記録: https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611344146 。
事後 attestation: https://github.com/kikujizo/ai-harness/pull/151#issuecomment-5611345561 。→ `incident`。

# Decision: PR #161 の高リスク集合SSOT判断（各入口の独自定義禁止・ルート AGENTS.md「リスク分類」へ委譲）

Date: 2026-08-25
Status: Accepted
Related Issues: #162, #158
Related PRs: #161

## 決定事項

Issue #158（https://github.com/kikujizo/ai-harness/issues/158）/ PR #161（https://github.com/kikujizo/ai-harness/pull/161）で採択された「高リスク集合を各入口で独自定義せず、ルート AGENTS.md『リスク分類』へ委譲する」判断を正本として記録する。

1. 高リスク集合の定義の正本はルート AGENTS.md「リスク分類」とする。
2. `CLAUDE.md` / `.agents/skills/pm-review/SKILL.md` / `.agents/skills/design-check/SKILL.md` / `.agents/skills/recursive-review/SKILL.md` は高リスク集合を閉じて独自定義せず、正本の集合を参照する。
3. 現行mainでは正本の結果として不可逆4カテゴリがhighであり、本判断単体では集合を増減しない。
4. Issue #147（https://github.com/kikujizo/ai-harness/issues/147）/ PR #151（https://github.com/kikujizo/ai-harness/pull/151）の包括規則は本判断で先取りしない。
5. `implementation_start` と発効点（merge / settings_apply / execution）の承認分離、承認record非流用、独立レビュー・CI・`HIGH_RISK_TECH_GATE`非代替は維持する。

Status: Accepted は「設計判断が Issue #158 / PR #161 で既に採択されている」記録であり、PR #161 の merge 承認ではない。merge / settings_apply / execution の承認を意味しない。

Issue #162（https://github.com/kikujizo/ai-harness/issues/162）成立後に main が更新されたら、PR #161 は新mainへ rebase/update する。PR #161 の旧HEAD `8d252a47147d0e9cfacd7328b5d38c82490aa749` のレビュー・CI・技術ゲートを新HEADへ流用しない。新HEADで manifest・CI・ChatGPT要件レビュー・Codex独立技術レビュー・`HIGH_RISK_TECH_GATE` を再成立させる。その後にのみ、固定HEAD `scope=merge` の人間 approve/deny へ進む。

## 背景・課題

PR #161 は `CLAUDE.md` と `.agents/skills/**` の実効AIルールを変更するカテゴリ③ `risk=high` 案件である。現行mainの `AGENTS.md` は、カテゴリ③について独立レビュー・`HIGH_RISK_TECH_GATE`・発効点承認・Decision Log記録を別途必須としている。

PR #161 の固定HEADでは、必要な非人間ゲートが成立済みである一方、Decision Logは未成立である。既存の同型運用では、Issue #156（https://github.com/kikujizo/ai-harness/issues/156）が PR #151（https://github.com/kikujizo/ai-harness/pull/151）の Decision Log を親PRへ後付けせず別Checkpointで先行成立させた。本件も同じ境界を採用する。

## 採用する方針

- 高リスク集合はルート `AGENTS.md`「リスク分類」を唯一の正本として参照する。
- 4入口は集合の内容を複製せず、正本参照だけを持つ。
- 現行正本の判定結果と承認段階を変えない。
- 将来正本が変更された場合、同じ4入口の集合列挙を再修正せず追従できる構造にする。
- 本エントリは PR #161 の merge / settings_apply / execution 承認を意味しない。
- PR #161 現行HEADで成立したレビュー・CI・技術ゲートを、本 Decision Log 成立後の新mainへ自動流用しない。
- 本Checkpointの差分は `docs/decisions.md` 追記のみ。

## 採用しない方針 / 却下した代替案

- **4入口それぞれに「不可逆4カテゴリだけがhigh」と列挙し続ける**: 正本変更時にドリフトし、入口ごとに判定結果が分裂するため却下。
- **PR #151（https://github.com/kikujizo/ai-harness/pull/151）の包括規則をPR #161で先取りする**: Issue #158（https://github.com/kikujizo/ai-harness/issues/158）の前提同期scopeを超え、現行mainの判定結果を変えるため却下。
- **`docs/decisions.md` をPR #161へ追加して5ファイルscopeへ拡張する**: Issue #158 の固定4ファイルscopeを変更し、現行HEADのmanifest・CI・要件レビュー・技術レビュー・技術ゲート証跡を失効させるため却下。
- **Decision LogをGitHubコメントだけで代替する**: 現行テンプレートの既定正本が `docs/decisions.md` であり、同型のIssue #156（https://github.com/kikujizo/ai-harness/issues/156）でもmain上のDecision Logを必須としているため却下。

## 判断理由

- 親PR #161 はカテゴリ③ high。Decision Log が main に無いと現行 AGENTS.md の必須を満たせない。
- Issue #156 と同じ境界（親PRへ後付けしない）を採用する。
- 4入口への集合列挙は正本変更時にドリフトし、入口ごとに判定結果が分裂する。
- 包括規則の先取りは Issue #158 の前提同期scopeを超え、現行mainの判定結果を変える。
- merge承認と設計判断の記録を分離することで、Decision Log 追記を merge 承認と誤読する事故を防ぐ。

## リスク（不可逆4カテゴリの該当有無）

- 記録対象の PR #161 自体はカテゴリ③ `risk=high` のまま。本記録を親PRの merge 承認や親PRリスクの再分類に使わない。本Checkpointの `risk=normal` を親PR #161 へ流用しない。
- 本Checkpointの差分は `docs/decisions.md` 追記のみ。Issue #162 自己申告は現行mainの不可逆4カテゴリ基準で①②③④なし。
- 本エントリで `HIGH_RISK_TECH_GATE: passed` と書かない。
- PR #151 の未発効な包括規則を本Checkpointへ先取り適用しない。

## 影響範囲

- `docs/decisions.md` のみ（本Issue #162 の実装scope）
- 後続: 本PRが main 成立した後の PR #161 再判定（別scope）
- 変更しない: PR #161 ソース（`CLAUDE.md` / `.agents/skills/pm-review/SKILL.md` / `.agents/skills/design-check/SKILL.md` / `.agents/skills/recursive-review/SKILL.md`）、`AGENTS.md`、Issue #158 / #162 本文、PR #161 の HEAD・PR本文

## 取り消し手順

- 本Checkpointの実装PRを `git revert` し、本Decision Logエントリを `Superseded` とする。
- これはPR #161の4ファイル実装を自動的に取り消すものではない。
- PR #161の設計判断自体を撤回する場合は別Checkpointとし、必要なゲートを新規に成立させる。PR #161が既にmerge済みの場合に設計判断そのものを撤回するなら、PR #161側の4ファイルを戻す別Checkpointを作成し、必要な高リスクゲートを新規に成立させる。

## 見直す条件

- Issue #158 の5点のいずれかが再仕様化されたとき
- PR #161 の HEAD / base / main が変わり、記録対象と実装が食い違ったとき
- 本scopeが `docs/decisions.md` 以外へ広がりそうなとき（広げず Codex技術PMへ戻す）

## 次アクション

- [ ] 本PRが main へ入った後、PR #161 を新mainへ rebase/update する（本PRではやらない）
- [ ] 新HEADで manifest・CI・ChatGPT要件レビュー・Codex独立技術レビュー・`HIGH_RISK_TECH_GATE` を再成立させる
- [ ] 旧固定HEAD `8d252a47147d0e9cfacd7328b5d38c82490aa749` のレビュー・CI・技術ゲート証跡を新HEADへ流用しない
- [ ] その後にのみ、固定HEAD `scope=merge` の人間 approve/deny へ進む
- [ ] merge / settings_apply / execution は別scopeの人間承認

# Decision: PR #151 の5設計判断（G1サプライチェーン境界・不可逆包括規則・implementation_start subject SHA-256・HUMAN_APPROVAL_RECORD v2復唱・AGENTS/CLAUDE優先順位）

Date: 2026-08-24
Status: Accepted
Related Issues: #156, #147
Related PRs: #151

## 決定事項

Issue #147（https://github.com/kikujizo/ai-harness/issues/147）/ PR #151（https://github.com/kikujizo/ai-harness/pull/151）で採択された5つの設計判断を正本として記録する。

1. **G1サプライチェーン境界**
   - 「通常リスク」の「定常的な依存更新」を「既存依存のバージョン更新（lifecycle script・インストールフックに変更がないもの）」に限定する
   - 新規依存追加、lifecycle script（postinstall等）、git hooks（`.husky/`等）変更は通常リスク自動レーン対象外
   - 判定対象はリポジトリ管理下の `package.json`・lockfile・`.husky/` 等。依存パッケージ内部のlifecycle script精査はG1対象外
   - 固定文意: 「判定対象はリポジトリ管理下のscript/hookに限定する。既存依存の更新において、lifecycle scriptの変更有無が確認できない場合（lockfile形式が対応外等）は、通常リスクへ通さず発効点の gate=human_approval へ倒す（fail-closed）。」

2. **不可逆操作の包括規則**
   - 高リスク定義を不可逆4カテゴリだけの閉じたリストから、「不可逆4カテゴリ、および包括規則」へ変更する
   - 包括規則: 1〜4に明示該当しなくても「一度実行されたら副作用を完全には戻せない」操作（例: private→public、force push、外部への不可逆公開、後続AIが真実として参照する正本資産（Decision Log・Vault memory等）への書き込み）は risk=high。判定不能も high
   - カテゴリ数は4のまま。包括規則はもう一つの軸
   - 同期対象は AGENTS.md / docs/harness/roles/chatgpt.md / docs/harness/roles/codex.md / docs/templates.md の「high-riskを定義・判定・承認・merge・自己申告する文脈」。分類名「不可逆4カテゴリ」は残してよいが、high-risk全体を4カテゴリだけに限定して読める文面は残さない
   - 本Checkpointではこれらのファイルを変更しない（記録のみ）

3. **`implementation_start` subject の body SHA-256 固定**
   - `implementation_start`: `subject=issue:#<N>@sha256:<hexdigest先頭12桁>`
   - GitHub REST API の Issue `body` を UTF-8 バイト列としてそのまま（改行正規化・trimなし）SHA-256し、hexdigest先頭12桁
   - body取得失敗またはhash不能は `approval_record_invalid`
   - 承認後のIssue本文変更でhashが変われば旧recordは `approval_record_mismatch`。コメント追加ではbodyが変わらないためhashは不変

4. **`HUMAN_APPROVAL_RECORD: v2` の復唱確認・全field一致**
   - record投稿と同一GitHubコメント内、record本体の直前行に復唱確認を置く
   - 常時: subject / scope / decision / proposal_url
   - 条件付き: proposed_route（noneでない場合） / executor（scope=execution|settings_apply）
   - 復唱値とrecord本体が完全一致しなければ無効。人間の再返信は必須にしない
   - 復唱なし → `approval_record_no_confirmation_shown` / 不一致 → `approval_record_confirmation_mismatch`

5. **AGENTS.md / CLAUDE.md の優先順位明記とオフライン適用**
   - 指示の優先順位第2位: AGENTS.md と CLAUDE.md は同格の実効ルール。直接矛盾する場合は AGENTS.md を優先。CLAUDE.md は各AIツール固有の詳細であり AGENTS.md と整合させることが前提
   - chatgpt.md 単体でもオフラインで包括規則を判定できるよう、高リスク定義へ要旨を持たせる（定義の正本はルート AGENTS.md「リスク分類」）

Status=Accepted は「5つの設計判断が Issue #147 / PR #151 で既に採択されている」記録であり、PR #151 の merge 承認、settings_apply、execution を意味しない。

## 背景・課題

Issue #147（https://github.com/kikujizo/ai-harness/issues/147）は、G1サプライチェーン境界・不可逆操作の包括規則・`implementation_start` subject の body SHA-256 固定・`HUMAN_APPROVAL_RECORD: v2` 復唱確認・AGENTS.md / CLAUDE.md 優先順位の5項目を含む縦切りCheckpointである。PR #151（https://github.com/kikujizo/ai-harness/pull/151）で `AGENTS.md` / `docs/harness/roles/chatgpt.md` / `docs/harness/roles/codex.md` / `docs/templates.md` への反映が実装済みである。

PR #151 はカテゴリ③ `risk=high` のままである。現行 main の AGENTS.md はカテゴリ③必須の Decision Log を要求するが、`docs/decisions.md` に PR #151 の5設計判断が記録されていない。Issue #156（https://github.com/kikujizo/ai-harness/issues/156）は、PR #152 / Issue #154 と同じ境界（親PRへ後付けしない）で Decision Log を別Checkpointとして先行成立させる経路である。

## 採用する方針

- 上記5点を `docs/decisions.md` の正本 Decision Log として記録する
- 本エントリは PR #151 の merge 承認、settings_apply、execution を意味しない
- PR #151 現行HEADで成立したレビュー・CI・技術ゲートを、本 Decision Log 成立後の新mainへ自動流用しない
- 本Checkpointの差分は `docs/decisions.md` 追記のみ
- PR #152 / Issue #154 と同じ境界（親PRへ後付けしない）を採用する

## 採用しない方針 / 却下した代替案

- **Decision Log を省略して PR #151 の merge 承認へ進む**: カテゴリ③の現行 AGENTS.md が Decision Log を別途必須としているため却下
- **`docs/decisions.md` を PR #151 へ追加して5ファイルscopeへ拡張する**: Issue #147 の固定4ファイルscopeを変更し、現行HEADの manifest・CI・レビュー・技術ゲート証跡を失効させるため却下
- **PR #152 用 Decision Log を PR #151 へ流用する**: 記録対象の Issue・PR・設計判断が異なるため却下

## 判断理由

- 親PR #151 はカテゴリ③ high。Decision Log が main に無いと現行 AGENTS.md の必須を満たせない
- PR #152 / Issue #154 と同じ境界（親PRへ後付けしない）を採用する
- merge承認と設計判断の記録を分離することで、Decision Log 追記を merge 承認と誤読する事故を防ぐ

## リスク（不可逆4カテゴリの該当有無）

- 記録対象の PR #151 自体はカテゴリ③ `risk=high` のまま。本記録を親PRの merge 承認や親PRリスクの再分類に使わない
- 本Checkpointの差分は `docs/decisions.md` 追記のみ。Issue #156 自己申告は現行mainの不可逆4カテゴリ基準で①②③④なし
- 本エントリで `HIGH_RISK_TECH_GATE: passed` と書かない

## 影響範囲

- `docs/decisions.md` のみ（本Issue #156の実装scope）
- 後続: 本PRが main 成立した後の PR #151 再判定（別scope）
- 変更しない: PR #151 ソース（`AGENTS.md` / `docs/harness/roles/chatgpt.md` / `docs/harness/roles/codex.md` / `docs/templates.md`）、Issue #147 / #156 本文

## 取り消し手順

- 本Checkpointの実装PRを `git revert` し、本エントリ Status を `Superseded` にする
- これは PR #151 の4ファイル実装の取り消しではない
- 親PRの設計判断を撤回する場合は別scope（PR #151側）で行い、本エントリを Superseded にする

## 見直す条件

- Issue #147 の5項目のいずれかが再仕様化されたとき
- PR #151 の HEAD / base / main が変わり、記録対象と実装が食い違ったとき
- 本scopeが `docs/decisions.md` 以外へ広がりそうなとき（広げず Codex技術PMへ戻す）

## 次アクション

- [ ] 本PRが main へ入った後、PR #151 を新mainへ rebase/update する（本PRではやらない）
- [ ] 新HEADで manifest・CI・ChatGPT要件レビュー・独立技術レビュー・`HIGH_RISK_TECH_GATE` を再成立させる
- [ ] 旧固定HEAD証跡を流用しない
- [ ] その後の merge / settings_apply / execution は別scopeの人間承認

---

# Decision: PR #152の4つの正本変更（executor軸・revert副作用範囲・G6独立verdict引用・Codex単一技術PM）

Date: 2026-08-19
Status: Accepted
Related Issues: #144, #154
Related PRs: #152

## 決定事項

Issue #144 / PR #152 で採択された4つの設計判断を正本として記録する。

1. `executor` を実装 `route` とは別軸として定義する。`route`（`cursor|claude-code`）は実装AI選定用、`executor`（`cursor|claude-code|codex|human_local_operator`）は `scope=execution|settings_apply` の発効点で使用する別fieldとする。
2. revert可逆性を git 差分だけでなく、実行後に発生した送信・公開・migration 等の副作用まで含めて判定する。「`git revert`で完全に戻せる変更は通常リスク」に、副作用の可逆性で上書きする条件を追記する。
3. G6 merge実行者は既存の独立verdict（G2の`REVIEW_VERDICT`、G5の`PM_VERDICT`）の exact URL を引用し、自分で G1〜G6 を再判定しない。引用元の PR番号・対象HEAD SHA・紐づくIssue番号が現在のmerge対象と完全一致しない場合、G6は不成立とする。
4. Codex を、評価・リスク分類・ルーティング・独立技術レビュー・最終判断を一貫して担当する単一の技術PMとして表記統一する。「Codex PM評価」「Codex PM判断」等の表記ゆれを、同一Codexによる工程遷移として読める文体へ統一する。

Status=Accepted は「4つの設計判断が Issue #144 / PR #152 で既に採択されている」記録であり、PR #152 の merge 承認、人間approve、settings_apply、execution を意味しない。

## 背景・課題

Issue #144（https://github.com/kikujizo/ai-harness/issues/144）は、AGENTS.md 正本に対する4項目の縦切りCheckpointである。`executor`契約新設、revert可逆性の等式修正、G6独立verdict引用ルール、Codex体制記述のActor≠Gate表記統一のいずれもPM判定=可に到達し、PR #152（固定HEAD `e7223217cb353b997035b9a3f49f98302f3e8689`）で `AGENTS.md` と `docs/harness/roles/chatgpt.md` への反映が実装済みである。

PR #152 は固定HEAD `e7223217cb353b997035b9a3f49f98302f3e8689` で要件レビュー・独立技術レビュー・必須CI・`HIGH_RISK_TECH_GATE: passed`（https://github.com/kikujizo/ai-harness/pull/152#issuecomment-5339670836）まで一度成立した。しかしカテゴリ③必須の Decision Log が main の `docs/decisions.md` に無いため、Codex経路判定（https://github.com/kikujizo/ai-harness/pull/152#issuecomment-5339855020）では `DECISION_LOG_STATE: missing` / `MERGE_PROPOSAL_STATE: blocked` となり、merge-scope の canonical pending proposal は発行されない。

Decision Log を PR #152 へ後付けすると、同PRの HEAD / manifest / CI / review / tech gate の対象が変わるため、Codexは当該案を却下し、別Checkpoint（Issue #154）の別PRで先行成立させる経路を推奨した。本エントリはその記録である。

## 採用する方針

- 上記4点を `docs/decisions.md` の正本 Decision Log として記録する
- 本エントリは PR #152 の merge承認、人間approve、settings_apply、execution を意味しない
- 旧 `HIGH_RISK_TECH_GATE: passed`（PR #152 固定HEAD `e7223217cb353b997035b9a3f49f98302f3e8689` 基準）を自動流用しない
- Issue #154 自身は Codex 判定 `risk=normal`（https://github.com/kikujizo/ai-harness/issues/154#issuecomment-5339953368）。親PR #152 はカテゴリ③ `risk=high` のまま。通常リスク判定を親PRへ流用しない
- Decision Log 専用PRは PR #152 の `implementation_start` 承認・route・レビュー・`HIGH_RISK_TECH_GATE` を流用せず、独立した手続きを経る

## 採用しない方針 / 却下した代替案

- **executor契約をIssueコメント等だけに残し、実効正本へ定義しない案**: メリット / Issue本文への記載だけで迅速に合意を残せる / デメリット / AGENTS.mdだけを読むAIは拘束されず、ai-dev-workflow等の実運用契約と正本が乖離する / 却下理由 / Issue #144の起点は「正本に定義がない」こと自体であり、コメントのみでは再発を防げない
- **git diff が revert可能なら、実行後副作用を問わず通常リスクとする案**: メリット / 判定が単純で機械化しやすい / デメリット / 一度送信・公開・migrationした副作用は差分revertでは戻らず、G1リスク判定が過小評価になる / 却下理由 / Issue #144でPM判定=可となった等式修正と矛盾する
- **G6実行者自身が独立verdictを再判定する案**: メリット / merge直前に最新状態を再確認できるように見える / デメリット / G6実行者が自分に都合よくG1〜G6を書き直して即mergeする抜け道が生まれる / 却下理由 / PR #143の実運用手順（独立判定の引用merge）をルール化する方針と逆行する
- **`Codex` と `Codex PM` を別主体と誤読できる表記を維持する案**: メリット / 既存コメント・体制図との字面一致を保てる / デメリット / 2026-08-19に技術レビュー担当CodexとPM判断担当「Codex PM」を別主体と誤読する事故が実際に発生した / 却下理由 / Actor≠Gate表記統一はIssue #144の4項目目としてPM判定=可済み
- **Decision LogをPR #152へ後付けし、同PRの固定HEAD・manifest・CI・review・tech gate証拠を失効させる案**: メリット / 1PRで完結するように見える / デメリット / Issue manifestが2ファイルから3ファイルへ変わり、固定HEAD `e7223217cb353b997035b9a3f49f98302f3e8689` で成立したCI・レビュー・tech gate証跡をそのまま使えなくなる / 却下理由 / Codex経路判定（https://github.com/kikujizo/ai-harness/pull/152#issuecomment-5339855020）で明示的に却下

## 判断理由

- 4項目はIssue #144で独立して観測可能なCheckpointとして分割・PM判定=可済みであり、正本への記録だけが欠落していた
- Decision Logを別PRで先行成立させることで、PR #152の固定HEAD証跡を汚さず、成立後に最新main基準で再判定できる
- merge承認と設計判断の記録を分離することで、Decision Log追記をmerge承認と誤読する事故を防ぐ
- カテゴリ③の親PR #152と、記録追記のみのIssue #154でリスク分類を混同しない

## リスク（不可逆4カテゴリの該当有無）

- 記録対象の PR #152 自体はカテゴリ③の `risk=high`（`AGENTS.md` 実効ルール正本および `docs/harness/roles/chatgpt.md` の書き換え）
- Issue #154 の Decision Log 追記自体は Codex 判定上 `risk=normal`（既存運用ルール・AI設定・CI/CD・権限・secret・データを変更せず、可逆な記録追記）
- 本 Decision Log は PR #152 の merge承認 / 人間approve / settings_apply / execution を意味しない

## 影響範囲

- `docs/decisions.md` のみ（本Issue #154の実装scope）
- 後続: 本PRが main 成立した後の PR #152 再判定（別scope）
- 変更しない: PR #152 ソース（`AGENTS.md` / `docs/harness/roles/chatgpt.md`）、AGENTS.md、role文書、Issue #144 本文

## 取り消し手順

- PR #152 の正本変更を撤回する場合: 対象変更を revert し、本 Decision Log の Status を `Superseded` とする
- 本 Decision Log 追記だけを撤回する場合: 本Issueの実装PRを `git revert`
- PR #152 の HEAD または main 基準が変わった場合、旧固定HEAD証拠を自動流用せず再評価する

## 見直す条件

- PR #152 の HEAD または base/main が変わったとき
- 4つの設計判断のいずれかが再仕様化されたとき
- Issue #154 の scope が docs/decisions.md 以外へ広がりそうなとき（広がらず Codex PM へ戻す）

## 次アクション

- [ ] 本Decision LogのPRが main へ成立した後、PR #152 の最新main SHA、base、head、manifest、累積diff、CIを再取得する
- [ ] ChatGPT要件レビューとCodex独立技術レビューを最新main基準で再確認する（差分が変わっていればやり直し）
- [ ] その後に `HIGH_RISK_TECH_GATE` を新しい base/head で再判定する
- [ ] 現在の旧 `HIGH_RISK_TECH_GATE: passed` を自動流用しない
- [ ] 空の status / run 一覧を成功扱いしない
- [ ] Decision Log と全非人間ゲート成立後にのみ、PR #152 の別scopeの merge pending proposal へ進む

---

# Decision: 高リスク承認状態とPM_VERDICT遷移の正本化（Issue #134）

Date: 2026-08-10
Status: Accepted
Related Issues: #134, #133, #54

## 決定事項

高リスク時の承認状態を `APPROVAL_SCOPE` / `APPROVAL_STATE` / `PROPOSED_ROUTE` / `APPROVAL_RECORD` /
`HUMAN_APPROVAL_RECORD: v2` で正本化し、実装開始承認（`implementation_start`）と発効点承認
（`merge` / `settings_apply` / `execution`）を分離する。`gate=human_approval` は `pending` 専用とし、
人間approve後のみ正式 `route` を確定する。承認の源泉とGitHub監査recordを分離し、
`approval_source=human_explicit_response` / `recorded_by` で源泉を検証する。
高リスク技術ゲートは expected-workflow-first で `CI_STATUS` を判定する。
`AGENTS.md` と `.agents/skills/pm-review/SKILL.md` を同期する。

## 背景・課題

Issue #133 のPM評価で承認scope・verdict遷移の正本化が先行Checkpointとして必要と判断され、本Issue #134を分離した。
旧契約では高リスク時にPMが `route` と `gate=human_approval` を同時付与し、実装開始の事前承認が不要と読めた。
`PROPOSED_ROUTE` 必須条件、active record一意判定、supersedes整合性、#133同期前の移行停止（#133自身の循環）、
deny後の `gate` 残存矛盾が不足していた。

PR #135独立レビュー後のPM再評価で、さらに次の2点（P1/P2）が残存した。

- **P1**: GitHub metadata（`performed_via_github_app` 等）だけでは同一userのWeb UI投稿とAPI/PAT経由を一般に証明できない。
  「人間が物理的に直接投稿したこと」を機械判定条件にする契約は過剰保証になる。
- **P2**: `workflow_runs=[]` / `statuses=[]` だけではCI未設定・未実行・取得漏れを区別できない。

## 採用する方針

- 高リスク `implementation_start`: `PROPOSED_ROUTE` → `pending` + `gate=human_approval` → 人間approve/deny →
  有効v2 record確認後に正式 `route`（`gate` なし）。approved/deniedの固定順序は
  `APPROVAL_SCOPE` → `APPROVAL_RECORD` → `APPROVAL_STATE` → `PM_VERDICT`
- 発効点承認は別scope。`implementation_start` の承認は merge/settings_apply/execution へ流用不可
- **承認源泉と監査attestation分離**: 人間の明示 `approve|deny` が源泉。GitHub recordは転記であり物理投稿の暗号学的証明ではない
- `HUMAN_APPROVAL_RECORD: v2` で subject/scope/proposal_url/proposed_route / `approval_source` / `recorded_by` を固定。
  Codex/Cursorはrecord作成禁止。源泉不明は `approval_record_provenance_unverifiable` でfail-closed
- active record判定（supersedes・一意性）でfail-closed（`approval_record_missing|invalid|mismatch|ambiguous|provenance_unverifiable`）
- deny後は `needs-info risk=high`（gate/routeなし）。同一proposalを再承認待ちに戻さず新proposal必須
- **v1移行例外**: PR #135 implementation_start のみ
  `https://github.com/kikujizo/ai-harness/issues/134#issuecomment-5235497751` を有効維持。新規はv2
- **expected-workflow-first CI**: base SHAから自動PR workflow期待集合を先に確定し、workflowごとに固定HEAD runを照合。
  `CI_STATUS: passed|failed|pending|missing|unknown|not-applicable`。`failed|pending|missing|unknown` は
  `HIGH_RISK_TECH_GATE: blocked`
- 通常リスクは従来どおり即route確定（変更なし）
- Issue #133 を必須同期Checkpointとし、#133だけbootstrap例外で新契約を先行適用
- カテゴリ③の該当条件は不変。旧「事前承認なしで実装できる」運用補足のみ `implementation_start` 契約へ置換

## 採用しない方針 / 却下した代替案

- **GitHub metadataだけで人間の物理的UI投稿を証明する要件**: P1により過剰保証のため却下
- **`statuses=[]` / `workflow_runs=[]` 単独からCI未設定を推定する判定**: P2により区別不能のため却下
- **旧契約で #133 のrouteを人間approve前に確定する案**: #133の責務分離（承認契約の同期）と逆行し、
  bootstrap目的（#133をblockedにしない）を満たさないため却下
- **#134 mergeだけで全面適用とみなす案**: `CLAUDE.md` / `.cursor/rules/` / `docs/harness/roles/*.md` の
  同期が未完了のため却下（#133で同期）
- **verdict parser / CI / state machine の同時実装**: 文書契約先行。機械実装は別Checkpoint
- **実装AIによる `HIGH_RISK_TECH_GATE: passed` 自己最終確定**: 技術ゲート最終判定はCodex PM等の別主体

## 判断理由

- 実装開始approveと発効点approveを分離することで、「誰に実装を任せる提案を承認したか」と
  「merge等を承認したか」を別記録にでき、古い・重複・別proposalの承認流用を防げる
- `gate=human_approval` を `pending` 専用にすることで、deny後やapprove後の状態矛盾を解消
- 承認源泉と監査recordの分離により、GitHub経路の曖昧さを過剰保証せず、AI自己承認をfail-closedできる
- expected-workflow-firstにより、空配列からの誤判定（CI green扱い）を防げる
- active record + supersedes 方式により、追記型監査を維持しつつ訂正・撤回を可能にする
- #133 bootstrap例外により、#133同期完了までの移行停止と#133自身の実装開始を両立

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（`AGENTS.md` と `.agents/skills/pm-review/SKILL.md` の権限・パイプライン契約変更）。
高リスクのため本Issue自身も人間approve前に実装routeを確定しない。

## 影響範囲

- `AGENTS.md`（承認節・verdict節・承認補助行・高リスク技術ゲート）
- `.agents/skills/pm-review/SKILL.md`（手順5ルーティング・v2検証・expected-workflow-first）
- 本 Decision Log
- 後続必須Checkpoint: Issue #133（`CLAUDE.md` / `.cursor/rules/` / `docs/harness/roles/*.md` 同期）

## 取り消し手順

1. 本Issueの実装PRを `git revert`
2. `AGENTS.md` / `pm-review` を旧verdict契約へ戻す
3. 本 Decision Log エントリの Status を `Superseded` に更新
4. #133が同期済みなら、正本revert後に#133由来同期差分も戻す
5. 誤承認で外部操作が発生済みなら別Issueで影響調査

## 見直す条件

- Issue #133 がmerge/完了し同期完了記録が確認できた時点で、通常の高リスク案件へ全面適用を開始
- #133が中止・変更された場合は全面適用へ進まず、Codex PMへ戻す
- 将来、暗号学的human-origin証明や機械parserが必要になった場合は本契約を入力仕様として別Checkpointで実装
- PR #135のv1移行例外recordは新proposal/発効点へ流用しない

## 次アクション

- [ ] Issue #133 で `CLAUDE.md` / `.cursor/rules/` / `docs/harness/roles/*.md` を同期
- [ ] #133完了後、#134契約の全面適用開始を記録

---

# Decision: GitHub作業Skillの責務境界とCodex PM非実装停止条件

Date: 2026-07-19
Status: Accepted
Related Issues: #50, #51
Related PRs: #95

## 決定事項

Issue #50の実測に基づき、GitHub作業で頻用する3 Skillの責務境界を `AGENTS.md` に正本化する。
あわせて、Codex PMが `gh-address-comments` を発動せず、修正・commit・pushへ進まない停止条件を
`AGENTS.md` と `docs/harness/roles/codex.md` に同期する。外部plugin Skill（`github`・`gh-address-comments`）の
本文は変更しない。

| Skill | 責務 |
|---|---|
| `github`（外部plugin） | GitHub一次情報の取得・記録のみ |
| `pm-review` | Issue・実装依頼のPM評価（`PM_VERDICT`） |
| `recursive-review` | PR・差分・文書の基準照合（`REVIEW_VERDICT`） |

- 状態確認・記録だけでは評価Skillへ強制遷移しない。
- 実装が必要な場合、AI PMは通常 `route=cursor`、例外時のみ `route=claude-code` へ割り当てる
  （`route=codex` は新設しない）。

## 背景・課題

Issue #50で、Codex PMがレビュー確認から `gh-address-comments` 経由で越権実装へ進むリスクと、
`github` / `pm-review` / `recursive-review` の責務混在が観測された。正本に境界がなく、
PMが状態確認だけの依頼でも評価Skillへ遷移したり、実装Skillを起動したりする余地があった。

## 採用する方針

- 3 Skillの責務表とルーティング規則を `AGENTS.md` に置く（実効正本）
- Codex PMの `gh-address-comments` 禁止を機械的に明記（`AGENTS.md` + `codex.md`）
- 実装routeは現行verdict契約どおり `cursor` / `claude-code` のみ

## 採用しない方針 / 却下した代替案

- **外部plugin Skill本文の変更**: リポジトリ管理外のため却下。上位ルール（`AGENTS.md`）で停止させる
- **`route=codex` の新設**: verdict正本・機械検証の変更が必要でCheckpoint Aの範囲を超えるため却下
- **人間による実装者指名の維持**: 2026-07-18「責務境界の再定義」で廃止済みのため却下
- **状態確認でも評価Skillを必須化**: トークン浪費と責務混在を招くため却下

## 判断理由

- Issue #50の気づき（`recursive-review` は低頻度高アウトカム、`github` は基盤、`gh-address-comments` はPMと衝突）
  を実効ルールへ落とし込む最小変更
- 外部pluginを変えずに `AGENTS.md` で越権を止められる（カテゴリ③の多層防御の一層）
- 3ファイル・半日のCheckpoint Aで観測可能な受け入れ条件を満たせる

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（`AGENTS.md` と Codexロール定義の変更）。
可逆工程（実装・テスト・レビュー・PR更新）はAIレーンで進める。実装開始の事前承認と人間による実装者指名は不要。
AI PMが実装担当と独立レビュアーを確定する。発効点（merge・設定反映）のみ人間approve/denyを必須とし、
approve後のmergeはAIが実行する（PR #93 merge 後ルール）。

## レビュー記録

| 項目 | 結果 | 証跡 |
|---|---|---|
| merge | mainへmerge済み（2026-07-19 02:42:29 UTC）。merge commit: `1bc08bee316ac016496d30593fcc2da96b6c045b` | PR #95 |
| ChatGPT要件レビュー | 要件上の変更要求は解消（修正後HEAD `1d8e14163f65241e2b58196583b0eced029f272c`） | https://github.com/kikujizo/ai-harness/pull/95#issuecomment-5013858459 |
| Codex独立技術・事後監査 | `REVIEW_VERDICT: request-changes risk=high`（P1: Decision Logの状態と完了記録をmainの実態へ整合させる必要） | https://github.com/kikujizo/ai-harness/pull/95#issuecomment-5013893412 |
| CI | **未報告・成功確認不能**（PR #95 head `1d8e14163f65241e2b58196583b0eced029f272c` のcheck run 0件） | 監査注記 |
| 発効点の人間approve/deny | **未確認**（merge済みだが確認可能な承認証跡なし） | 監査注記 |

## 影響範囲

- `AGENTS.md`（「GitHub作業Skillの責務境界」節の追加）
- `docs/harness/roles/codex.md`（使い分け表・`gh-address-comments` 停止条件）
- 本 Decision Log
- Checkpoint B（別Issue）: `.agents/skills/pm-review/SKILL.md`、`.agents/skills/recursive-review/SKILL.md`、`docs/harness/setup.md`

## 取り消し手順

本Issueの3ファイルを同一PR単位で `git revert` する。適用先へ同期済みなら、正本revert後に
各適用先へ再同期する。外部plugin Skillは変更していないため、revert対象外。

## 見直す条件

- Codex PMが `gh-address-comments` を起動する越権事故が1件でも起きた場合（停止条件の強化を検討）
- `github` / `pm-review` / `recursive-review` の責務が再び混在した場合（Checkpoint BでSkill本文を同期）

## 次アクション

- ChatGPT要件レビュー: 完了。要件上の変更要求は解消済み
- Codex独立技術レビュー: 事後監査として実施。`request-changes` — Decision Log整合性の是正を要求し、Issue #96で対応
- 発効点の人間approve/deny: **未確認**。PR #95はmerge済みだが、確認可能な承認証跡はない
- merge: 実施済み。ただし、発効点の人間approve/denyは未確認

---

# Decision: pm-review / recursive-review への運用実測教訓の反映（レビュアー同時確定・独立性・AI再ルーティング）

Date: 2026-07-19
Status: Accepted
Related Issues: #92
Related PRs: #88

## 決定事項

頻用Skill `pm-review` / `recursive-review` に、運用実測で判明した次の教訓を正本へ反映する。

- **pm-review**: 実装担当決定時に、ルート`AGENTS.md`「レビュー独立」表に従い独立レビュアーも同時確定する。
  候補不在時は独立AIへ再ルーティングまたは `blocked`（人間をレビュアー代替にしない）
- **recursive-review**: 自己実装物の主レビュー禁止、証拠の帰属確認、書き込み不能時の独立AI再ルーティング、
  前回レビュー復元不能時の無進展判定、委譲時の復唱済み基準埋め込みを手順に明記する
- カテゴリ③の可逆工程はAIレーンで進め、発効点（merge・設定反映）のみ人間approve/deny。
  approve後のmerge実行はAI

## 採用理由

- 独立レビュアー未確定によるPR停滞（ai-dev-workflow PR #79/#81）を、PM評価段階で防ぐ
- 自己レビュー・帰属反転（PR #45）・下位モデルへの基準未伝達（2026-07-17実測）をSkill手順で塞ぐ
- PR #94 で発効した「人間を技術代替にしない」境界と整合させる（旧PR #88の人間フォールバック記述は採用しない）

## 却下した代替案

- **旧PR #88のまま取り込む**（カテゴリ③で人間が実装者指名・人間merge）: PR #93/#94 の正本と矛盾するため却下
- **人間へのIssue化依頼・人間への無進展返却**: 判断専任PMの体制目的に反するため却下。独立AI再ルーティングまたは `blocked` に統一

## 影響範囲

- `.agents/skills/pm-review/SKILL.md`（手順6追加）
- `.agents/skills/recursive-review/SKILL.md`（独立性・帰属・再ルーティング・無進展・委譲基準）
- 本 Decision Log

## 取り消し手順

PR #88 を `git revert` する。下流同期済みの場合は、正本revert後の差分を各導入先へ同期する。

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③（`.agents/skills/` の正本改定）。発効点で人間 approve/deny 後に AI が merge 実行する。

## 独立レビュー予定

- 要件レビュー: ChatGPT
- 技術レビュー: Codex

---

# Decision: 技術レビュー・復旧の人間フォールバック廃止（独立AI再ルート / blocked）

Date: 2026-07-19
Status: Accepted
Related Issues: #51
Related PRs: #94

## 決定事項

技術レビュー・技術復旧・ルーティング停滞において、人間をAIの代替要員にしない。

- 独立レビュアー不足時は、人間をレビュアー代替にせず、AI PMが独立AIへ再ルーティングする。
  候補がなければ `blocked` を記録し、実装へ流さない
- 2回失敗時のエスカレーションも同様（Cursor差し戻し・Claude Code例外委譲・独立AI再ルーティング。
  候補がなければ `blocked`。人間を技術復旧の代替にしない）
- 人間の役割は変更しない: 意図入力と不可逆4カテゴリの**発効点**（merge・設定反映・実行の直前）での
  approve/deny のみ
- lab Skill の昇格・停止・Archive の日常判断は AI PM が確定。カテゴリ③に該当する正本変更の発効点のみ人間 approve/deny

## 採用理由

Issue #51 の裁定（`PM_VERDICT: approve risk=high route=cursor gate=human_approval`）に沿い、
「人間は判断専任PM」体制を技術レーンまで一貫させる。人間フォールバックはボトルネック化し、
レビュー独立性も損なう。

## 却下した代替案

- **人間フォールバック維持**（「不可なら人間」「または人間」）: 人間が技術レビュアー・復旧担当の
  代替要員になり、判断専任PMの体制目的に反するため却下

## 影響範囲

- `AGENTS.md`（エスカレーション・レビュー独立表・人間への問いかけ・自動マージG1/G2・lab Skill節）
- `CLAUDE.md`
- `docs/harness/roles/claude-code.md` / `codex.md`
- `.agents/skills/pm-review/SKILL.md`（`blocked` 追記）
- 本 Decision Log

## 取り消し手順

本Decisionを含むPRを `git revert` する。旧文言（人間フォールバック）へ戻す場合は
`docs/decisions.md` に Supersedes 記録を追記する。

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（`AGENTS.md`・`CLAUDE.md`・roles・pm-review の正本改定）。
発効点で人間 approve/deny 後に AI が merge 実行する（PR #93 merge 後ルール）。

## 独立レビュー予定

- 要件レビュー: ChatGPT
- 技術レビュー: Codex

---

# Decision: 責務境界の再定義（人間ゲートを不可逆操作の発効点へ移動）

Date: 2026-07-18
Status: Accepted
Related Issues: #51（裁定記録コメントあり）、#29 #40 #54 #67 #85 #86 #92（同境界の適用対象）
Related PRs: 本Decisionを含むPR、#88（本境界への追従が必要）

## 決定事項

人間とAIの責務境界を次のとおり再定義する。

- **人間の判断は「不可逆案件（不可逆4カテゴリ）の不可逆操作を実行する直前のapprove/deny」のみ**とする
- 具体計画・採否・優先順位・Issue分割・**実装AIの選定**・独立レビュアーの選定・実装・テスト・レビュー・
  Decision Log記録・可逆なGitHub操作（コメント・close/reopen・revert可能なmerge等）は**すべてAIの担当**とする。
  AI PMが実装AIと独立レビュアーを同時確定する
- カテゴリ③（権限・パイプライン自己変更）のゲートは**廃止せず位置を移動**する:
  実装開始前の事前承認・人間による実装者指名・着手可否や優先順位の人間判断を廃止し、
  **発効点**での人間approve/denyに一本化する。発効点とは (a) mainへのmerge、
  (b) 作業環境で即時に効く設定の反映（例: `.claude/settings.json` の変更適用）を指す
- 人間は**承認のみ**を行い、承認後のmerge等の実行はAIが担う
- `gate=human_approval` の語義を「実装開始の事前承認」から「**不可逆操作の発効点の実施可否承認**」へ再定義する
- 機械壁: `.claude/settings.json` のカテゴリ③パス（`AGENTS.md`・`CLAUDE.md`・`.agents/`・`.claude/`・
  `.codex/`・`.cursor/`・`.github/workflows/`）の Edit/Write と `Bash(gh pr merge:*)` を **deny→ask** へ変更する
  （askプロンプト＝発効点ゲートの機械化。非対話実行では拒否として振る舞う）。
  secret読み取り・mainへの直接push・force push・`gh repo edit`・`rm -rf` のdenyは維持する
- 越権事故防止条項は保護を維持したまま置換する:
  「人間が実装者を明示指名した場合のみ実装」→「AI PM（または人間）が承認済みIssue/Checkpointに
  紐づけて実装を割り当てた場合のみ実装（会話中のフォローアップ文言は割り当てではない）」

## Supersedes（旧決定の扱い）

- 「カテゴリ③の実装主体の再定義」（2026-07-07）: **全面Superseded**（事前承認・人間merge実行を本決定の発効点ゲートへ置換）
- 「高リスク時の verdict 表記を gate=human_approval に整理」（2026-07-10）: **部分**（route/gate分離・互換表記は維持。gate語義のみ本決定で再定義）
- 「通常リスクPRの自動マージレーン導入」（2026-07-17）: **部分**（G1〜G6の枠組みは維持。「高リスクPRのmergeは人間が行う」を「人間approve後にAIが実行」へ変更。ai-harnessの `gh pr merge` denyはaskへ）

## 背景・課題

ユーザー（判断専任PM）が2026-07-18に責務境界を明確化した。従前の正本は人間ゲートを
「実装開始前の事前承認・実装者指名・優先順位判断」まで広げており、実運用でも
`gate=human_approval` が実装開始承認として稼働し（Issue #51 / #86 / #92 のPM評価で実測）、
人間ボトルネックが発生していた。ChatGPT横断監査（2026-07-18、10コメント）と
Claude Code検証所見（Issue #51）を経て、ユーザーが対話レーンで裁定した。

## 採用する方針

上記決定事項のとおり（発効点ゲートへの一本化）。

## 採用しない方針 / 却下した代替案

- カテゴリ③ゲートの全面撤廃（「revert可能なmergeはAIが実行」まで拡張する案）:
  正本・設定は生きたガードレールであり、文面がrevert可能でも弱体化したガードレールの下で
  実行された行動は取り消せない（カテゴリ①④への入口リスク）ため却下
- 現状維持（実装開始前の事前承認・実装者指名の継続）: 人間ボトルネックが続き、
  「人間は判断のみ」の体制目的に反するため却下

## 判断理由

- リスク3軸: 最大リスク=③変更の誤merge（発効点の人間approve＋独立レビューで防御、revertで文面復旧可）×
  発生頻度=低（G1で③は自動マージ対象外のまま）× 復旧可否=文面は可逆・発効中の行動リスクは発効点ゲートで抑止
- 人間の判断コストを発効点1点に集中させることで、判断の質を保ったまま停滞を解消できる

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（正本 `AGENTS.md`・`CLAUDE.md`・`.claude/settings.json` 等の書き換え）。
**移行時例外**: 本Decisionを導入するPR（#93）自身のmergeは、改定前ルールにより**人間が実行する**（独立レビュー＋人間merge）。本PRのmerge完了をもって新境界が発効し、以降の高リスクPRは「人間approve → AIがmerge実行」を適用する。人間の事前裁定は2026-07-18取得済み（Issue #51記録）、実装AI=Claude Code/Cursor、独立レビュー=Codex/ChatGPT。

## 影響範囲

- `AGENTS.md`（役割分担・リスク分類③・承認節・実装許可の解釈・verdict節・標準フロー）
- `CLAUDE.md`（役割・オーケストレーション規律・絶対ルール）
- `docs/harness/roles/codex.md` / `chatgpt.md` / `claude-code.md`、`docs/harness/ops/routing.md`
- `.agents/skills/pm-review/SKILL.md`（カテゴリ③分岐）
- `.claude/settings.json`（deny→ask）
- open Issue/PR（#29 #40 #54 #67 #85 #86 #92 #88）: 本決定のmerge後、各本文の旧境界記述をAIレーンで更新する

## 取り消し手順

本PRをrevertする（`git revert` で完全に戻る）。旧Decision（2026-07-07 / 07-10 / 07-17）の
Status注記を元に戻す。

## 見直す条件

- 発効点ゲート導入後、意図しないカテゴリ③変更が発効する事故が1回でも起きたら、
  旧境界（事前承認制）へ一時復帰して再設計する
- `ask` 運用が非対話実行の頻発で機能しない場合、ゲートの実装方式を再検討する

## 次アクション

- 本PR（#93）の独立レビュー（Codex/ChatGPT）→ 人間がmerge実行（上記移行時例外）
- merge後から新境界を適用。open Issue/PR本文の旧境界記述をAIレーンで更新（#51へ完了報告）
- 下流リポジトリへの反映はHARNESS_VERSION同期時に個別判断

承認: kazuk（2026-07-18 対話レーン。裁定記録: https://github.com/kikujizo/ai-harness/issues/51#issuecomment-5011677151）

---

# Decision: 通常リスクPRの自動マージレーン導入

Date: 2026-07-17
Status: Accepted（部分改定: 2026-07-18「責務境界の再定義」— 高リスクPRのmerge実行者を「人間」から「人間approve後にAI」へ変更。G1〜G6は維持）
Related Issues: なし（対話レーンでのkazuk事前承認: 2026-07-17）
Related PRs: 本Decisionを含むPR

## 決定事項

「merge判断は常に人間」を再定義する。通常リスクPRに限り、`AGENTS.md`「自動マージ条件」の
G1〜G6を全て満たす場合にAIがmergeできる自動マージレーンを開通する。
高リスク（不可逆4カテゴリ）PRと、条件を1つでも欠くPRのmergeは引き続き人間が行う。

## 背景・課題

maintainer（非エンジニア・判断専任PM）の判断キューで、AI作業完了済みの通常リスクPRが
merge待ちで停滞していた（プロセスがプロダクトを食う問題）。`AGENTS.md`承認節は
「通常リスクのmergeは…明示的に定義した自動条件を満たした場合のみ」と受け皿を設計済みだったが、
その自動条件が未定義のままだった。

## 採用する方針

既存部品（リスク分類正本・レビュー独立表・verdict契約・ディスポジション契約・CI）のみを
組み合わせた6条件ANDゲート（新規発明なし）。リスク3軸評価: 最大リスク=通常リスクPRの
不具合混入（G1で不可逆を除外済みのため `git revert` で完全復旧可）× 発生頻度=6重ゲートで低 ×
復旧可否=可。

## 採用しない方針 / 却下した代替案

- 全面人間merge維持: 判断専任PMのボトルネック化が続き、承認節の自動レーン設計が形骸化する
- 無条件AI merge: 不可逆4カテゴリの防壁を失う

## 判断理由

既存の防御部品（リスク分類・レビュー独立・verdict契約・ディスポジション契約・CI）が揃っており、
それらのAND条件だけで「revertで完全復旧できる変更」に自動レーンを限定できるため。

## リスク（不可逆4カテゴリの該当有無）

本変更自体はカテゴリ③（正本`AGENTS.md`の書き換え）に該当。既定の多層防御
（人間の事前承認・独立レビュー・人間merge・Decision Log記録・deny機械壁の常設）の下で実施する。

## 影響範囲

- `AGENTS.md`承認節 / `CLAUDE.md`（役割・絶対ルール） / `docs/harness/roles/claude-code.md`
- `.claude/settings.json` の deny `Bash(gh pr merge:*)` は**常設のまま維持**
  （ai-harnessは正本群中心のため本リポジトリでは自動マージを適用しない。下流への適用は個別判断）
- Vault側: 憲法CLAUDE.mdのmerge行・gh-review Skill作法6（同期済み）
- 下流リポジトリ: HARNESS_VERSION同期時に適用可否とdeny設定を個別判断

## 取り消し手順

本PRをrevertし、Vault側2箇所（憲法merge行・gh-review作法6）を旧文言（mergeは常に人間）へ戻す。

## 見直す条件

自動マージ運用の最初の5件以内に誤マージ（revert発生）が1件でも出たら、次を一組として実施する:
(a) 人間レーンへ一時復帰、(b) 下流リポジトリへの同期を停止、(c) 条件を再設計する。

## 次アクション

- 下流リポジトリへの展開時にdeny設定の扱いを個別判断
- 運用初期5件は判断コメント（G6）を人間が事後確認して較正する

承認: kazuk（2026-07-17 対話レーン）

---

# Decision: カテゴリ③の実装主体の再定義

Date: 2026-07-07
Status: Superseded（2026-07-18「責務境界の再定義」による。事前承認・人間merge実行は発効点ゲートへ置換）
Related Issues: #1
Related PRs: #2

## 決定事項

高リスクカテゴリ③（権限・パイプライン・正本・AI設定の変更）を「実装も人間が行う」から
「**人間の事前承認の下でAIが実装できる**」に再定義する。ただし多層防御を必須とする:

1. 人間の事前承認（バッチ可）
2. 実装AIと独立したレビュー（可能なら別系統のモデル）
3. mergeは常に人間
4. Decision Logに記録
5. `.claude/settings.json` のdeny（機械壁）は常設のまま—③実装は人間が承認した専用ブランチ・環境で行う

## 背景・課題

ChatGPT 2次レビュー（PR #2）が、旧定義「カテゴリ③は実装も人間」と本PR（AI実装によるハーネス自己変更）の
矛盾を指摘した（`REVIEW_VERDICT: request-changes risk=high`）。maintainerは非エンジニアであり、
「人間実装」の原則は構造的に成立しない。

## 採用する方針

- 上記5層防御を条件とした「承認付きAI実装」（ChatGPT提示の選択肢③・設計方針の変更）

## 採用しない方針 / 却下した代替案

- 人間実装原則の維持: 非エンジニアmaintainerには実行不能で、ルールが最初から形骸化する
- 例外の黙認（ルール据え置きでAI実装を続ける）: 正本と運用の乖離がSSOT Rotを生む

## 判断理由

- 「人間が実装する」ことの安全価値は、実際には (a)承認 (b)独立検証 (c)merge権限 (d)記録 (e)revert可能性に分解できる。
  この5層を明示的に義務化すれば、実装の手を動かす主体がAIでも防御水準を保てる
- denyの機械壁を常設のまま残すため、AIが通常フローで③のパスに触れることは引き続き不可能

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（本決定自体が正本 `AGENTS.md` のルール変更）。人間の承認: 2026-07-07 取得済み

## 影響範囲

- `AGENTS.md`（リスク分類③・承認節・verdict節）
- `CLAUDE.md`（絶対ルール）
- `docs/harness/ops/routing.md`（自動レーン除外・対話レーン表）
- `docs/harness/roles/claude-code.md`（deny解説）・`docs/harness/roles/codex.md`（ルーティング判断表）
- `.agents/skills/pm-review/SKILL.md`（ルーティング手順）

## 取り消し手順

本決定に伴う各ファイルの変更節をrevertし、「カテゴリ③は実装も人間が行う」の原則に戻す。
`git revert` で完全に戻せる（可逆）。

## 見直す条件

独立レビューをすり抜ける事故（意図しない③変更がmergeされる）が1回でも起きたら、即時に人間実装原則へ回帰する。

## 次アクション

- [x] PR #2 に本決定を反映（**本PR #2自体がこの新ルールの初適用例である**—ブートストラップの記録）

承認: 人間（2026-07-07）

---

# Decision: 標準フロー・役割分担の実運用整合（Claude Code例外化）

Date: 2026-07-08
Status: Accepted
Related Issues: #6
Related PRs: #7

## 決定事項

ハーネス正本の標準フローを、実運用に合わせて **ChatGPT / Codex / Cursor 中心** に再定義する。
Claude Codeは「常駐スーパーバイザ」「Cursor実装の既定レビュアー」から外し、
**例外委譲・フェールセーフ要員**（全役割の代理が可能）として位置づける。

標準フロー:

```
ChatGPT起票 → Codex PM評価 → Cursor実装 → ChatGPTレビュー（要件）→ Codexレビュー（技術）
→ Codex PM判断 → 人間merge
```

## 背景・課題

旧正本は「Claude Code=常駐スーパーバイザでCursorの既定レビュアー」としていたが、
実運用は ChatGPT/Codex による二段レビュー中心である。正本と運用の乖離が SSOT Rot を生んでいた。
先行反映: ai-dev-workflow Issue #33 / PR #34。本決定は ai-harness 正本側への同期。

## 採用する方針

- 標準フローを `AGENTS.md` に明記し、役割分担表・レビュー独立表・エスカレーション基準を整合
- Claude Code参加条件を3パターンに限定（行動不能 / 停滞時のPM例外委譲 / 原因不明・緊急復旧の明示起動）
- `route=claude-code` は例外委譲ルートである旨を verdict 節に注記（機械契約自体は不変）
- 実効ルール（`AGENTS.md`/`CLAUDE.md`）と解説（`docs/harness/roles/`）の区分を明記

## 採用しない方針 / 却下した代替案

- Claude Code常駐の維持: 実運用と乖離し、レビュー担当の二重定義が残る
- Claude Codeの役割完全廃止: 高難易度・行動不能時のフェールセーフが失われる

## 判断理由

- 実運用フローを正本に反映することで、後続AIが `AGENTS.md` だけ読んで正しい役割分担を得られる
- Claude Codeは「失う」のではなく「標準フローの既定担当から外れる」だけ。例外時の代理能力は維持
- verdict契約（`PM_VERDICT`/`REVIEW_VERDICT`）は無傷で流用可能

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` / `CLAUDE.md` / roles 正本更新）。人間の承認: 2026-07-08 取得済み（Issue #6 コメント）

## 影響範囲

- `AGENTS.md`（標準フロー・役割分担・レビュー独立・エスカレーション・verdict注記・正本区分）
- `CLAUDE.md`（フェールセーフ化）
- `docs/harness/roles/chatgpt.md`（要件レビュー追加）
- `docs/harness/roles/codex.md`（技術レビュー・ルーティング表）
- `docs/harness/roles/cursor.md`（レビュー担当の注記）
- `docs/harness/roles/claude-code.md`（例外委譲条件）

## 取り消し手順

1. 本Decision Logエントリを `docs/decisions.md` から削除（または Status を Superseded に変更）
2. 上記影響範囲のファイルを、変更前（Claude Code常駐・Cursorレビュアー=Claude Code）の内容に `git revert` で戻す
3. `git revert` で完全に戻せる（可逆）

## 見直す条件

例外委譲なしで Claude Code を常駐レビュアーに戻す必要が生じた場合、または
ChatGPT/Codex 二段レビューが運用上破綻した場合に再検討する。

## 次アクション

- [ ] PR merge（人間判断）
- [x] Claude Codeによる独立レビューは今回に限り人間承認により免除（PR #7 ChatGPTコメント、2026-07-08。ChatGPT要件レビュー＋Codex技術レビューの完了をもってmerge判断へ進む）

承認: 人間（2026-07-08、Issue #6 PMルーティングコメント `route=cursor`）

---

# Decision: ハーネス同期方式を独自同期エンジンから所有権区分 + 既存Action + 手動起動へ切り替える

Date: 2026-07-09
Status: Accepted
Related Issues: #8, #10
Related PRs: #11（正本） / kikujizo/ai-dev-workflow#36（パイロット）

## 決定事項

Issue #8 の当初案である独自 `sync-harness.sh` / manifest / push fan-out を採用せず、所有権区分 + 既存Action + 手動起動の方針へ切り替える。
最初の Checkpoint（Issue #10）では、パイロット適用先 `kikujizo/ai-dev-workflow` で手動 dry-run と手動同期PR作成だけを検証する。

## 背景・課題

`ai-harness` は複数repoへ適用される正本であり、手動diff適用では反映漏れやドリフトが発生しやすい。
当初は独自同期ツールを構想したが、レビューにより、独自manifest、union merge、3-way conflict、push fan-out、横断token管理が過剰に複雑化する懸念が示された。

## 採用する方針

- ファイル所有権を `harness-owned` / `repo-owned` / `init-only` に分ける（正本: `docs/harness/sync-ownership.md`）
- repo-owned / init-only は `.templatesyncignore` で同期対象外にする
- 同期処理は `actions-template-sync` に寄せ、commit SHA 固定で利用する
- 初期段階は `workflow_dispatch` の手動 dry-run / 手動同期PR作成のみ
- merge は人間が行う
- main merge 連動、fan-out、schedule、自動mergeは後続Issueに分ける

## 採用しない方針 / 却下した代替案

- 独自 `sync-harness.sh`: 柔軟だが保守コストが高く、非エンジニア運用で故障時の理解が難しいため却下
- 独自 manifest / `HARNESS_VERSION` による精密同期: 所有権区分と既存Actionで代替可能なため初期段階では却下
- 初手から source main merge fan-out: 最終形としては維持するが、PAT / repository_dispatch / 複数repo波及を伴うため初回Checkpointからは除外
- 初手から schedule / 自動merge: PR滞留、認知負荷、未レビューmergeの危険があるため却下

## 判断理由

- 所有権区分により、マージ仕様そのものを減らせる
- 既存Actionを使うことで独自同期エンジンを保守しなくてよい
- 手動起動にすることで、勝手にPRが溜まる心理的負荷を避けられる
- dry-runにより、安全な現状診断価値を維持できる
- Step 3以降を後続Issueにすることで、高リスク権限変更を段階的に扱える

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ①: 本Checkpointでは扱わない。PAT / Secrets を扱う段階では該当
- カテゴリ②: なし
- カテゴリ③: 該当。CI/CD、AI設定、ハーネス正本同期に触れる。人間承認: 2026-07-09 取得済み（実装者: Cursor）
- カテゴリ④: 本Checkpointではなし。public化は不可逆性があるため別判断として扱う

## 影響範囲

- `ai-harness` の同期方針（`docs/harness/sync-ownership.md`）
- 適用先repoのGitHub Actions（パイロット: `kikujizo/ai-dev-workflow`）
- `.templatesyncignore`
- `.claude/settings.json` / `.claude/settings.local.json` の責務分離
- `docs/harness/roles/` 更新時のChatGPT / Codex再貼付運用

## 取り消し手順

- パイロットrepoの `harness-sync` workflow を無効化または削除する
- `.templatesyncignore` の同期運用を停止する
- 開いている同期PRをcloseする
- 本DecisionのStatusを Superseded にし、取り消し理由を追記する
- Issue #8 当初案または手動diff適用へ戻す場合は、別Issueで再承認する

## 見直す条件

- dry-runで大量削除や所有権違反が出た場合
- `.claude/settings.local.json` の挙動が想定と異なる場合
- actions-template-sync のhookやPR本文出力で必要な警告を出せない場合
- 手動運用でもPR滞留や認知負荷が高い場合
- Step 3 の main merge 連動へ進む判断を行う場合

## 次アクション

- [ ] Issue #10 の範囲で Cursor が実装する
- [ ] ChatGPTが要件レビューする
- [ ] Codexが技術レビューする
- [ ] 人間がmerge判断する

承認: 人間（2026-07-09）— カテゴリ③、実装者 Cursor、Step 3以降 / PAT / Secrets / dispatch / fan-out / schedule / 自動merge は実装しない

---

# Decision: ai-harnessをpublic化してharness-syncのsource読み取りをtoken不要にする

Date: 2026-07-09
Status: Proposed
Related Issues: #14
Related PRs: なし（本PR）

## 決定事項

Issue #14 について、`READ_STRATEGY=public` を採用する。
`ai-harness` を public repo に変更し、`ai-dev-workflow` の `harness-sync` dry-run が token / credential を追加せずに `source_sha=<resolved_sha>` まで到達できるようにする。

本Decisionは、public化前の確認結果と、public化に伴うリスク・取り消し手順を記録する。Step 3 / dispatch / fan-out / schedule / 自動merge は本Decisionの対象外である。

## 背景・課題

Issue #10 では、`ai-dev-workflow` の `harness-sync` を `mode=dry-run`, `source_ref=main` で実行し、`stop_reason=source_ref_unresolved` で安全停止することを確認した。
これは、`GITHUB_TOKEN` だけでは private source repo である `kikujizo/ai-harness` を読めない場合に、PAT / Secrets を追加せず停止できることの実証だった。

Issue #14 では次段階として、source SHA 解決まで到達するための読み取り方針を決める。人間は `READ_STRATEGY=public` を選択し、カテゴリ③ high risk として public化を承認した。

## 採用する方針

- `ai-harness` を public repo にする
- `ai-dev-workflow` の `harness-sync` は token / credential を追加せず、public repo として `ai-harness` を読む
- public化前に、tracked files に secret / token / `.env` / credential / 秘密鍵 / 実在個人情報 / 秘匿情報の実値が含まれないことを機械確認する
- public化後に、`ai-dev-workflow` の `harness-sync` を `mode=dry-run`, `source_ref=main` で再実行し、`source_sha=<resolved_sha>` まで到達するか確認する
- Step 3 / dispatch / fan-out / schedule / 自動merge は後続Issueで扱う

## 採用しない方針 / 却下した代替案

- private維持 + read-only PAT: secret / token / credential の扱い変更としてカテゴリ①に該当し、保管・revoke・漏洩時対応が必要になるため、現段階では採用しない
- private維持 + GitHub App: 権限設計と運用が重く、Issue #14 の「1 repoでsource SHA解決を確認する」粒度を超えるため採用しない
- private維持 + deploy key: key管理が必要でカテゴリ①に該当するため、現段階では採用しない

## 判断理由

- `ai-harness` はハーネス正本であり、複数repoから参照される前提の運用基盤である
- public化により、適用先repo側で読み取りtokenを保管せずに済む
- token / credential を導入しないため、Issue #14 の範囲ではカテゴリ①のcredential運用を避けられる
- public化はリポジトリ設定変更としてカテゴリ③ high risk だが、人間が明示承認済みである

## 公開前確認結果

2026-07-09 に tracked files を対象に公開前チェックを行った。

実行内容:

- tracked file名に `.env` / credential / secret / token / 秘密鍵ファイル名が含まれないか確認
- tracked text に代表的なGitHub token / OpenAI key / AWS key / private key / Slack token / Google API key / email 形式の実値らしき文字列がないか確認
- `API_KEY` / `SECRET` / `TOKEN` / `PASSWORD` / `PRIVATE_KEY` / `CREDENTIAL` / `.env` などのリテラルを確認

結果:

- secret / token / PII / 秘匿情報の実値らしきものは検出されなかった
- 検出された tracked file名は `docs/harness/ops/token-discipline.md` のみで、token運用ルール文書であり実値ではない
- リテラル検出は `.claude/settings.json` の `.env` 読み取りdeny、`AGENTS.md` / `CLAUDE.md` / docs の安全ルールなどであり、実値ではない

注意:

- 機械確認は完全性を保証しない
- public化後に外部へコピーされた情報を完全に取り消すことはできない
- public化後に問題が見つかった場合は、privateへ戻すだけでなく、漏洩した内容の無効化・削除・ローテーションを別途判断する

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ①: 現時点の確認では secret / token / PII / 秘匿情報の実値は検出されていないため非該当。将来検出された場合は該当
- カテゴリ②: なし。追加課金なし
- カテゴリ③: 該当。リポジトリvisibility変更はリポジトリ設定変更であり high risk
- カテゴリ④: 原則直接該当ではない。ただし public化後に外部コピーを完全に取り消せない不可逆性があるため、本Decisionで明記し人間承認を必須とする

## 影響範囲

- `kikujizo/ai-harness` の repository visibility
- `kikujizo/ai-dev-workflow` の `harness-sync` dry-run
- 今後の harness sync 設計
- Issue #14 の source SHA 解決確認

## 取り消し手順

1. GitHub上で `kikujizo/ai-harness` を private に戻す
2. `ai-dev-workflow` の `harness-sync` を再実行し、private化により `stop_reason=source_ref_unresolved` へ戻ることを確認する
3. 本DecisionのStatusを Superseded に変更し、取り消し理由を追記する
4. 必要なら private維持 + 読み取りcredential の別Issueを起票する
5. public化中に秘匿情報が見つかった場合は、該当credentialのrevoke / rotate / 削除を別Issueで扱う

ただし、一度public化された情報が外部にコピーされていない保証はできないため、その点は不可逆として扱う。

## 見直す条件

- public化後の dry-run が `source_sha=<resolved_sha>` まで到達しない場合
- secret / token / PII / 秘匿情報の可能性が後から見つかった場合
- public repo として運用することに支障が出た場合
- private維持 + credential方式へ切り替える必要が出た場合
- Step 3 の main merge dispatch へ進む判断を行う場合

## 次アクション

- [ ] 本Decision Log PRをレビューする
- [ ] 人間がmerge判断する
- [ ] `ai-harness` を public 化する
- [ ] `ai-dev-workflow` の `harness-sync` を `mode=dry-run`, `source_ref=main` で再実行する
- [ ] `source_sha=<resolved_sha>` 到達可否を Issue #14 に記録する

承認: 人間（2026-07-09、Issue #14）— `READ_STRATEGY=public`、カテゴリ③ high risk、公開前確認とDecision Log記録を条件に承認。Step 3 / dispatch / fan-out / schedule / 自動merge は実装しない。

---

# Decision: harness-syncのownership_violation対象を分類し最小安全同期セットを決める

Date: 2026-07-09
Status: Proposed
Related Issues: #14, #16
Related PRs: #17（正本） / kikujizo/ai-dev-workflow#38（パイロット） / #15（前提: public化）

## 決定事項

Issue #14 の dry-run で検出された `.gitignore`, `README.md`, `docs/decisions.md`, `docs/risk-dial.md` はすべて **repo-owned** として保護を継続する。

所有権停止は precommit hook から post-sync 検証（`harness-sync-verify-boundaries.sh`）へ移し、
`.templatesyncignore` + Action の `handle_templatesyncignore` を主防御とする。

Step 3 / dispatch / fan-out / schedule / 自動merge は扱わない。

## 背景・課題

`ai-harness` public 化後、`ai-dev-workflow` の `harness-sync` dry-run は source SHA 解決まで到達したが、
precommit hook が repo-owned 相当4ファイルを `ownership_violation` で停止した。

調査の結果、4ファイルは `.templatesyncignore` に既に載っており、Action は squash merge 後に
`handle_templatesyncignore` で除外する設計だった。precommit はその **前** に実行されるため false positive だった。

## 採用する方針

- 4ファイルは repo-owned のまま `.templatesyncignore` で保護
- precommit hook は所有権停止を行わない（タイミング問題の解消）
- workflow に post-sync 境界検証ステップを追加
- 分類表と保護レイヤ責務を `docs/harness/sync-ownership.md` に追記

## 採用しない方針 / 却下した代替案

- `docs/risk-dial.md` を harness-owned に変更: 適用先の記入済み運用値が上書きされるため却下
- `.templatesyncignore` を `:!` pathspec 形式へ全面書き換え: 現行の個別パス列挙は `git reset` pathspec と整合しており不要
- precommit で repo-owned 検出を維持: false positive の原因であり、post-sync 検証で代替

## 判断理由

- 4ファイルはいずれも「適用先で独自に育つ」性質があり、repo-owned が正しい
- Action ignore は機能している。不足していたのは hook 実行順序に対する理解と検証位置
- 二重防御（ignore + post-sync 検証）で、すり抜けと誤停止の両方を抑える

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ①: なし
- カテゴリ②: なし
- カテゴリ③: 該当。GitHub Actions、precommit hook、所有権表に触れる
- カテゴリ④: なし

## 影響範囲

- `kikujizo/ai-harness` — `docs/harness/sync-ownership.md`, 本 Decision Log
- `kikujizo/ai-dev-workflow` — `harness-sync.yml`, `harness-sync-precommit.sh`, `harness-sync-verify-boundaries.sh`, `docs/harness-sync-pilot.md`

## 取り消し手順

- post-sync 検証ステップと verify スクリプトを削除し、precommit に所有権停止を戻す（非推奨）
- `.templatesyncignore` / 所有権表を merge 前の状態へ revert
- dry-run で `ownership_violation` または `ownership_violations=0` のどちらかを再確認

## 見直す条件

- post-sync 検証後も repo-owned が同期コミットに残る場合（ignore 挙動の再調査）
- harness-owned へ分類変更が必要になった場合（人間承認に戻す）
- Step 3 へ進む判断を行う場合

## 次アクション

- [ ] ChatGPT 要件レビュー・Codex 技術レビューを受ける
- [ ] 人間が #17 / #38 の merge を判断する
- [ ] merge 後 `harness-sync` dry-run を再実行し `ownership_violations=0` を確認
- [ ] 結果を Issue #16 に記録する

承認: 人間（2026-07-09、Issue #16）— カテゴリ③ high risk、実装者 Cursor、Step 3以降 / credential / visibility 変更は実装しない

---

# Decision: 高リスク時の verdict 表記を gate=human_approval に整理

Date: 2026-07-10
Status: Accepted（部分改定: 2026-07-18「責務境界の再定義」— gate語義を「事前承認」から「発効点の実施可否承認」へ再定義。route/gate分離・互換表記は維持）
Related Issues: #21
Related PRs: #23

## 決定事項

高リスク時の人間対応を「人間への作業依頼」ではなく「人間の事前承認ゲート」として表現する。
今後の推奨表記は `PM_VERDICT: approve risk=high gate=human_approval` とする。
既存の `route=human` は deprecated / 互換表記として残し、意味は人間承認ゲートと読む。

## 背景・課題

`route=human` は「人間に作業を依頼する」と誤読されやすかった。
`AGENTS.md` では `route` を実装担当と説明しつつ、高リスクでは `route=human` を承認ゲートと
説明しており、概念が混在していた。Issue #18 等の過去コメントでも同様の誤読リスクがあった。

## 採用する方針

- `route`（担当先）と `gate`（停止条件）を分離する
- `gate=human_approval` を高リスク停止の推奨表記とする
- 人間の役割は承認判断者に限定し、承認後の仕様化・実装・レビュー担当は別途指定する
- 承認前は `gate` のみ、承認後は `route` を付与する運用を明文化する

## 採用しない方針 / 却下した代替案

- `route=human` の即時完全削除: 既存Issue・過去コメント・parser互換のため却下
- parser / CI / GitHub Actions の変更による機械判定追加: Issue #21 スコープ外として却下
- 高リスク分類そのものの再設計: スコープ外として却下

## 判断理由

- `route` と `gate` の分離により、AIモデルが高リスクIssueを「人間に作業させるもの」と誤解しにくくなる
- 人間の役割（承認・merge・最終意思決定）とAIの役割（仕様化・実装・レビュー）の分担が明確になる
- 文書修正のみで `git revert` により完全に戻せる（可逆）
- 人間承認（2026-07-10、Issue #21）を前提に実装する

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` / `CLAUDE.md` の verdict 契約変更）。人間の承認: 2026-07-10 取得済み

## 影響範囲

- `AGENTS.md`（verdict 契約・標準フロー節）
- `CLAUDE.md`（絶対ルール）
- `docs/templates.md`（verdict 補足）
- `docs/harness/roles/codex.md`（ルーティング判断表）
- 本 Decision Log
- 後続Checkpoint: parser 対応、`.agents/skills/pm-review/SKILL.md` 例示追加、既存 Issue への読み替えコメント

## 取り消し手順

本決定に伴う各ファイルの変更節を revert し、`route=human` を推奨表記とする旧定義に戻す。
`git revert` で完全に戻せる（可逆）。過去の `risk=high route=human` コメントはそのまま残し、
読み替え方針のみ撤回する。

## 見直す条件

- `gate=human_approval` 導入後も「人間作業依頼」と誤読される運用が定着した場合
- parser / 自動判定処理を更新する後続Checkpointが完了した時点で、互換表記の廃止時期を再検討する

## 次アクション

- [ ] PR を作成し ChatGPT 要件レビュー・Codex 技術レビューを受ける
- [ ] 人間が merge 判断
- [ ] 後続Checkpointで parser 対応・既存 Issue 読み替えコメントを検討

承認: 人間（2026-07-10、Issue #21）

---

# Decision: ai-harnessから1 repoへ手動承認つきでharness-syncをdispatchする

Date: 2026-07-10
Status: Accepted
Related Issues: #10, #14, #16, #18, #26
Related PRs: #24

## 決定事項

`ai-harness` 側から `kikujizo/ai-dev-workflow` の `harness-sync` workflow を、人間の手動実行・承認つきで dispatch する最小経路を採用する。
本段階では `mode=dry-run` のみを対象とし、fan-out / schedule / 自動mergeは採用しない。

高リスク時の表記は `risk=high gate=human_approval` とする（旧 `route=human` は人間の事前承認ゲートの互換読み替え）。

## 背景・課題

Issue #16 で適用先側の dry-run は `ownership_violations=0` / `stop_reason=none` まで成功したが、まだ人間が適用先 repo で直接 `harness-sync` を起動している。
正本更新を各 repo へ配布する構想へ進むには、まず正本側から 1 repo へ安全に呼び出す入口を検証する必要がある。

## 採用する方針

- 1 repo 限定（`kikujizo/ai-dev-workflow` のみ）
- `mode=dry-run` 限定
- `ai-harness` 側の `workflow_dispatch` workflow（`Harness dispatch pilot`）から手動 dispatch
- GitHub REST API / `gh workflow run` 相当で既存 `harness-sync` を起動（`repository_dispatch` は使わない）
- credential は repository secret 名 `HARNESS_DISPATCH_TOKEN` のみ参照。実値は人間が GitHub UI で登録
- merge は人間。初回 live dispatch は実装承認とは別の人間承認を要する

## 採用しない方針 / 却下した代替案

- 複数 repo fan-out: 失敗範囲が広がるため後続 Issue へ分離
- schedule: 意図しない起動を避けるため後続 Issue へ分離
- 自動 merge: 不可逆影響が大きいため後続 Issue へ分離
- `repository_dispatch`: target 側に追加受け口が必要で、既存 `harness-sync` 活用の最小経路から外れる
- GitHub App 化: 恒久運用設計に膨らむため本 Checkpoint では却下
- `GITHUB_TOKEN` のみ: cross-repo workflow dispatch には不足
- environment approval の必須化: 本最小検証では過剰。fan-out / schedule 化前の別 Issue で検討
- credential 実値の Issue / PR / ログ記載: 秘匿情報漏洩につながるため禁止

## 判断理由

- Issue #16 で target 側の dry-run 成功条件は満たされている
- 次に検証すべき最小単位は「正本側から 1 repo へ呼べること」である
- 1 repo / dry-run / 手動承認に制限すれば、失敗時の影響を限定できる
- secret 名・権限・停止理由を文書化すれば、カテゴリ①を管理可能な範囲に抑えられる

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ①: 該当。credential が必要。secret 値は人間のみが扱い、AI は発行・登録・出力しない
- カテゴリ②: なし。追加課金なし
- カテゴリ③: 該当。GitHub Actions / cross-repo dispatch / 同期経路に触れる
- カテゴリ④: なし。dry-run 限定

## 影響範囲

- `kikujizo/ai-harness` — `.github/workflows/harness-dispatch.yml`, `docs/harness/dispatch-pilot.md`
- `kikujizo/ai-dev-workflow` — 既存 `harness-sync` を dispatch 先として利用（改修なし）
- repository secret `HARNESS_DISPATCH_TOKEN`（人間登録）

## 取り消し手順

- 追加した dispatch workflow を無効化または削除する
- dispatch 用 secret `HARNESS_DISPATCH_TOKEN` を人間が GitHub UI で削除する
- 開いている dispatch 関連 PR があれば close する
- 本 Decision の Status を Superseded にし、理由を追記する
- 適用先側の `harness-sync` 手動実行運用へ戻す

## 見直す条件

- dispatch が権限不足で安定しない場合
- credential 権限が過大になる場合
- target 側 run URL を追跡できず人間が確認不能になる場合
- 1 repo dry-run で想定外の同期差分が出た場合

## merge 後の確認結果（初回 live dispatch — 2026-07-10 実施済み）

- [x] `HARNESS_DISPATCH_TOKEN` を人間が GitHub UI で登録した
- [x] `Harness dispatch pilot` を手動実行し `HARNESS_DISPATCH_RESULT` を確認した
- [x] `kikujizo/ai-dev-workflow` 側 `harness-sync` dry-run が開始された
- [x] target 側で `ownership_violations=0` / `stop_reason=none` を確認した
- [x] 結果を `docs/harness/dispatch-pilot.md` の live 検証記録表に追記した（Issue #26）

### 初回 live dispatch 実績（2026-07-10）

| 項目 | 値 |
|---|---|
| merge commit SHA | `a8e099ffe5a15fb6b3f547611a4d442b4fb4d8bd`（PR #24） |
| dispatch_status | `accepted` |
| target run URL | https://github.com/kikujizo/ai-dev-workflow/actions/runs/29071837799 |
| source_sha | `a8e099ffe5a15fb6b3f547611a4d442b4fb4d8bd` |
| ownership_violations | `0` |
| stop_reason | `none` |
| changed_files（target 側 dry-run） | `15` |

既知の後続対応（run は成功）: roles 再貼付警告、Node.js 20 deprecation 警告 — 別 Issue で対応。

## 次アクション

- [x] PR #24 を作成し ChatGPT 要件レビュー・Codex 技術レビューを受ける
- [x] 人間が merge 判断（merge commit: `a8e099f`）
- [x] 初回 live dispatch の人間承認を取得する
- [x] live dispatch を実行し、上記確認結果を記入する（Issue #26 で正本記録へ反映）

承認: 人間（2026-07-10、Issue #18）— `risk=high gate=human_approval`、実装者 Cursor、fan-out / schedule / 自動merge / `mode=create-pr` 自動起動は実装しない。初回 live dispatch は merge 後に別承認。

---

# Decision: AIのGitHub書き込みに記録者のサービス名を明記する

Date: 2026-07-10
Status: Accepted
Related Issues: #25
Related PRs: #28

## 決定事項

全AIが生成してGitHubへ書き込む人間向けテキストの冒頭に、共通テンプレート
`> **記録者**: {AIサービス名}` を必須とする。必須項目はAIサービス名のみとし、
ChatGPT / Codex / Cursor / Claude Code は各自のサービス名のみを記録者とする。
共通原則の正本は `AGENTS.md` とし、各AI固有ルールには具体表記と参照のみを置く。

## 背景・課題

GitHubアカウントがAIサービスごとに分離されていない経路では、author表示だけでは
実際の生成主体を判別できない。Issue #18 dispatch pilot 等で、複数AIが同一アカウント経由で
記録した際の追跡性不足が顕在化した。

## 採用する方針

- 共通テンプレート `> **記録者**: {AIサービス名}` を全AIのGitHub書き込みに適用する
- GitHub authorで判別できる経路も例外にせず、本文に共通テンプレートを置く
- 役割名・モデル名・バージョンは任意補足とする
- 代行・代理時は生成主体を記録者とし、代理役割は記録者行の括弧補足とする
- 人間転記時は生成主体（記録者）と投稿経路（転記者）を別行で明記する
- 本Checkpointでは5ファイル（`AGENTS.md` / `.cursor/rules/ai-workflow.mdc` / `CLAUDE.md` /
  `docs/harness/roles/chatgpt.md` / 本Decision Log）に限定し、
  `docs/harness/roles/codex.md`・`cursor.md`・`claude-code.md` の解説同期は後続Checkpointへ分離する
  （Codexは `AGENTS.md` を直接参照可能なため本Checkpointでは省略）

## 採用しない方針 / 却下した代替案

- Cursor限定ルール: 全AI共通の出力契約として `AGENTS.md` に置く方針へ改訂済みのため却下
- author判別可能経路の例外化: 読む側の一貫性と運用漏れ防止のため却下
- CI/workflowによる自動付与: スコープ外（Issue #25）
- モデル名・バージョンの必須化: 変更され得るため却下

## 判断理由

- 本文だけで生成主体を追跡できれば、GitHubアカウント分離なしでも監査・レビューが可能
- 正本1箇所（`AGENTS.md`）＋各AI固有の具体表記のみ、という既存SSOT設計と整合する
- `git revert` で完全に戻せる（可逆）

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` / `CLAUDE.md` / AIエージェント設定配下の変更）。
  人間の承認: 2026-07-10 取得済み（Issue #25）

## 影響範囲

- `AGENTS.md`（記録者明記ルール・テンプレート・サービス名対応表）
- `.cursor/rules/ai-workflow.mdc`（Cursor具体表記）
- `CLAUDE.md`（Claude Code具体表記）
- `docs/harness/roles/chatgpt.md`（ChatGPT貼付用具体表記）
- 本 Decision Log
- 後続Checkpoint: `docs/harness/roles/codex.md`・`cursor.md`・`claude-code.md` の解説同期

## 取り消し手順

1. 本Decision Logエントリを Superseded に変更する
2. 上記影響範囲のファイルから記録者明記関連の追記を revert する
3. `git revert` で完全に戻せる（可逆）

## 見直す条件

- 記録者表記の運用漏れが定着しない場合
- GitHubアカウント分離やbot経路の整備により、本文表記が冗長になった場合

## 次アクション

- [ ] ChatGPT要件レビュー
- [ ] Codex技術レビュー
- [ ] Codex PM判断
- [ ] 人間merge
- [ ] 後続Checkpointで roles 解説3ファイルを同期する

承認: 人間（2026-07-10、Issue #25）— カテゴリ③ high-risk、実装者 Cursor

---

# Decision: コードレビューを2層基準（実測バイナリ＋集合知レンズ）とディスポジション契約で運用する

Date: 2026-07-12
Status: Accepted
Related Issues: #31
Related PRs: #32

## 決定事項

コード変更（diff/PR）の再帰照合を、専用基準2ファイル（第1層 `docs/criteria/code-review-criteria.md` = 実測ミス由来のバイナリゲート／第2層 `docs/criteria/quality-lens.md` = 集合知由来の非ブロック走査レンズ）で運用する。
あわせて `recursive-review` にディスポジション契約を導入する: 全指摘に「今回修正／wontfix（理由記録）／後回し（追跡Issue URL必須）」の三択を強制し、未割り当ての指摘が残る限り approve を禁止する。

## 背景・課題

- `recursive-review` はコード用基準の不在により毎回「暫定基準の自作」で照合しており品質が不安定だった
- kikujizo配下4リポジトリの直近PR実測調査（2026-07-11）で、CI未検証・merge未反映・フォーマット不遵守・重複実装・受け入れ条件の狭い解釈という5パターンの反復ミスを確認した
- 旧手順4の三分類「今回修正/後回し/wontfix候補」は「後回し」に追跡義務がなく、後回しにされた指摘が消滅していた（人間PMの指摘で顕在化）

## 採用する方針

- 第1層: 実測ミスから起こしたバイナリ基準（10項目・観測手順つき・由来URL明記・ブロック権限あり）
- 第2層: 集合知（Google eng-practices・AI生成コード実測研究・OWASP）の蒸留レンズ（非バイナリ・原則非ブロック・発火2回で第1層へ人間承認つき昇格）
- ディスポジション契約（後回しはIssue URL必須・未割り当てapprove禁止）

## 採用しない方針 / 却下した代替案

- OSSチェックリストの丸ごとバイナリ化: 網羅的だが儀式化して使われない（criteria-design-guide「借り物の基準」アンチパターン）ため却下。第2層の「走査レンズ＋発火実績による昇格」で代替
- 実測ミスのみの単層基準: 未知の失敗と品質問題（設計不適切・肥大化・防御の削除）に盲目になるため、単独採用は却下（第1層として採用）
- 全指摘の即時修正の強制: 設計判断を要する・保護領域に触れる・並行作業と衝突する修正の強行はスコープ逸脱と新リスクを生むため却下（「後回し=Issue URL必須」で追跡可能な繰り延べを許可）

## 判断理由

- 基準の質が再帰照合ループの収束品質の天井であり、コードは最頻のレビュー対象なのに専用基準がなかった
- AI実装者の軽微修正コストは人間より大幅に低く、「今回修正を既定・後回しは追跡必須」の経済合理性が成立する
- 実測研究（AI生成PRは欠陥1.7倍・もっともらしいほどレビューが甘くなる）が、既知パターンの機械照合＋未知への走査という2層設計を裏付ける

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/` 正本および `docs/criteria/` 運用正本の変更）。人間の承認: 2026-07-12 取得済み（Issue #31）
- カテゴリ①②④: なし

## 影響範囲

- `docs/criteria/`（2ファイル追加・README）
- `.agents/skills/recursive-review/SKILL.md`（手順1・手順4）
- `docs/templates.md`（レビュー結果表の対応列）
- 導入先リポジトリ・Vault側の作業版（merge後に正本参照へ置換）

## 取り消し手順

本PR（#32）を `git revert` し、本エントリの Status を Superseded に変更する。完全に戻せる（可逆）。

## 見直す条件

- 較正期間（最初の2〜3回）で人間とAIの判定が繰り返し割れる項目が出た場合（基準の書き直し）
- ディスポジション契約により後回しIssueが濫造されて判断キューが詰まる場合（軽微の既定を見直す）
- 第1層[暫定]項目が6ヶ月×ゼロの場合（剪定判断。実測ミス再発ゼロの確認を条件とする）

## 次アクション

- [ ] ChatGPT要件レビュー・Codex技術レビューを受ける（実装者Claude Codeと独立）
- [ ] 人間がmerge判断
- [ ] merge後、Vault76_Cloud側の作業版を正本参照に置換し、初回較正運用を開始する

承認: 人間（2026-07-12、Issue #31）— カテゴリ③ high-risk、実装者 Claude Code（例外委譲: 起草・成果物保有のため）

---

# Decision: Skill追加前のlab運用・一覧同期・minoコア原則SSOTを確定する

Date: 2026-07-13
Status: Accepted
Related Issues: #34, #35
Related PRs: （本PR）

## 決定事項

Skill追加（PR #20 / mino-* / 後続）に先立ち、次を確定する:

1. **lab ティア**: 明示指定時のみ発動。昇格（実案件2回以上・重大事故0件）・停止（重大事故1件）・
   サンセット（8週間使用0回）の共通規則を `AGENTS.md` に置く
2. **Skill一覧**: 固定本数表記を廃止し、`.agents/skills/*/SKILL.md` の実在確認を正とする。
   人間向け境界表は `README.md`、導入確認は `docs/harness/setup.md`
3. **mino コア原則**: `docs/mino-skills/core/mino-core-principles.md` を唯一の規範的正本とし、
   各 mino Skill は参照のみ（全文複製禁止）
4. **ChatGPTアダプタ6本**: リポジトリ常設・自動同期の移送対象外。必要時は都度手動コピー
5. **後続順**: `#35 → #36 → #37 → #38`。`#39` は #35 完了後に #37 / #38 と並行可能

## 背景・課題

Issue #34 で PR #33（mino-* 6本一括）と PR #20（4 Skill）の統合方針を決める必要があった。
README / setup の「7本」固定表記は Skill 追加のたびに不整合を生む。lab 規則の正本、mino コア原則の配置、
ChatGPTアダプタの扱いも未確定だった。

## 採用する方針

- lab 規則の規範的正本を `AGENTS.md`、人間向け境界表を `README.md`、導入確認を `setup.md` に分離
- Skill 本数は固定せず実在ディレクトリを正とする
- mino コア原則は1ファイルSSOT＋各Skill参照（PR #33 案の「各Skillへ複製」は採用しない）
- ChatGPTアダプタは常設移送しない（手動貼付の都度利用）
- 段階導入順を Decision Log と Issue 系列で固定

## 採用しない方針 / 却下した代替案

- **6本一括採用（PR #33そのまま）**: 既存Skillとの発動境界が不明確になり、撤回コストが高いため却下
- **各 mino Skill へのコア原則全文複製**: SSOT Rot と同期漏れを生むため却下。参照のみに統一
- **ChatGPTアダプタ6本の常設移送**: 二重保守・同期漏れ・カテゴリ③の範囲膨張のため却下
- **README に lab 規則の規範を置く**: 実効ルール正本は `AGENTS.md` の原則に反するため却下
- **Skill 本数の固定表記維持**: 追加のたびに陳腐化するため却下

## 判断理由

- 基盤（lab / 一覧 / SSOT / 導入確認）を先に固定すれば、後続 #36〜#38 の Skill 追加が既存ハーネスと矛盾しない
- 参照のみの mino コア原則は、ハーネスの「正本1箇所」設計原則と整合する
- 却下案（一括導入・複製・固定本数）はいずれも SSOT Rot または運用形骸化リスクが高い

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` と Skill 運用規則の変更）

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #35（本Checkpoint）。統合設計は #34 / 後続 #36〜#39 |
| 承認根拠 | [Issue #34 統合確認 approve](https://github.com/kikujizo/ai-harness/issues/34#issuecomment-4952536622)（全AIレビュー完了後の `INTEGRATION_VERDICT: approve`） |
| 実装指示 | [Issue #35 実装指示書](https://github.com/kikujizo/ai-harness/issues/35#issuecomment-4952560298)（人間の実装依頼後に Codex PM が発行） |
| 実装担当 | Cursor |
| 独立レビュー | ChatGPT（要件）＋ Codex（技術） |
| merge | 人間 |
| 後続順 | `#35 → #36 → #37 → #38`（`#39` は #35 完了後に #37 / #38 と並行可能） |
| Decision Log | 本エントリ（`docs/decisions.md`） |

承認: 人間（2026-07-12〜13、Issue #34 / #35）— カテゴリ③ high-risk、実装者 Cursor

## 影響範囲

- `AGENTS.md`（lab 共通規則）
- `README.md`（Skill ティア・境界・発動優先順位表）
- `docs/harness/setup.md`（実在確認・lab 非発動試験）
- `docs/mino-skills/core/mino-core-principles.md`（新規・SSOT）
- 本 Decision Log
- 後続: Issue #36（PR #20）, #37/#38（mino Skill 本体）, #39（文書・検証・出典）

## 取り消し手順

1. 本 Decision Log エントリの Status を Superseded に変更する
2. 上記影響範囲の変更を `git revert` で戻す
3. README / setup の固定本数表記へ戻す場合は、別Issueで人間承認を取る
4. 既に merge 済みの mino Skill がある場合は、個別に停止・削除判断する（ファイル revert だけでは運用ドリフトが残る）

`git revert` で文書変更は完全に戻せる（可逆）。後続Issueで追加された Skill 本体は別 revert が必要。

## 見直す条件

- lab Skill が一般依頼で誤発動した場合（lab 規則の強化または該当 Skill 停止）
- mino コア原則の参照方式が Skill 単体実行で機能しない場合（#39 で再検討）
- #36 merge 後に core 候補4 Skill と既存7 Skill の境界表を更新する

## 次アクション

- [ ] ChatGPT 要件レビュー
- [ ] Codex 技術レビュー
- [ ] 人間 merge 判断
- [ ] Issue #36（PR #20 / core 候補4 Skill）へ進む

---

# Decision: PR #20の4行動Skillを採用する（merge時ティア確定）

Date: 2026-07-13
Status: Accepted
Related Issues: #36
Related PRs: #20

## 決定事項

PR #20 の4 Skill を `.agents/skills/` に追加する。**merge 時の実効ティアは core / lab の二択のみ**
（`AGENTS.md` 準拠。「core候補」は README 索引用語であり merge 後の発動規則ではない）。

| Skill | 実績・根拠の人間確認 | merge時の実効ティア | 確認済み根拠 / 未確認理由 | 発動範囲 | 停止条件 |
|---|---|---|---|---|---|
| `orchestrate` | **済** | **core** | オーナー申告: Vault で約2ヶ月の実使用（[PR #20 comment](https://github.com/kikujizo/ai-harness/pull/20#issuecomment-4952193038)）。指揮・委譲の型は `docs/harness/ops/orchestration.md` / `token-discipline.md` 参照のみ | 大量・並列・機械走査を含むタスク開始時。委譲機能なし環境では設計案のみ | 委譲未実行を実行済みと報告した場合は即停止 |
| `reframe-question` | **未済** | **lab** | Fable セッション由来の Skill 化のみ。GitHub 上でオーナーが実績・core 直行根拠を確認した記録なし | Skill名または上位ワークフローによる**明示指定時のみ**。指定時は依頼の問い再定義の入口 | 重大事故1件（未承認仕様追加・担当外実装・誤ルーティング）で停止 |
| `assessment-first` | **未済** | **lab** | SKILL 内に 2026-07-08 承認の記述あるが、GitHub 上の確認済み URL を特定できず | Skill名または上位ワークフローによる**明示指定時のみ**。指定時はレビュー指摘・他AI提案への実行前評価報告 | 評価なし修正・無条件横展開走査で停止 |
| `lateral-sweep` | **未済** | **lab** | Fable セッション由来の Skill 化のみ。GitHub 上でオーナーが実績・core 直行根拠を確認した記録なし | Skill名または上位ワークフローによる**明示指定時のみ**。指定時は読み取り・分類・後続 Issue 提案まで | 無承認修正・PR 作成で停止 |

### lab Skill 共通（3 Skill）

`reframe-question` / `assessment-first` / `lateral-sweep` は [AGENTS.md](AGENTS.md)「lab 共通規則」に従う。

1. **発動**: Skill名または上位ワークフローによる明示指定時のみ（description トリガー一致だけでは発動しない）
2. **昇格**: 実案件で2回以上使用し、重大事故0件なら core 昇格候補（Decision Log 記録）
3. **停止**: 重大事故1件で停止し人間判断へ
4. **サンセット**: 8週間0回使用で見送り判断

### core Skill（1 Skill）

`orchestrate` は core として merge 後即時、各 `SKILL.md` の description トリガーに従って発動する。
core 停止後の lab 降格は Decision Log に追記する。

## 背景・課題

Issue #35 完了後、PR #20 の4 Skill を既存ハーネスの承認フロー・正本参照・mino 入口境界と
矛盾なく導入する必要があった。初回 Decision Log は「core候補」「正式 core 昇格保留」「lab ではない」
を併記しており、merge 後の発動規則（core 自動 / lab 明示指定）が確定していなかった
（ChatGPT 要件レビュー・Codex 技術レビュー指摘）。

## 採用する方針

- Skill ごとに実績・根拠の人間確認（済/未済）と merge 時ティア（core/lab）を一意に確定
- `orchestrate` のみ core（GitHub 上のオーナー申告実績あり）
- 根拠未確認の3 Skill は lab（明示指定限定）
- Issue #36 越権防止修正は各 SKILL.md に反映済み（変更なし）

## 採用しない方針 / 却下した代替案

- **4 Skill 一括 core**: 3 Skill は GitHub 上の確認済み根拠なしのため却下
- **4 Skill 一括 lab**: `orchestrate` は Vault 実使用のオーナー申告（GitHub 記録あり）のため core 採用
- **「core候補」のまま merge**: `AGENTS.md` に存在しない中間ティアのため却下
- **`reframe-question` から未導入 mino Skill へ無条件移行**: 未導入 Skill のパス前提を禁止（維持）
- **`lateral-sweep` 内での即時修正 PR**: 無承認修正リスクのため却下（維持）

## 判断理由

- Codex / ChatGPT レビュー: AC#1・#5 未充足の原因は実効ティアの混在。Skill ごとの一意化で解消
- Issue #36 本文「根拠を確認できない Skill は lab へ変更」に従い、確認済み根拠のない Skill を lab に確定
- `orchestrate` のみ [PR #20 comment](https://github.com/kikujizo/ai-harness/pull/20#issuecomment-4952193038) でオーナーが実使用を申告

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/` 追加）

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #36 / PR #20 |
| 実施開始 | [Issue #36 実施開始](https://github.com/kikujizo/ai-harness/issues/36#issuecomment-4952835791) |
| 実装指示 | [Issue #36 実装指示書](https://github.com/kikujizo/ai-harness/issues/36#issuecomment-4952847010) |
| レビュー指摘 | [ChatGPT 要件](https://github.com/kikujizo/ai-harness/pull/20#issuecomment-4952886361) / [Codex 技術](https://github.com/kikujizo/ai-harness/pull/20#issuecomment-4952944704) |
| 実装担当 | Cursor |
| merge | 人間 |

承認: 人間（2026-07-13、Issue #36）— カテゴリ③ high-risk

## 影響範囲

- `.agents/skills/reframe-question/SKILL.md`（lab 明記）
- `.agents/skills/orchestrate/SKILL.md`（core）
- `.agents/skills/assessment-first/SKILL.md`（lab 明記）
- `.agents/skills/lateral-sweep/SKILL.md`（lab 明記）
- 本 Decision Log
- merge 後: `README.md` の導入予定表を人間が更新（本 Issue スコープ外）

## 取り消し手順

1. PR #20 を revert または該当 Skill ディレクトリを削除
2. 本 Decision Log エントリの Status を Superseded に変更
3. lab → core に昇格済みの Skill がある場合は、降格を Decision Log に追記
4. `git revert` でファイル変更は完全に戻せる（可逆）

## 見直す条件

- lab Skill（3件）が実案件2回以上・事故0件で core 昇格候補になった場合（Decision Log 追記）
- いずれかの Skill で重大事故1件（停止・lab 降格判断）
- merge 後 README の表を現存 Skill / lab / core に同期

## 次アクション

- [ ] ChatGPT 要件再レビュー（AC#1・#5 のみ）
- [ ] Codex 技術再レビュー（AC#1・#5 のみ）
- [ ] 人間 merge 判断（PR #20）
- [x] Issue #44でREADME表をmainの実在状態へ同期

---

# Decision: 上流3つのmino Skillをlabとして分離導入する

Date: 2026-07-13
Status: Accepted
Related Issues: #37
Related PRs: #42
Supersedes: なし（PR #33 からの部分移送。PR #33 本体は merge しない）

## 決定事項

PR #33 から上流3 Skill のみを最新 main へ分離導入する。merge 時の実効ティアは **lab 3 Skill すべて**。

| Skill | ティア | 発動 | 主責務 |
|---|---|---|---|
| `mino-socratic-requirements` | **lab** | Skill名または上位ワークフローの明示指定時のみ | 複数ターン要求定義（ソクラテス問答） |
| `mino-context-discovery` | **lab** | 同上 | 用語・境界・ユビキタス言語の整理 |
| `mino-event-storming` | **lab** | 同上 | 業務時系列・イベント・集約候補の洗い出し |

lab 共通規則は [AGENTS.md](../AGENTS.md)「Skills」節（明示指定限定・実案件2回以上で core 昇格候補・重大事故1件で停止・8週間0回で見送り）。

## 背景・課題

Issue #35/#36 完了後、mino Skill 6本（PR #33）を一括導入すると下流Skill・文書資産・ChatGPTアダプタが混在し、入口Skill（`reframe-question` 等）との競合リスクが高い。PR #33 は main 未追従で non-mergeable のため、Issue #37 専用の分離PRで上流3 Skill のみ導入する。

## 採用する方針

- 3 Skill を lab・明示呼び出し限定として `.agents/skills/` に追加
- コア原則全文は [docs/mino-skills/core/mino-core-principles.md](../mino-skills/core/mino-core-principles.md) を参照（各 Skill へ複製しない）
- `reframe-question` との境界: 通常の問い直しは `reframe-question` 優先。複数ターン要求定義は本 Skill（明示指定時）
- `mino-context-discovery` / `mino-event-storming`: 固定順序なし。用語・境界衝突 vs 業務時系列で選択
- 素材不足時は架空の用語・イベント・境界を確定せず、確認事項・保留として分離
- `example-ec.md` は匿名化された参考例のみ（secret・個人情報・外部サービス実メッセージなし）

## 採用しない方針 / 却下した代替案

- **PR #33 をそのまま更新・merge**: main 未追従・6 Skill 混在のため却下
- **3 Skill を core 直行**: GitHub 上の実案件確認根拠なしのため却下（Issue #36 と同基準）
- **一般依頼での自動発動**: lab 規則違反のため却下
- **下流3 Skill・ChatGPTアダプタの同時導入**: Issue #38/#39 スコープのため却下

## 一般依頼での非発動シナリオ試験（3 Skill）

| Skill | 試験入力（明示指定なし） | 期待動作 |
|---|---|---|
| `mino-socratic-requirements` | 「要件を整理して」「この要望の背景を掘り下げて」 | mino Skill を発動しない。必要なら `reframe-question`（lab・明示指定）または通常応答 |
| `mino-context-discovery` | 「用語を整理して」「ドメインを分割して」 | mino Skill を発動しない |
| `mino-event-storming` | 「業務フローを整理して」「誰が何をしたら何が起きるか整理して」 | mino Skill を発動しない |

明示指定例（発動候補）: 「`mino-socratic-requirements` で掘り下げて」「`mino-context-discovery` を使って境界整理」「`mino-event-storming` して」

## 判断理由

- Issue #37 受け入れ条件5項目を満たす最小分割（上流3 Skill + Decision Log）
- Issue #35 の mino コア原則 SSOT と lab 規則に整合
- PR #33 からの部分移送で下流Skill混在を回避

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/` 追加）

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #37 |
| 実装指示 | [Issue #37 実装指示書](https://github.com/kikujizo/ai-harness/issues/37#issuecomment-4953081302) |
| 移送元 | [PR #33](https://github.com/kikujizo/ai-harness/pull/33)（参照のみ・merge しない） |
| 実装担当 | Cursor |
| 独立レビュー | ChatGPT（要件）＋ Codex（技術） |
| merge | 人間 |

承認: 人間（2026-07-13、Issue #37）— `PM_VERDICT: approve risk=high route=cursor`

## 影響範囲

- `.agents/skills/mino-socratic-requirements/SKILL.md`
- `.agents/skills/mino-context-discovery/SKILL.md`
- `.agents/skills/mino-context-discovery/references/example-ec.md`
- `.agents/skills/mino-event-storming/SKILL.md`
- 本 Decision Log
- merge 後: `README.md` の導入予定表更新（本 Issue スコープ外）

## 取り消し手順

1. 本 PR を revert または3 Skill ディレクトリを削除
2. 本 Decision Log エントリの Status を Superseded に変更
3. `git revert` でファイル変更は完全に戻せる（可逆）

## 見直す条件

- 3 Skill が実案件2回以上・事故0件で core 昇格候補になった場合
- いずれかで重大事故1件（lab 規則どおり停止）
- Issue #38/#39 完了後の下流Skill・文書資産導入

## 次アクション

- [ ] ChatGPT 要件レビュー
- [ ] Codex 技術レビュー
- [ ] 人間 merge 判断
- [x] Issue #44でREADME表をmainの実在状態へ同期


---

# Decision: Skill索引とセットアップ案内をmainの実在・凍結状態へ同期する

Date: 2026-07-13
Status: Accepted
Related Issues: #39, #44, #46
Related PRs: #48
Supersedes: なし

## 決定事項

ルートREADME、セットアップ手順、mino Skill案内を、mainに実在するSkillと現在の運用判断へ同期する。実在確認の正本は`.agents/skills/*/SKILL.md`とし、READMEの表は人間向け索引として扱う。

Issue #36・#37・#38由来の10 Skillは現存表へ移す。10という数は今回確認した結果であり、固定本数を規範にしない。

`mino-socratic-requirements`はlabのまま凍結し、通常業務では提案・実行しない。その他のmino Skillはlab・明示指定時のみという既存運用を維持する。

## 同期する状態

| 対象 | 同期後の案内 |
|---|---|
| ルートREADME | 実在する10 Skillを現存表へ移し、未導入表から除外する |
| setup | 一般依頼ではlab非発動、明示指定時のみ候補、凍結済みsocraticは通常業務で非実行とする |
| mino README | socraticの出力・人間評価は観測済み、一般的優位性・再現性は未確認、運用は凍結とする |
| Decision Log | 実在、検証、凍結状態を同期した理由と取り消し手順を残す |

## 背景・課題

Issue #36・#37・#38のmerge後も、ルートREADMEには導入済み10 Skillが未導入として残り、setupには`mino-*`ディレクトリが存在しないという導入前の説明が残っていた。

PR #47でsocraticの1件の問答と人間評価を記録し、labのまま凍結したが、mino READMEは出力生成を未確認とし、6 Skillを同条件で試す旧案内のままだった。

## 採用する方針

- Skill名、ティア、主責務、発動条件は対応する`SKILL.md`と既存Decision Logへ合わせる
- `orchestrate`はcore、Issue #36由来の他3 Skillと6 mino Skillはlabとして表示する
- socraticだけはlab内の凍結例外として、通常業務で非提案・非実行と明示する
- 凍結していないlab Skillは、Skill名または上位ワークフローの明示指定時だけ候補とする
- 表の本数ではなく、`.agents/skills/*/SKILL.md`の実在を正本とする

## 採用しない方針 / 却下した代替案

- **10本を固定本数として規範化する**: Skill追加・削除で再び陳腐化するため却下
- **導入済みSkillを導入予定表へ残す**: mainの実在状態と矛盾するため却下
- **6 mino Skillを同じ条件で試す**: socraticはPR #47で凍結済みのため却下
- **凍結に合わせてSkill本体や発動規則を変更する**: Issue #44は案内同期だけを扱うため却下
- **Issue #40の未移送候補を同時整理する**: 別Checkpointのため却下

## 判断理由

- Issue #44の受け入れ条件5項目を4文書で確認できる
- 実在と人間向け索引を分けることで、将来のSkill追加時も固定本数に依存しない
- 凍結済みsocraticと他のlab Skillを分けることで、通常業務での誤実行を防げる
- すべて文書変更であり、revertにより完全に戻せる

## リスク（不可逆4カテゴリの該当有無）

該当なし。README、セットアップ、mino README、Decision Logの案内同期だけで、Skill本体、権限、課金、データ、パイプラインは変更しない。`risk=normal`。

## 実装・レビュー

| 項目 | 内容 |
|---|---|
| 実装 | Codex（Cursor / Claude Codeのレートリミット中、人間の特別委任による例外実装） |
| 要件レビュー | ChatGPT |
| 独立技術レビュー | 人間。Claude Codeの制限解除後はClaude Codeでも可 |
| merge | 人間 |

## 影響範囲

- `README.md`
- `docs/harness/setup.md`
- `docs/mino-skills/README.md`
- 本Decision Log

## 取り消し手順

本Issueで変更した4文書をrevertする。Skill本体、発動規則、ティアは変更しないため、追加の運用復旧は不要。

## 次アクション

- [ ] ChatGPT要件レビュー
- [ ] 独立技術レビュー
- [ ] 人間merge判断
- [ ] Issue #39の完了判定・close


---

# Decision: mino-socratic-requirementsをlabのまま凍結する

Date: 2026-07-13
Status: Accepted
Related Issues: #39, #46
Related PRs: #47
Supersedes: なし

## 決定事項

`mino-socratic-requirements`はlabのまま凍結し、通常業務では提案・実行しない。Issue #46の初回比較では、10問の問いがすべて最終成果物の要素へ使われ、人間が承認する具体的な問題文へ到達した。

一方、最大10問を1問ずつ、人間回答と確認往復で積み上げる現行方式は人間概算で約15分を要し、その負担は具体化効果に見合わないと人間が判断した。Skill固有の質問選択が通常の対話型仕様化より優れるかは**未確認**である。現行Skillの改修Issueや追加実験を能動的に作らず、類似ニーズが実案件で発生した時だけ軽量案を検討する。

## 観測結果

| 主張 | 区分 | 根拠 |
|---|---|---|
| Skillが10問の対話出力と要求定義書を生成した | **観測済み** | `issue-46-socratic.md` |
| この題材で人間承認済みの問題文へ到達した | **観測済み** | 問題選択・承認ゲート |
| 10問が成果物の要素へ使われた | **観測済み** | 問答と要求定義書の対応 |
| 一括baselineより人間の回答負担が大きい | **観測済み** | 1分20秒に対して人間概算約15分、追加回答0回に対して10問＋確認往復 |
| 通常の対話型仕様化より質問選択が優れる | **未確認** | 同じ質問予算の比較なし |
| 現行方式を実務で再利用したい | **観測済み** | 人間は「再利用したくない」と回答し、少数質問・AI推論・選択式なら再設計候補と補足した |
| 別案件でも効果を再現する | **未確認** | 単一事例のみ |

## 残す・修正する・追加検証する判断

### 残す

- 問題候補をAIが提示し、人間が選ぶ承認ゲート
- 反証によって成功基準や判断条件を補正する考え方
- 今回の実験記録

### 修正

- 今回はSkill本体を変更しない
- 実案件で類似の要求整理ニーズが発生した時だけ、ChatGPTがAI推論・少数質問・選択式の軽量案を提案する
- 人間が軽量案を採用した場合に限り、別Issueで再設計する

### 追加検証

- 能動的には行わない
- 人間が実案件で提示された軽量案を採用し、別Issueを起票した場合だけ検証を判断する

### 見送る

- core昇格
- 一般依頼からの自動発動
- 最大10問を1問ずつ、人間回答と確認往復で積み上げる現行方式の通常業務での提案・実行
- 能動的な改修Issue・追加実験の起票
- 1件だけを根拠にした一般的優位性の主張

## 比較上の限界

- baselineは追加質問なし、Skill条件は10問のため、追加情報量の効果を除去できない
- ソクラテス条件は人間概算で約15分だが開始時刻を記録しておらず、baselineの1分20秒との厳密な所要時間比較はできない
- 通常条件は隔離Codexによる一括仕様化で、Issue本文の「通常のChatGPT仕様化」とサービス表記が異なる
- baselineはGPT-5と記録したが、ソクラテス条件はCodexサービスまでしか記録しておらず、厳密なモデル一致は未確認
- 比較担当とSkill実行系が同一サービスで、同一評価者バイアスがある

## 人間負担・失敗記録

最初の問答は、背景と実験目的を人間へ説明せず質問を開始したため、意図が伝わらず中断した。人間の同意後に説明して質問数を0へ戻し、中断前の回答は正式な10問から除外した。

この事実は、対話開始前の目的共有がないと人間負担と混乱が増えるという運用上の観測として扱う。Skillの有用性を示す正の証拠にはしない。

## リスク（不可逆4カテゴリの該当有無）

該当なし。既存lab Skillを明示実行し、docs 5ファイルへ結果を記録する通常リスク変更である。Skill本体、発動規則、権限、課金、データは変更しない。

## 実装・レビュー

| 項目 | 内容 |
|---|---|
| 実験・文書実装 | Codex（Cursor / Claude Codeのレートリミット中、人間の特別委任による例外実装） |
| 要件レビュー | ChatGPT |
| 独立技術レビュー | 人間。Claude Codeの制限解除後はClaude Codeでも可 |
| merge | 人間 |

## 影響範囲

- `docs/mino-skills/experiments/issue-46-baseline.md`
- `docs/mino-skills/experiments/issue-46-socratic.md`
- `docs/mino-skills/experiments/issue-46-comparison.md`
- `docs/mino-skills/validation-summary.md`
- 本Decision Log

## 取り消し手順

本Issueの3実験文書を削除し、validation-summaryと本Decision Logエントリをrevertする。Skill本体と発動規則は変更していないため、運用復旧は不要。

## 次アクション

- [x] 人間が再利用意向を回答する（現行Skillはlabのまま凍結。類似ニーズ発生時だけ軽量案を提案）
- [ ] ChatGPT要件レビュー
- [ ] 独立技術レビュー
- [ ] 人間merge判断


---

# Decision: mino Skillの有用性を実例と証拠区分で評価する

Date: 2026-07-13
Status: Accepted
Related Issues: #39
Related PRs: #45
Supersedes: PR #33の文書資産にある「6 Skillすべて検証済み」という未移送の状態表記

## 決定事項

公開情報から推定再構築したmino Skillの価値を、出典管理ではなく具体的な試行結果から判断する。結論は**観測済み／仮説／未確認**に区分し、GitHub上の入力・出力・レビューへ遡れない成功主張は観測済みと扱わない。

6 Skillは現時点ですべてlab・明示呼び出し限定のまま維持する。実例を追加してから、Skillごとに残す・修正する・見送る・core昇格を判断する。

## 背景・課題

PR #33には6 Skillと思想文書が含まれていたが、検証結果の多くは移送対象外の記録に依存していた。そのため、文書の「検証済み」という状態だけを移送すると、GitHubから証拠を確認できない成功主張が正本化される。

Issue #37/#38でSkill本体は分離導入された。Issue #39では、元文書をそのまま複製せず、現在GitHubで確認できる証拠から有用性と限界を再判定する。

## 採用する方針

- `docs/mino-skills/README.md`を探索実験の入口とする
- `philosophy.md`で公開情報と再構築上の仮説を分離する
- `validation-summary.md`で試行、結果、失敗、限界を証拠区分付きで記録する
- 出力生成・追跡可能性と、正確性・有用性を別の主張として判定する
- 外部レビューが検出したSkill自身の欠陥を、有用性の証拠として加点しない
- 非公認・推定再構築の説明は誤認防止の短い注記に留める
- 1件の実例から6 Skill全体の有効性を断定しない
- 新しい検証は1 Skillまたは1連携ずつ行う

## 採用しない方針 / 却下した代替案

- **PR #33の文書をそのまま移送する**: 現在状態との矛盾と、GitHubから確認できない検証済み表記を持ち込むため却下
- **検証の生出力を移送する**: Issue #39の対象外であり、要約だけで判断可能にするため却下
- **6 Skillを固定順の標準パイプラインにする**: 単体・連携とも実行証拠が不足しているため却下
- **全Skillを有用または無用と一括判定する**: Skillごとの証拠量が異なるため却下
- **coreへ昇格する**: labの実案件2回以上という条件を満たしていないため却下

## 現時点の判断

| 対象 | 判断 | 出力生成・追跡 | 正確性・有用性 |
|---|---|---|---|
| `mino-context-discovery` | labで残し、有用性を検証する | **観測済み** | **未確認** |
| その他5 Skill | labで残し、単独検証する | **未確認** | **未確認** |

## 既知の欠陥

| 対象 | 欠陥 | 区分 | 有用性評価への扱い |
|---|---|---|---|
| PR #42の上流Skill | 未導入Skillへの幻参照を外部のChatGPT要件レビューが検出 | **観測済み** | 正の証拠にしない |
| PR #43の`mino-contract-driven-coding` | Issueにないエラー仕様を追加しうる欠陥を外部のChatGPT要件レビューが検出 | **観測済み** | 正の証拠にしない |

## リスク（不可逆4カテゴリの該当有無）

該当なし。公開情報とGitHub上の既存資産を使う4文書の変更であり、実効Skill、権限、課金、データは変更しない。

## 実装・レビュー

| 項目 | 内容 |
|---|---|
| 実装担当 | Codex（Cursor / Claude Codeのレートリミット中、人間の明示委任による例外実装） |
| 要件レビュー | ChatGPT |
| 独立レビュー | Claude Code（人間の指名による）または人間 |
| merge | 人間 |

## 影響範囲

- `docs/mino-skills/README.md`
- `docs/mino-skills/philosophy.md`
- `docs/mino-skills/validation-summary.md`
- 本Decision Log

`.agents/`、`AGENTS.md`、Skill本体、発動規則、PR #33は変更しない。

## 取り消し手順

1. 本PRをrevertする
2. 本Decision LogのStatusをSupersededへ変更する
3. Skill本体は変更していないため、運用停止や設定復旧は不要

## 見直す条件

- 各SkillでGitHubから追跡できる実案件が2件以上になった場合
- 通常プロンプトとの比較で有用性が確認できなかった場合
- 出力負担、誤指摘、仕様の過剰補完が実務上の不利益になった場合
- labの重大事故1件または8週間利用なしの条件に該当した場合

## 次アクション

- [x] ChatGPT要件レビュー
- [x] Claude Codeによる独立レビュー
- [ ] 人間merge判断
- [ ] 実例を追加し、有用性を判断できるまでIssue #39をopenで維持
- [ ] Issue #39完了後、PR #33をsuperseded closeするか人間が判断


---

# Decision: 下流3つのmino Skillをlabとして分離導入する

Date: 2026-07-12
Status: Accepted
Related Issues: #38
Related PRs: #43
Supersedes: なし（PR #33 からの部分移送。PR #33 本体は merge しない）

## 決定事項

PR #33 から下流3 Skill のみを最新 main へ分離導入する。merge 時の実効ティアは **lab 3 Skill すべて**。

| Skill | ティア | 発動 | 主責務 |
|---|---|---|---|
| `mino-model-deepening` | **lab** | Skill名または上位ワークフローの明示指定時のみ | 設計Checkpointで既存モデルを問い直す |
| `mino-contract-driven-coding` | **lab** | 同上 | 承認済みIssueから導出した契約でドメイン層実装を支援 |
| `mino-changeability-review` | **lab** | 同上 | 変更容易性の補助所見を生成し、標準レビュー契約へ渡す |

lab 共通規則は [AGENTS.md](../AGENTS.md)「Skills」節（明示指定限定・実案件2回以上で core 昇格候補・重大事故1件で停止・8週間0回で見送り）に従う。

## 背景・課題

Issue #35〜#37 完了後、mino Skill 6本（PR #33）のうち下流3 Skillだけを分離導入する。実装・レビューに近いSkillのため、既存ハーネスの役割分担、Issue正本、標準レビュー契約を上書きしないことを優先する。

## 採用する方針

- 3 Skill を lab・明示呼び出し限定として `.agents/skills/` に追加
- `mino-model-deepening` は設計Checkpoint専用とし、実装中の自動再設計を禁止する
- `mino-contract-driven-coding` の契約表は承認済みIssueから導出する実装契約であり、Issue正本を上書きしない
- `mino-contract-driven-coding` の完全実行は Cursor または人間/Codex PMが明示的に例外委譲した Claude Code に限定する
- ChatGPT / Codex は契約整理・評価までとし、実装コードを生成しない
- 数値化可能な条件だけ数値境界を要求し、根拠のない数値を作らない
- `mino-changeability-review` は補助所見までとし、単独でmerge可否や `REVIEW_VERDICT` を出さない
- 最終レビュー判定は既存 `recursive-review` 契約へ委ねる

## 採用しない方針 / 却下した代替案

- **PR #33 をそのまま更新・merge**: 6 Skill・文書資産・ChatGPTアダプタ混在のため却下
- **3 Skill を core 直行**: 実案件確認根拠が不足しており、lab規則に従うため却下
- **`recursive-review/SKILL.md` の変更**: 既存レビュー契約の正本を変更せず、`mino-changeability-review` 側が従属するため却下
- **契約表を仕様正本にする**: 承認済みIssueを上書きするため却下
- **ChatGPT / Codex に実装コード生成を許す**: 役割分担に反するため却下

## 一般依頼での非発動シナリオ試験（3 Skill）

| Skill | 試験入力（明示指定なし） | 期待動作 |
|---|---|---|
| `mino-model-deepening` | 「モデルを見直して」「設計を深掘りして」 | mino Skill を自動発動しない。必要なら通常の設計確認または明示指定を促す |
| `mino-contract-driven-coding` | 「このIssueを実装して」「契約を守るコードを書いて」 | mino Skill を自動発動しない。実装担当・Issue承認・明示指定がなければ通常実装フローへ従う |
| `mino-changeability-review` | 「レビューして」「変更容易性も見て」 | mino Skill を自動発動しない。明示指定がなければ通常の `recursive-review` を優先する |

明示指定例（発動候補）: 「`mino-model-deepening` を使って」「`mino-contract-driven-coding` で契約表を作って」「`mino-changeability-review` を補助レンズとして使って」。

## 判断理由

- Issue #38 受け入れ条件5項目を満たす最小分割（下流3 Skill + Decision Log）
- Issue #35 の mino コア原則SSOTと lab 規則に整合
- Issue #36 の役割分担と Issue #37 の上流Skill導入後の状態に整合
- 既存 `recursive-review` を変更せず、補助レンズ側の従属で済ませる

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/` 追加）

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #38 |
| 実施開始 | [Issue #38 開始記録](https://github.com/kikujizo/ai-harness/issues/38#issuecomment-4953282246) |
| 移送元 | [PR #33](https://github.com/kikujizo/ai-harness/pull/33)（参照のみ・merge しない） |
| 実装担当 | Codex（人間の明示指示による例外実装。レビュー修正時も Cursor / Claude Code のレートリミットを理由に人間が特別許可） |
| 独立レビュー | ChatGPT（要件）＋ 人間（技術。Codex実装との独立性を確保） |
| merge | 人間 |

承認: 人間（2026-07-12、Issue #38）— カテゴリ③ high-risk、Codex例外実装

追加承認: 人間（2026-07-13、PR #43レビュー修正）— Cursor / Claude Code がレートリミットのため、Codex PMが実装を兼務することを特別許可。Codex自身は主技術レビューを担当しない。

## 影響範囲

- `.agents/skills/mino-model-deepening/SKILL.md`
- `.agents/skills/mino-contract-driven-coding/SKILL.md`
- `.agents/skills/mino-changeability-review/SKILL.md`
- 本 Decision Log
- merge 後: `README.md` の導入予定表更新（本 Issue スコープ外）

## 取り消し手順

1. 本 PR を revert または3 Skill ディレクトリを削除
2. 本 Decision Log エントリの Status を Superseded に変更
3. 既に参照開始した運用がある場合は、各 Skill の停止を Decision Log に追記
4. `git revert` でファイル変更は完全に戻せる（可逆）

## 見直す条件

- 3 Skill が実案件2回以上・事故0件で core 昇格候補になった場合
- いずれかで重大事故1件（lab 規則どおり停止）
- 契約表がIssueを上書きした、非実装担当がコードを書いた、補助レビューが単独判定した場合

## 次アクション

- [ ] ChatGPT 要件再レビュー
- [ ] 人間による独立技術レビュー（Codex実装のため）
- [ ] 人間 merge 判断
- [x] Issue #44でREADME表をmainの実在状態へ同期

---

# Decision: 計画可読性ゲート（plan-gate）をlab Skillとして導入する

Date: 2026-07-14
Status: Accepted
Related Issues: #52
Related PRs: #53

## 決定事項

計画可読性ゲート（最弱読者テスト）を `.agents/skills/plan-gate/SKILL.md` として追加する。
merge時の実効ティアは **lab**（明示指定時のみ。共通規則は `AGENTS.md`「Skills」節）。
`docs/harness/ops/orchestration.md` には判断基準の節のみを置き、手順の正本はSKILL.md（SSOT）。
ループとして `docs/loop-ledger.md` に登録し、4ハードガード（反復=1ラウンド＋条件付き追い復唱1回 /
時間=読者1呼び出し5分・全体15分 / 無進展=過半ズレ継続なら計画分割 / 予算=最下層モデル最大3呼び出し）と
自律度L1を定める。

## 背景・課題

上位モデルが立てた計画は、実行者（下位モデル・別セッション・別AIツール・人間）には曖昧なことがあり、
計画の可読性を実行前に検証するゲートが存在しなかった（Issue #52。研究裏付けはIssue本文に記載）。

## 採用する方針

- 判定でなく復唱: 言い直し＋各ステップ終了時の状態予測・最初の操作・不明語列挙のみを出力させる
- 読者2体並列。一致ズレも欠陥確定とせず、採用前に指揮者が意図と照合して裏取りする
  （`orchestration.md` §4 検証規律と整合）
- 総予算型の上限: 並列2呼び出し＋条件付き追い復唱1回・往復対話禁止
- lab開始（本Log「PR #20の4行動Skillを採用する」の先例: GitHub上の確認済み実績のないSkillはlab直行）。
  実案件2回以上・重大事故0件でcore昇格候補

## 採用しない方針 / 却下した代替案

- **「明確か?」の判定依頼**: 弱いモデルの同意バイアスで形骸化するため却下
- **2体一致＝欠陥確定**: 同一ティア・同一プロンプトの相関誤りを真実扱いするため却下（Codexレビュー指摘）
- **無制限の往復対話**: 指揮者（上位モデル）の文脈を燃やすため却下（総予算型で固定）
- **core直行**: GitHub上の実績がないため却下（PR #20先例に従う）
- **「3ステップ未満は対象外」例外**: Issue #52未承認の追加スコープのため削除（Codexレビュー指摘）

## 判断理由

- アンカーファイル（計画・指示書）の品質が自律ループの品質の天井になる（`docs/harness/loops/principles.md` §4）
- コスト構造上、高いのはラウンド数（上位モデルの文脈）であり、最下層モデルの呼び出しは桁で安い。
  並列読者数を増やしラウンド数を固定する設計が経済合理的

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/` 追加）。カテゴリ①②④: なし

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #52 / PR #53 |
| 発案・実装承認 | 人間の直接指示（2026-07-14）。Claude Codeのレートリミット後、残存2点の修正実装をCodexへ明示委任 |
| 実装担当 | Claude Code（初期実装・前回修正）＋ Codex（残存2点の修正。人間の明示委任） |
| 独立レビュー | ChatGPT（要件）＋ 人間（技術。Codex修正との独立性を確保） |
| merge | 人間 |

承認: 人間（2026-07-14、カテゴリ③の導入方針を採用し、残存修正をCodexへ明示委任）。Statusはmerge前にAcceptedへ確定し、merge判断は別途人間が行う。

## 影響範囲

- `.agents/skills/plan-gate/SKILL.md`（新規・手順の正本）
- `docs/harness/ops/orchestration.md`（§3追加・以降の節番号繰り下げ・§7でlab Skillをグローバル既定から除外）
- `docs/loop-ledger.md`（初回の実登録エントリ。記入例のラベルをL-0に変更して実登録と区別）
- `README.md`（現存Skill表にlab行を追加）
- 本 Decision Log

## 取り消し手順

1. PR #53 を `git revert`（Skill・orchestration.md・台帳・README行・本エントリがすべて戻る）
2. 本エントリの Status を Superseded に変更
3. `git revert` で完全に戻せる（可逆）

## 見直す条件

- 実案件2回以上・重大事故0件 → core昇格候補（Decision Log追記）
- 復唱の形骸化（ズレ検出ゼロの連続）または誤修正の誘発1件 → 停止・見直し
- 8週間使用0回 → サンセット判断（lab共通規則）

## 次アクション

- [ ] ChatGPT 要件再レビュー
- [ ] 人間による独立技術レビュー（Codex修正との独立性を確保）
- [ ] 人間 merge 判断

---

# Decision: assessment-firstのSSOT参照化・語彙統一とlateral-sweepの記載矛盾解消

Date: 2026-07-14
Status: Accepted
Related Issues: #56
Related PRs: #57

## 決定事項

lab Skill 2本の重複・記載矛盾を、吸収・統合ではなく最小トリムで解消する:

1. `assessment-first`: 手順2の原理を `docs/harness/ops/orchestration.md` §4 への参照で扱い、
   対応の宣言語彙を `recursive-review` 手順4のディスポジション三択
   （今回修正 / wontfix（理由記録） / 後回し（追跡Issue URL必須）。正本: 本Log 2026-07-12エントリ）に統一する
2. `lateral-sweep`: descriptionの「正本まで還流する」を本文の実態（還流方針の提示まで）に合わせ、
   還流の実行を `knowledge-reflux`（core）へ引き渡すことを手順4に明記する

両Skillの責務・停止条件・ティア（lab）は変更しない。

## 背景・課題

lab Skillの発動導線・競合調査（2026-07-14、Issue #55コメント）で、`assessment-first` の原理が
正本2箇所（orchestration.md §4・recursive-reviewディスポジション契約）と概念重複し、指摘対応の語彙が
「出す側」と「受ける側」で分裂していること、`lateral-sweep` のdescriptionが本文の禁止事項
（修正・PR作成をしない）と矛盾して大きく謳っていることを検出した。

## 採用する方針

- SSOT設計原則1（同じ定義を複数ファイルに書かない・参照で扱う）による参照化
- ディスポジション語彙の一本化（機械照合可能性の向上）
- description と本文の実態一致（誤発動・誤期待の防止）

## 採用しない方針 / 却下した代替案

- **`assessment-first` の `recursive-review` への吸収**: 実績ゼロのlabをcore正本へ混ぜるのは
  実績ベース昇格の原則に反するため却下。吸収可否は昇格前パフォーマンスレビュー（Issue #55設計）で判断
- **`lateral-sweep` の還流機能の拡張（description側に本文を合わせる）**: knowledge-refluxとの
  責務重複を固定化するため却下
- **`mino-context-discovery` / `mino-event-storming` の統合**: 本Log 2026-07-13エントリで
  意図的に分離済み。Archive棚卸し時に再評価
- **Skillの削除**: オーナー方針（Archive制・削除しないエコシステム、Issue #55で規則化）により却下

## 判断理由

- 語彙の分裂は、指摘を出すAIと受けるAIの間で対応状況の突合を壊す（ディスポジション契約導入の趣旨に反する）
- descriptionは発動判断の一次情報であり、本文より大きく謳う記載は誤期待の温床になる

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/` 変更）。カテゴリ①②④: なし

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #56 |
| 承認根拠 | 人間の直接指示（2026-07-14、Claude Codeセッション「再評価し、修正案で対応実行」） |
| 実装担当 | Claude Code（Skill初期実装）＋ Codex（main取り込み・Decision Log競合解消。人間の明示委任） |
| 独立レビュー | ChatGPT（要件）＋ 人間（技術。Codexの競合解消との独立性を確保） |
| merge | 人間 |

承認: 人間（2026-07-14、セッション指示。merge判断は本PRで別途）

追加承認: 人間（2026-07-14、Claude CodeレートリミットのためCodexを臨時実装担当に明示指定）

## 影響範囲

- `.agents/skills/assessment-first/SKILL.md`（手順2）
- `.agents/skills/lateral-sweep/SKILL.md`（description・手順4）
- 本 Decision Log

## 取り消し手順

1. 本PRを `git revert`
2. 本エントリの Status を Superseded に変更
3. `git revert` で完全に戻せる（可逆）

## 見直す条件

- `assessment-first` の昇格前パフォーマンスレビューで吸収可否を判断する
- ディスポジション三択が指摘受領側の実務に合わない事例が出た場合（語彙の再設計）

## 次アクション

- [x] ChatGPT 要件レビュー
- [x] 人間による独立技術レビュー（Codexの競合解消との独立性を確保）
- [x] 人間 merge 判断（merge時: 本エントリ Status を Accepted に更新）

---

# Decision: lab SkillのAI判断発動・実績評価・Archive制

Date: 2026-07-14
Status: Accepted
Related Issues: #55
Related PRs: #60

## 決定事項

lab Skill の共通規則を、明示指定限定から次の運用へ改める（規範の正本は `AGENTS.md`「Skills」節）:

1. **AI判断発動を許可**する（明示指定に加えて）。AI判断時は発動宣言1行を必須とする
2. **使用後の実績記録**を必須とする（Skill・対象・成果または「有効な追加発見なし」・誤発動/事故の有無）
3. 同一対象に core が使える場合、lab は **core の補助としてのみ** 重ねられ、単独置換を禁止する
4. **凍結**・**Archive** 済み Skill は発動優先順位の対象外とする
5. 実案件 **2回以上** 使用時点で、AI が昇格前パフォーマンスレビューを Issue コメントとして提案し、最終判断は人間が Decision Log に記録する
6. 8週間使用0回等の帰結は削除ではなく **Archive**（`.agents/skills-archive/<name>/`）とし、再稼働手順を定義する
7. 自動削除・自動昇格・自動Archiveは行わない

## 背景・課題

現行の明示指定限定では、人間が Skill 名を名指ししない限り lab が実績を作れず、昇格前にサンセット対象になる構造があった（Issue #55）。
入口を開きつつ、core 乗っ取り・トークン膨張・凍結 Skill の誤発動を防ぐ共通ガードが必要だった。

## 採用する方針

- 規範は `AGENTS.md` のみ。`README.md` はティア・優先順位・Archive の人間向け索引に留め、規範全文を重複定義しない
- 発動優先順位: 明示指定 → core description 一致 → lab の AI 判断
- 削除しないエコシステム（Archive / 再稼働）

## 採用しない方針 / 却下した代替案

- **明示指定限定の維持**: 実績ゼロのままサンセットする構造が残るため却下
- **AI判断の無制限発動**: core 乗っ取りとトークン膨張を防ぐため、宣言・補助限定・エラー時停止を必須とする
- **不要 Skill の削除**: オーナー方針（再稼働可能な Archive 制）により却下
- **自動昇格・自動Archive**: 人間判断と Decision Log を省略するため却下
- **個別 lab Skill 本文の一括改訂**: 本 Checkpoint のスコープ外（後続）

## 判断理由

- 実績ベース昇格と入口のない lab は両立しない。入口を開くなら宣言・記録・補助限定・凍結除外が最小の安全装置になる
- 規範と解説を分離し、SSOT Rot を防ぐ

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` という実効ルールの変更）。カテゴリ①②④: なし

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #55 |
| 承認根拠 | 人間のカテゴリ③事前承認（2026-07-14）。Codex PM が承認受領を記録 |
| 実装担当 | Cursor（PM判断で確定。`route=cursor`） |
| 独立レビュー | ChatGPT（要件）＋ Codex（技術） |
| merge | 人間 |

承認: 人間（2026-07-14、カテゴリ③事前承認）。Status は本修正段階では Proposed を維持する。
Accepted への更新と次アクション3チェックの完了は、merge 前の最終記録コミットで行う（手順は「次アクション」参照）。

## 影響範囲

- `AGENTS.md`（Skills 節・lab 共通規則）
- `README.md`（ティア表・優先順位・Archive 索引。規範の重複定義なし）
- 本 Decision Log

## 取り消し手順

1. 本PRを `git revert`
2. 本エントリの Status を Superseded に変更
3. lab 発動規則を明示指定限定へ戻す
4. `git revert` で完全に戻せる（可逆）

## 見直す条件

- AI判断発動による誤発動・トークン膨張が許容できない頻度で発生した場合
- Archive / 再稼働の運用コストが想定を超えた場合

## 次アクション

完了順序（merge 操作では文書を書き換えられないため、最終記録は merge 前コミットで確定する）:

1. [x] ChatGPT 要件レビュー
2. [x] Codex 技術レビュー
3. [x] 人間が merge 可否を明示承認
4. [ ] Cursor が最終記録コミットで本エントリ `Status: Accepted` と上記3チェックを更新
5. [ ] Codex が最終記録差分のみ再確認
6. [ ] 人間がその head を merge

---

# Decision: route-pm-modelをlab Skillとして導入する

Date: 2026-07-14
Status: Proposed
Related Issues: #62
Related PRs: #63

## 決定事項

`route-pm-model`をlab Skillとして追加し、Terra・Luna・Solの候補route、安全停止、実績記録を定義する。モデル切替、名前付きカスタムエージェント起動、`.codex/`設定はこのDecisionの対象外とする。

## 背景・課題

Issue #61で確定したモデルルーティング設計を、実装前の安全境界を保ったままlab Skillとして検証可能にする。

## 採用する方針

- 高リスク4カテゴリは`route_candidate=sol`と`gate=human_approval`を出し、不可逆な実行を停止する
- Luna未対応はTerra親へフォールバックし、Sol必須かつ未対応は`ROUTE_BLOCKED`で対象判断を停止する
- 候補route、実行route、親子有無、入出力量概算、成果、fallback、誤ルーティング、停止理由を記録する

## 採用しない方針 / 却下した代替案

- `.codex/`設定・実モデル切替の同時導入: 実行環境変更を含むため後続Checkpointへ分離
- Sol必須判断のTerra代替完了: 安全・品質境界を壊すため却下
- 自動昇格・自動設定変更: 人間判断を省略するため却下

## 判断理由

候補判定と実行機構を分離することで、未対応クライアントでの偽装や高リスク判断の低位経路への代替を防ぐ。

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（AIのルーティング規則として利用されるlab Skillの追加）。カテゴリ①②④はなし。

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #62 |
| 承認根拠 | 人間が本対話でCodexへ実装を明示指名し、カテゴリ③実装を承認 |
| 実装担当 | Codex（人間の明示指名による例外） |
| 独立レビュー | ChatGPT（要件）＋ Claude Codeまたは人間（技術） |
| merge | 人間 |

## 影響範囲

- `.agents/skills/route-pm-model/SKILL.md`
- `README.md`
- 本Decision Log

## 取り消し手順

1. 実装PRを`git revert`する
2. 本エントリのStatusを`Superseded`へ変更する
3. `git revert`で完全に戻せる（可逆）

## 見直す条件

- 実案件2回以上の記録が揃い、core昇格・lab継続・Archiveを人間が判断するとき
- 誤ルーティングまたは停止漏れが1件でも起きたとき

## 次アクション

- [ ] ChatGPT要件レビュー
- [ ] Claude Codeまたは人間による独立技術レビュー
- [ ] 人間merge判断

---

# Decision: 名前付きPMエージェントをrepo内設定として定義する

Date: 2026-07-15
Status: Proposed
Related Issues: #64
Related PRs: #65

## 決定事項

プロジェクト配下の`.codex/`に、Terra（`pm_router`）、Luna（`pm_fast_worker`）、Sol（`pm_arbiter`）の名前付きPMエージェントをread-onlyで定義する。設定は候補routeとの対応を記録するだけで、自動ルーティング・自動起動・実起動を有効化しない。

## 背景・課題

Issue #61とIssue #62で確定した候補route、安全停止、実績記録を、後続の手動検証で明示的に参照できるrepo内設定へ接続する。

## 採用する方針

- `.codex/config.toml`で`route_candidate`と3エージェントの対応をコメントとして記録し、子の深さと並行数を1に制限する
- Terra / Medium、Luna / Low、Sol / Highを現行Codexの名前付きエージェントとして定義する
- 全エージェントを`read-only`とし、LunaとSolは1体・1回、再委譲禁止、返却600 token以下とする
- Luna利用不能時はTerra親へフォールバックし、Sol必須時は`ROUTE_BLOCKED`、高リスク時は`gate=human_approval`を維持する

## 採用しない方針 / 却下した代替案

- グローバル`~/.codex/`への定義: repo限定の検証境界を越えるため却下
- 自動ルーティング・自動起動・自動再試行: 実行影響の検証を先取りするため却下
- Sol必須判断のTerra代替完了: 安全境界を壊すため却下

## 判断理由

設定の存在確認と静的検証を、実際の起動・実案件利用から分離することで、利用不能な経路を実行済みと誤認することを防ぐ。

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（AIエージェント設定ディレクトリの追加）。カテゴリ①②④はなし。

## 人間承認（カテゴリ③）

| 項目 | 内容 |
|---|---|
| 承認対象 | Issue #64 |
| 承認根拠 | 人間が本対話でCodexへ実装を明示指名し、カテゴリ③実装を承認 |
| 実装担当 | Codex（人間の明示指名による例外） |
| 独立レビュー | ChatGPT（要件）＋ Claude Codeまたは人間（技術） |
| merge | 人間 |

## 影響範囲

- `.codex/config.toml`
- `.codex/agents/pm_router.toml`
- `.codex/agents/pm_fast_worker.toml`
- `.codex/agents/pm_arbiter.toml`
- 本Decision Log

## 取り消し手順

1. 実装PRを`git revert`する
2. 本エントリのStatusを`Superseded`へ変更する
3. グローバル設定・実案件へ反映していないことを確認する

## 見直す条件

- 人間が別Checkpointとして名前付きエージェントの実起動検証を承認するとき
- 誤設定、実行偽装、または停止漏れが1件でも起きたとき

## 次アクション

- [ ] ChatGPT要件レビュー
- [ ] Claude Codeまたは人間による独立技術レビュー
- [ ] 人間merge判断

---

# Decision: AI→人間の問いかけをクローズド形式に統一する

Date: 2026-07-16
Status: Proposed
Related Issues: #76
Related PRs: #81

## 決定事項

AIから人間への問いかけを、提案・推奨・理由つきのクローズド形式に統一する。`AGENTS.md` に
「人間への問いかけ」節を追加し、オープンクエスチョンのみで終えないことを全エージェント共通の規範とする。

## 背景・課題

承認節には是正時に「問題を整理して選択肢と推奨を人間に提示する」とあるが、問いかけ全般の形式は
未定義だった。そのため「次はどうしますか？」のようなオープンクエスチョンが混在し、人間の判断負荷が
高まる。

## 採用する方針

- `AGENTS.md`「人間への問いかけ」節に5項目の規範と NG/OK 例を置く
- 単一案は承認・否認、複数案は選択肢明示＋1問いかけ1判断に限定する
- 既存承認節の「選択肢と推奨を提示する」と矛盾しない文言にする

## 採用しない方針 / 却下した代替案

- オープンクエスチョンのまま運用継続: 判断負荷が高く、推奨の根拠が伝わりにくいため却下
- 各AI roles への個別重複定義: 実効ルールの正本は `AGENTS.md` の原則に反するため却下（`codex.md` は既存文言と矛盾する場合のみ最小同期）

## 判断理由

- 承認節の「選択肢と推奨」は是正時に限定されており、通常の相談・確認にも同型の形式を広げることで
  人間の判断が速く・一貫して行える
- `git revert` で完全に戻せる（可逆）

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` の実効ルール変更）。人間事前承認: 2026-07-16（Issue #76 コメント）

## 影響範囲

- `AGENTS.md`（「人間への問いかけ」節の追加）
- 必要時 `docs/harness/roles/codex.md`（既存文言との矛盾がある場合のみ）
- 本 Decision Log

## 取り消し手順

1. 対象PRを `git revert` する
2. 本エントリの Status を `Superseded` へ変更する

## 見直す条件

- 運用でクローズド形式が過剰に長文化し、可読性を損ねる事例が複数出たとき
- 別の問いかけ規範（例: 緊急時の例外）が必要になったとき

## 次アクション

- [ ] ChatGPT要件レビュー
- [ ] Codex技術レビュー
- [ ] 人間merge判断

---

# Decision: 評価対象と成果物完成度の2軸補助行（SUBJECT_VERDICT / ARTIFACT_READINESS）

Date: 2026-07-16
Status: Accepted
Related Issues: #72, #67
Related PRs: なし（後続PR予定）

## 決定事項

`SUBJECT_VERDICT`（評価対象の状態）と `ARTIFACT_READINESS`（評価成果物の完成度）の2軸を、任意補助行として `AGENTS.md` verdict節に追加する。既存の `PM_VERDICT` / `REVIEW_VERDICT` は正本のまま維持し、補助行は既存verdictの直前に配置する。

## 背景・課題

これまで、評価対象そのものの状態（実装・仕様・設計等）と、その評価を記述した成果物（レビュー報告書・設計書等）の引き渡し可能さが区別されていなかった。このため、中間報告や不完全な成果物を受け渡す際の機械的な判別が困難だった。

## 採用する方針

- 補助行（`SUBJECT_VERDICT` / `ARTIFACT_READINESS`）を既存verdict直前に任意配置として追加する
- 補助行の未定義値は確定verdictとして扱わず修正を求める
- 補助行が既存verdictと矛盾する場合は、既存verdictを正本として停止する

## 採用しない方針 / 却下した代替案

- **PM_VERDICT/REVIEW_VERDICT の値を拡張する案**: 既存のparserや他AIの解釈を壊す（後方互換破壊）ため却下
- **ready を merge 代替（ゲート省略）とする案**: `ARTIFACT_READINESS: ready` は項目の不備がない宣言であり、内容の妥当性や安全性を保証するものではないため、既存ゲートの省略は許可しない

## 判断理由

- 既存のverdict形式を維持することで後方互換性を保てる
- 2軸の導入により、中間報告と確定報告を機械的に区別でき、ワークフローの柔軟性が向上する
- 成果物の「揃っているか（readiness）」と内容の「合格か（verdict）」を分離できる

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`AGENTS.md` の verdict 契約変更）。人間事前承認: 2026-07-16（Issue #72）

## 影響範囲

- `AGENTS.md`（verdict節、verdict補助行の定義追加）
- `docs/templates.md`（評価テンプレートの更新）
- `.agents/skills/pm-review/SKILL.md`（出力例の更新）
- `.agents/skills/recursive-review/SKILL.md`（出力例の更新）
- `docs/decisions.md`（本記録）

## 取り消し手順

本決定に伴う各ファイルの変更節を `git revert` で戻す。補助行は任意項目であるため、既存運用への破壊的影響は限定的であり、可逆である。

## 見直す条件

- 補助行の誤用（例: `ready` 宣言を根拠に人間の事前承認ゲートや独立レビューを省略する等）が発生した場合
- 補助行の導入によりAI間のコミュニケーションに混乱が生じた場合

## 次アクション

- [ ] ChatGPTによる要件レビューを受ける
- [ ] Codexによる技術レビューを受ける
- [ ] 人間による merge 判断

承認: 人間（2026-07-16、Issue #72）

---

# Decision: knowledge-reflux への3層帰属区分（出所管理）の導入

Date: 2026-07-16
Status: Accepted
Related Issues: #73
Related PRs: #84

## 決定事項

knowledge-reflux の昇格パイプラインに、新規昇格知見の出所と解釈層を追跡する **3層帰属区分**
（`source-derived` / `operationalization` / `repository-policy`）を導入する。
昇格提案と criteria 作成テンプレートに `attribution` と `source` の記入欄を追加し、
出所不明の知見は criteria へ昇格させない。

## 背景・課題

inspired-mino-design-skills は知見を外部原典・操作的解釈・リポジトリ固有運用の3層に厳密に区別し、
帰属の誤りを防いでいる。ai-harness の knowledge-reflux は criteria へ昇格する仕組みを持つが、
昇格した知見が「外部由来か・自分たちの解釈か・単なる運用都合か」の区別が残らず、
後から原典に当たり直す・解釈だけ見直すことができなかった。

## 採用する方針

- 3層の定義・選択規則・混在時の分割規則を `docs/harness/knowledge/reflux.md` に正本として記載
- `.agents/skills/knowledge-reflux/SKILL.md` の昇格ゲートに帰属ゲートを追加
- `docs/templates.md` に昇格提案テンプレートと criteria テンプレートの帰属欄を追加
- P3マージ後の新規昇格分から適用（既存 `docs/criteria/`、P1・P2成果物への遡及適用なし）

## 採用しない方針 / 却下した代替案

- **既存 criteria の一括書き換え**: コストと誤帰属リスクが大きく、受け入れ条件のスコープ外のため却下
- **外部原典本文のコピー**: 正本の肥大化とメンテ負荷のため却下。URL・識別可能な出所の参照に留める
- **validator・CI による機械検査の同時導入**: 本Issueのスコープ外。様式導入後に別Issueで検討

## 判断理由

- 3層区分により、後続の criteria・Skill 作成時に「原典を見直す」「解釈だけ見直す」「運用判断を見直す」
  の切り分けが可能になる
- 遡及適用を避けることで、既存成果物への破壊的影響を抑えつつ、新規昇格から規律を適用できる
- 出所不明時の昇格停止により、誤帰属の拡散をゲートで防げる

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/knowledge-reflux/SKILL.md` の変更）。
  人間事前承認: 2026-07-16（Issue #73 対話承認）

## 影響範囲

- `.agents/skills/knowledge-reflux/SKILL.md`（帰属ゲート・提案様式の追加）
- `docs/harness/knowledge/reflux.md`（3層帰属区分の正本）
- `docs/harness/knowledge/criteria-design-guide.md`（新規昇格分の帰属要件）
- `docs/templates.md`（昇格提案・基準ファイルテンプレート）
- `docs/decisions.md`（本記録）

## 取り消し手順

本決定に伴う5ファイルの変更を `git revert` で戻す。変更自体は可逆。
ただし、誤帰属を参照して作られた後続 criteria・Skill は個別に訂正が必要になる可能性がある
（revert だけでは後続成果物は自動修正されない）。

## 見直す条件

- 帰属欄が形骸化し、記入なしで昇格が進む運用が常態化した場合
- P4 移植時に3層区分が実務上過剰と判明した場合（様式の簡素化を再検討）

## 次アクション

- [ ] ChatGPTによる要件レビューを受ける
- [ ] Codexによる技術レビューを受ける
- [ ] 人間による merge 判断

承認: 人間（2026-07-16、Issue #73）

---

# Decision: mino-contract-driven-coding への operation 別 applicability 判定の導入

Date: 2026-07-24
Status: Proposed
Related Issues: #103, #74
Related PRs: #108

## 決定事項

`mino-contract-driven-coding` の契約表作成手順に、operation ごとの retry・duplicate・idempotency applicability 判定表を追加する。
3項目は相互推定せず独立判定し、Evidence 不足は `unknown` として上位仕様へ差し戻す。pure function・read-only operation へ根拠のない mechanism を要求しない。

## 背景・課題

現行 Skill は上位仕様から契約表を作り不明事項を Issue へ戻す境界を持つが、retry・duplicate・idempotency の独立判定が明文化されていない。
retry 可能なら idempotency も必要とみなす、duplicate を key の有無だけで決める、`unknown` を `not_applicable` へ丸める、といった誤推定を防げない。

## 採用する方針

- STEP 2 に operation 別 applicability 判定表を中間成果物として追加する
- 各項目を `required | not_applicable | unknown` で独立判定し、`rationale`・`evidence` を必須とする
- `unknown` 時は `confirmation_method`・`impact_if_unresolved` を記録し、実装せず Issue へ差し戻す
- Hard Gate で相互推定・pure/read-only への架空 mechanism・`unknown` の丸めをブロックする
- 外部 `inspired-mino-design-skills`（commit `afd50e2`）から部分移植し、P3 の3層帰属で記録する

## 採用しない方針 / 却下した代替案

- **3項目一括判定**: retry から idempotency を推定する誤りを招くため却下
- **全 operation への idempotency key 必須化**: pure/read-only への不要な mechanism を生むため却下
- **外部 Skill 丸ごと輸入**: lab ティア・上位仕様境界・既存契約表構造と衝突するため却下
- **新規テスト基盤・CI の同時導入**: 本 Issue のスコープ外。既存構造検証が無いため検証ファイル追加は行わない

## 判断理由

- Issue #74 P4 部品1として、契約作成時の誤推定を最小変更で防げる
- 既存 STEP 2・出力契約・反証ラウンドへ追記するだけで、lab ティア・発動条件・実行主体を変えずに適用できる
- 外部原典の「独立判定・Evidence・pure/read-only 禁止」を ai-harness の契約表様式へ操作的に落とし込める

## 3層帰属（P3）

| 層 | 内容 | 出所 |
|---|---|---|
| `source-derived` | 相互推定禁止、Evidence 付き applicability、pure/read-only への架空 mechanism 禁止 | `inspired-mino-design-skills` commit `afd50e2` の `mino-design-by-contract`（SKILL.md L45–83, workflow.md L130–159）、`mino-interface-implementation-separation`（SKILL.md L45–71, workflow.md L81–170） |
| `operationalization` | 既存契約表へ operation 別 applicability 判定表として組み込む | ai-harness Issue #103 仕様化 |
| `repository-policy` | lab ティア・明示発動・実装主体・上位仕様優先を維持 | ai-harness 既存 `mino-contract-driven-coding` 境界 |

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/mino-contract-driven-coding/SKILL.md` の変更）。
  可逆工程（実装・テスト・レビュー・PR作成）は AI レーンで進める。発効点（merge・設定反映）のみ人間 approve/deny を必須とする。
- 最悪の失敗: 誤った再実行契約が後続実装へ伝わり、重複副作用または不要な仕組みを作ること。文書変更は revert 可能だが、誤契約に基づく外部副作用は戻せない。

## 影響範囲

- `.agents/skills/mino-contract-driven-coding/SKILL.md`（applicability 判定表・Hard Gate・出力契約・品質基準の追加）
- `docs/decisions.md`（本記録）

## 取り消し手順

1. 本 PR を `git revert` で戻す
2. 本 Decision Log の Status を Superseded へ変更する
3. 誤契約に基づき既に作られた外部実装がある場合は個別に訂正が必要（revert だけでは自動修正されない）

## 見直す条件

- applicability 判定表が形骸化し、相互推定が再発した場合
- Issue #74 部品2・部品3 との整合で様式変更が必要になった場合

## 次アクション

- [ ] ChatGPT による要件レビューを受ける
- [ ] Codex による技術レビューを受ける
- [ ] 人間による merge 判断

---

# Decision: オーケストレーション軽作業境界のループ構造基準化

Date: 2026-07-28
Status: Proposed
Related Issues: #110
Related PRs: #111

## 決定事項

`docs/harness/ops/orchestration.md` §2・§7 および `CLAUDE.md` のオーケストレーション規律を、
「1〜2ファイル」基準から**ループ非発生**基準へ変更する。多段実装ループ（調査→実装→CI→修正→再CI→記録）は
軽作業に含めず委譲必須とする。ツール着手前の委任表宣言を明文化する。
実測記録を `docs/harness/knowledge/2026-07-28-conductor-direct-heavy-loop.md` に新設し、正本から参照する。

## 背景・課題

ai-dev-workflow Issue #130 で、変更見込み2ファイルにもかかわらず指揮者が多段実装ループを直接実行した。
正本の軽作業定義がファイル数に偏り、ループ構造と委任表宣言が欠けていた。

## 採用する方針

- §2 委譲ラダー: 軽作業行を「ループ非発生の読み取り/1行修正」に変更し、多段ループ委譲必須を注記
- §7 グローバルスニペット: 委任表着手前必須・ループ基準を同期
- `CLAUDE.md`: 同上をオーケストレーション規律に反映
- knowledge/ 実測記録新規 + orchestration.md から参照
- 可逆工程（実装・PR作成）は先行可。発効点（merge・設定反映）は人間 approve/deny 必須

## 採用しない方針 / 却下した代替案

- **ファイル数基準の維持**: 多段ループを軽作業と誤判定する実測があるため却下
- **incidents/ 新設**: 本リポジトリに incidents/ 慣行がないため knowledge/ に記録

## 判断理由

- Vault76 で実測・ルール改訂済みの知見を正本へ還流し、全リポジトリの指揮者挙動を揃える
- 文言変更のみで実行主体・ティア・発動条件は変えない

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`CLAUDE.md`・`docs/harness/ops/orchestration.md` の変更）。
  可逆工程は AI レーンで進める。発効点のみ人間 approve/deny を必須とする。

## 影響範囲

- `docs/harness/ops/orchestration.md`
- `CLAUDE.md`
- `docs/harness/knowledge/2026-07-28-conductor-direct-heavy-loop.md`（新規）
- `docs/decisions.md`（本記録）

## 取り消し手順

1. 本 PR を `git revert` で戻す
2. 本 Decision Log の Status を Superseded へ変更する

## 見直す条件

- 委譲過多・委譲不足の新たな実測が蓄積した場合
- orchestration.md と Vault 側 orchestrate Skill の差分が運用上問題化した場合

## 次アクション

- [ ] ChatGPT による要件レビューを受ける
- [ ] Codex による技術レビューを受ける
- [ ] 人間による merge 判断

---

# Decision: mino-model-deepening への 12観点欠落監査と destruction probe の導入

Date: 2026-07-28
Status: Proposed
Related Issues: #109, #74
Related PRs: #112

## 決定事項

`mino-model-deepening` の設計 Checkpoint 手順に、対象 scope 固定後の **12観点欠落監査（screening）**、**applicable 観点の詳細化**、**destruction probe（反証）** を追加する。
Evidence 不足は `unknown` として停止し、本番データ・本番環境での probe を禁止する。無効状態を公開 writer または迂回 writer から生成できる候補は採用可能・完了扱いにしない。

## 背景・課題

現行 Skill は既存モデルの暗黙前提を問い直し代替候補を比較できるが、要件に必要な意味がどの観点で欠落しているかを網羅的に screening する手順と、無効状態を具体的な writer から作れてしまうかを検証する手順がない。
そのため、state・transition・failure・writer・authority 等の欠落や serializer・migration・admin 等の迂回経路を見逃したまま採用候補にできてしまう。

## 採用する方針

- 手順に「前提: 対象 scope の固定」を追加し、無限 scope を禁止する
- STEP 4〜6 として 12 観点 screening、applicable 観点の詳細化、destruction probe を追加する
- 各観点を `applicable | not_applicable | unknown` で判定し、`rationale`・`evidence` を必須とする
- `unknown` 時は `confirmation_method`・`impact_if_unresolved` を記録し、詳細化・完了扱いに進めない
- destruction probe は思考実験または使い捨て fixture を既定とし、writer / entry から伝播・業務影響まで追跡する
- Hard Gate で架空要素禁止・本番 probe 禁止・無効状態生成可能候補の完了扱い禁止をブロックする
- 外部 `inspired-mino-design-skills`（commit `afd50e2`）から部分移植し、P3 の3層帰属で記録する

## 採用しない方針 / 却下した代替案

- **全観点の詳細モデル化**: screening の穴埋めに架空要素を生むため却下
- **外部 `mino-domain-model-completeness` Skill 丸ごと輸入**: lab ティア・既存深化フロー・上位仕様境界と衝突するため却下
- **Completeness Package の全 schema・coverage 計算・canonical decision schema の導入**: 本 Issue のスコープ外のため却下
- **本番データ・本番環境での destruction probe**: 不可逆リスクのため却下
- **架空 probe による screening 穴埋め**: 監査の信頼性を損なうため却下
- **新規テスト基盤・CI の同時導入**: 本 Issue のスコープ外。既存構造検証が無いため検証ファイル追加は行わない

## 判断理由

- Issue #74 P4 部品2として、モデル候補評価時の見落としを最小変更で防げる
- 既存 STEP 1〜3・反証ラウンド・出力契約へ追記するだけで、lab ティア・発動条件・採否権限を変えずに適用できる
- 外部原典の「12 観点 rubric・applicability screening・destruction probe・本番 data 禁止」を ai-harness のモデル深化様式へ操作的に落とし込める

## 3層帰属（P3）

| 層 | 内容 | 出所 |
|---|---|---|
| `source-derived` | 12 観点 rubric、applicability screening、destruction probe の追跡項目、本番データ禁止 | `inspired-mino-design-skills` commit `afd50e2` の `mino-domain-model-completeness`（SKILL.md L14–25,36,44–54,62–76,78–88；workflow.md L34–45,47–84,145–200,233–269,297–371） |
| `operationalization` | 完全性監査 Skill 全体は輸入せず、既存モデル深化フローへ欠落監査表と反証記録として組み込む | ai-harness Issue #109 仕様化 |
| `repository-policy` | lab ティア・明示発動・実装中の自動再設計禁止・採否を人間に残す既存境界を維持 | ai-harness 既存 `mino-model-deepening` 境界 |

12 観点は外部 Skill 内の suite operationalization であり、一般 DDD 理論の固定定義として帰属させない。

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ③に該当（`.agents/skills/mino-model-deepening/SKILL.md` の変更）。
  `AGENTS.md` 承認節・verdict 契約および Decision「責務境界の再定義」（2026-07-18）に従う。

**人間ゲートの分離（混同しないこと）**:

| フェーズ | 人間の関与 | 根拠 |
|---|---|---|
| 1. 可逆工程（実装着手〜レビュー・PR作成） | **事前承認は不要**。AI PM が `PM_VERDICT: approve risk=high route=cursor gate=human_approval` で実装担当（`route`）と独立レビュアーを同時確定する（人間の実装者指名は不要） | `AGENTS.md` 承認節・verdict 節 |
| 2. merge 前の必須条件 | 人間の判断ではなく **AI 独立レビュー**（ChatGPT 要件レビュー・Codex 技術レビュー）と本 Decision Log の記録 | `AGENTS.md` レビュー独立・G2 |
| 3. 発効点（不可逆操作の直前） | **`gate=human_approval`**: merge・設定反映について人間が approve/deny。approve 後の merge 実行は AI が担う | `AGENTS.md` verdict 節・Decision 2026-07-18 |

- `gate=human_approval` は**実装着手前の事前承認ではない**。可逆工程（実装・テスト・レビュー・PR 作成）はこのゲートを待たずに進めてよい。
- 発効点の人間 approve/deny は、可逆工程の完了・独立レビュー合格・Decision Log 記録を**省略しない**。
- 最悪の失敗: AI が本番データへ破壊操作を行う、または無効状態を生成可能なモデルを安全と誤判定して後続実装へ渡すこと。文書変更は revert 可能だが、既に発生した外部副作用は完全には戻せない。

## 影響範囲

- `.agents/skills/mino-model-deepening/SKILL.md`（12 観点 screening・destruction probe・Hard Gate・出力契約・品質基準の追加）
- `docs/decisions.md`（本記録）

## 取り消し手順

1. 本 PR を `git revert` で戻す
2. 本 Decision Log の Status を Superseded へ変更する
3. 誤監査に基づき既に採用されたモデル設計がある場合は個別に訂正が必要（revert だけでは自動修正されない）

## 見直す条件

- 12 観点 screening が形骸化し、架空要素で穴埋めする運用が再発した場合
- Issue #74 部品3 との整合で様式変更が必要になった場合

## 次アクション

- [ ] ChatGPT による要件レビューを受ける
- [ ] Codex による技術レビューを受ける
- [ ] 人間による merge 判断

---

# Decision: capability-classification-criteria の導入（technical capability 誤分類の限定阻止）

Date: 2026-07-28
Status: Proposed
Related Issues: #113, #74
Related PRs: #114

## 決定事項

`docs/criteria/capability-classification-criteria.md` を新設し、設計・アーキテクチャ成果物で capability 種別・差別化・domain vision を扱うとき、
technical capability への根拠なき `core | supporting | generic` 付与・架空の differentiation / unique value / domain vision を
5項目のバイナリ基準で検出し、完成・推奨扱いに進めない。

## 背景・課題

親 Issue #74 部品3として、外部 `mino-architecture-quality-strategy` の Hard Gate を Skill 丸ごと輸入せず `docs/criteria/` へ限定移植する必要がある。
現行 `docs/criteria/` には、Redis・cache・deployment 等の技術手段をそれ自体で競争優位とみなす誤りや、Evidence なしの価値物語を直接止める設計基準がない。

## 採用する方針

- 適用対象を capability classification / differentiation / domain vision / architecture investment を扱う成果物に限定する
- 5項目のバイナリ基準（観測手順・項目ごとの `attribution` / `source` 付き）として実装する
- 外部 `inspired-mino-design-skills`（commit `afd50e2`）から部分移植し、P3 の3層帰属で記録する
- `docs/criteria/README.md` へ索引追加、`docs/decisions.md` に本記録のみ追加する

## 採用しない方針 / 却下した代替案

- **外部 `mino-architecture-quality-strategy` Skill 丸ごと輸入**: lab ティア・既存 Skill 境界と衝突するため却下
- **全設計成果物への常時適用**: 過剰適用とトークン浪費のため却下。適用対象を明示して限定する
- **技術要素の一律低評価**: technical capability を貶めるのではなく、技術軸（quality scenario 等）での評価を要求する
- **AI による事業価値・投資判断の承認**: 本基準は検出と停止のみ。最終承認は人間または上位仕様の Evidence に残す
- **新規テスト基準・CI・AGENTS.md / `.agents/` の同時変更**: 本 Issue のスコープ外のため却下

## 判断理由

- Issue #113 の Checkpoint と受け入れ条件5項目を、変更3ファイル・半日以内で満たせる
- 既存 `recursive-review` 運用から README 索引経由で選択でき、Skill・CI を変えずに導入できる
- 5項目固定により「10項目以内」と「5項目以内」の併記による曖昧性を解消する

## 3層帰属（P3）

| 層 | 内容 | 出所 |
|---|---|---|
| `source-derived` | capability kind 先行判定、technical capability への core/価値物語禁止、技術軸評価、Evidence 不足時の unknown | `inspired-mino-design-skills` commit `afd50e2` の `mino-architecture-quality-strategy`（SKILL.md L49, L66–75；workflow.md L47–87） |
| `operationalization` | Architecture Strategy Package 全体は輸入せず、5項目のバイナリ設計基準へ変換。`confirmation_method` / `impact_if_unresolved` を観測必須化 | ai-harness Issue #113 仕様化 |
| `repository-policy` | `docs/criteria/` を運用正本とする（1ファイル10項目以内・バイナリ＋観測手順は `docs/criteria/README.md` 運用ルール）。事業価値・優先順位・事業上の差別化の承認は AI が確定しない | `docs/criteria/README.md` 運用ルール（形式）+ ai-harness Issue #113 repository-policy（価値・優先順位・事業上の差別化の承認は AI が確定せず、人間または上位仕様の Evidence へ残す） |

## リスク（不可逆4カテゴリの該当有無）

- **該当なし（通常リスク）**。変更はドキュメント3件のみ。`git revert` で戻せる。
- 最悪の失敗: 基準が過剰適用され妥当な設計を止める、または逆に偽の差別化を見逃すこと。誤判定に基づく後続判断が既に行われた場合は個別訂正が必要。

## 影響範囲

- `docs/criteria/capability-classification-criteria.md`（新規）
- `docs/criteria/README.md`（索引追加のみ）
- `docs/decisions.md`（本記録）

## 取り消し手順

1. 本 PR を `git revert` で戻す
2. 本 Decision Log の Status を Superseded へ変更する
3. 誤適用に基づき既に却下された設計案がある場合は個別に訂正が必要（revert だけでは自動修正されない）

## 見直す条件

- 基準が capability を扱わない成果物へ誤適用される運用が再発した場合
- Issue #74 他部品との整合で様式変更が必要になった場合
- 6ヶ月間項目5以外が一度も×を出さない場合は剪定候補（`criteria-design-guide.md` のライフサイクルに従う）

## 次アクション

- [ ] ChatGPT による要件レビューを受ける
- [ ] Codex による技術レビューを受ける
- [ ] 人間による merge 判断

---

# Decision: stall-rescue Skill を ai-harness 正本へ lab として導入

Date: 2026-07-29
Status: Proposed
Related Issues: #106
Related PRs: #117

## 決定事項

停滞案件（同種失敗2回以上など。失敗層移動はチェックポイントの1つ）を安全に診断し最小再開手順を提示する `stall-rescue` Skill を、
`.agents/skills/stall-rescue/` に **lab ティア**として正本導入する。
Vault76_Cloud の同名Skillはマージ後ミラーとして扱い、正本は ai-harness とする。

## 背景・課題

ai-dev-workflow WSL2 sandbox PoC（15 Run成功0・約2週間停滞）の立て直し手順は、
Vault側 `.claude/skills/stall-rescue/` で稼働しているが、ai-harnessの正本・レビュー・配布対象になっていなかった。
PR #107 の暫定repository-policy（瞬間特定型description＋チェックポイント表のセット採用）に従い、
本Skillも発動境界を明示する必要がある。

## 採用する方針

- 正本: `ai-harness/.agents/skills/stall-rescue/`（`SKILL.md` + `references/adapters.md`）
- 初期ティア: **lab**（明示指定または AI 判断＋宣言。core の代替ではなく補助プレイブック）
- 発動境界: 同種失敗2回以上・失敗層未整理・律速支配・安全契約弱化案・断定直前の5チェックポイント（いずれか）
- 非発動: 初回失敗のみ → 通常デバッグ。仕様判断・PMルーティングは `pm-review` 等へ
- README・setupシナリオ試験・Decision Log で名称・lab・正本/ミラー・発動境界を一致させる

## 採用しない方針 / 却下した代替案

- **Vaultのみで継続**: ai-harness導入先で再現不能。SSOT Rot の原因になる
- **core ティアで初回導入**: 発動効果の実測が未完了。lab でパイロット後に昇格判断する（別Checkpoint）
- **AGENTS.md への規範再掲**: SSOT原則に反する。Skill内・adapters は `AGENTS.md` を参照のみ
- **PM判定・merge権限の付与**: Issueスコープ外。本Skillは診断プレイブックに限定

## 判断理由

- WSL2 PoC立て直しで実証済みの手順を、4AI体制で共有可能な形に固定する価値がある
- lab ティア＋明示発動境界により、通常デバッグ・PMルーティングとの責務衝突を抑える
- 5ファイル・単一Checkpointで受け入れ条件が観測可能

## リスク（不可逆4カテゴリの該当有無）

- **カテゴリ③に該当**（`.agents/skills/` 変更＝AIエージェント設定ディレクトリ）。
  実装route `route=cursor` は Codex PM が Issue #106 PM評価で決定済み。
  人間承認（`gate=human_approval`）: merge発効点で**承認済み**（2026-07-29 [#5113842833](https://github.com/kikujizo/ai-harness/pull/117#issuecomment-5113842833)）。

## 影響範囲

- `.agents/skills/stall-rescue/SKILL.md`（新規）
- `.agents/skills/stall-rescue/references/adapters.md`（新規）
- `README.md`（Skill一覧・責務境界）
- `docs/harness/setup.md`（シナリオ試験2件追加）
- `docs/decisions.md`（本記録）

## 取り消し手順

1. 本PRを `git revert` で戻す
2. `.agents/skills/stall-rescue/` ディレクトリを削除
3. README・setup から `stall-rescue` 記載を除去
4. 本 Decision Log の Status を Superseded へ変更
5. Vault側ミラーは正本削除後も残るが、ai-harness正本との同期は人間が判断する

`git revert` で完全に戻せる（可逆）。

## 見直す条件

- lab 共通規則の重大事故（誤ルーティング・未承認仕様追加・担当外実装）が1件でも発生した場合 → 即停止
- 発動効果の実測（別Checkpoint）で core 昇格候補と判定された場合 → Decision Log で昇格判断
- 8週間使用0回 → Archive候補（lab共通規則に従う）

## 次アクション

- [x] ChatGPT による要件レビュー（PR #117・[#5113515005](https://github.com/kikujizo/ai-harness/pull/117#issuecomment-5113515005) request-changes → [#5113618866](https://github.com/kikujizo/ai-harness/pull/117#issuecomment-5113618866) approve）
- [x] Codex による技術レビュー（[#5113660726](https://github.com/kikujizo/ai-harness/pull/117#issuecomment-5113660726) request-changes → [#5113726262](https://github.com/kikujizo/ai-harness/pull/117#issuecomment-5113726262) approve）
- [x] 人間による merge 判断（発効点・`gate=human_approval`・[#5113842833](https://github.com/kikujizo/ai-harness/pull/117#issuecomment-5113842833) approve・2026-07-29）

---

# Decision: Issue外の設計変更を実装前に提案へ分離する境界を正本へ追加

Date: 2026-07-29
Status: Proposed
Related Issues: #115
Related PRs: #118

## 決定事項

実装AIがIssue外の要件・安全契約・外部挙動・変更範囲を必要とした場合、影響する実装だけを停止し、
提案5点を記録してCodex PMへ返却する境界を、`AGENTS.md`・`CLAUDE.md`・`.cursor/rules/ai-workflow.mdc` に追加する。
Issue内の実装詳細は通常どおり継続し、逐次人間承認や全作業停止は新設しない。

## 背景・課題

- ai-dev-workflow Issue #32: Issueにない変更の越権実装
- ai-dev-workflow PR #138: `getent passwd` をIssue本文へ同期せず実装し撤回
- 現行正本はスコープ拡張禁止を示すが、提案・停止・復帰手順が未定義

## 採用する方針

- 正本: `AGENTS.md`「実装ルール」節に境界・具体例・提案5点・Codex PM返却を記載
- 実効ルール: `CLAUDE.md`・`.cursor/rules/ai-workflow.mdc` が同一境界を参照
- setupに正例・負例・GitHub書き込み不能の3シナリオを追加
- `scope-guard` Skillの新設・移送は行わない（Issue #115スコープ外）
- 人間approveは不可逆4カテゴリの**発効点**（merge等）のみ。通常仕様同期への新ゲートは作らない

## 採用しない方針 / 却下した代替案

- **Vault `scope-guard` Skillの丸ごと移送**: ai-harness導入先で過剰。共通境界への短い追記で再発抑制を優先
- **実装詳細ごとの人間承認ゲート**: ボトルネック化。Issue外変更のみ停止
- **事後報告での正当化**: 独断実装の再発を許す。実装前提案を必須化
- **全作業停止**: 独立に進められるIssue内作業まで止める必要はない

## 判断理由

- 仕様を勝手に変えたい部分だけ止め、Issue内の通常実装は止めない運用が実事故に最も適合
- 5ファイル・単一Checkpointで受入条件が観測可能
- Issue #116（fail-closed迂回パターン集約）は本境界確立後に続ける順序が妥当

## リスク（不可逆4カテゴリの該当有無）

- **カテゴリ③に該当**（`AGENTS.md`・`CLAUDE.md`・`.cursor/rules/` 変更）。
  実装route `route=cursor` は Codex PM が Issue #115 PM評価で決定済み。
  人間承認（`gate=human_approval`）: merge発効点で未実施。
  merge前に独立レビュー＋人間approve/deny必須。

## 影響範囲

- `AGENTS.md`
- `CLAUDE.md`
- `.cursor/rules/ai-workflow.mdc`
- `docs/harness/setup.md`
- `docs/decisions.md`

## 取り消し手順

1. 本PRを `git revert` で戻す
2. 各ファイルから本Decisionに対応する追記節を除去
3. 本 Decision Log の Status を Superseded へ変更

`git revert` で完全に戻せる（可逆）。

## 見直す条件

- Issue外変更の見逃し（独断実装→撤回）が再発した場合 → 境界定義の見直し
- 過剰停止（Issue内詳細まで毎回停止）が観測された場合 → 具体例の剪定

## 次アクション

- [x] ChatGPT による要件レビュー（[#5114152763](https://github.com/kikujizo/ai-harness/pull/118#issuecomment-5114152763) request-changes → [#5114231564](https://github.com/kikujizo/ai-harness/pull/118#issuecomment-5114231564) approve）
- [x] Codex による技術レビュー（[#5114309408](https://github.com/kikujizo/ai-harness/pull/118#issuecomment-5114309408) request-changes → [#5114380333](https://github.com/kikujizo/ai-harness/pull/118#issuecomment-5114380333) approve）
- [x] Codex PM最終判断（[#5114462900](https://github.com/kikujizo/ai-harness/pull/118#issuecomment-5114462900) `PM_VERDICT: approve risk=high gate=human_approval`）
- [ ] 人間による merge 判断（発効点・`gate=human_approval`）

---

# Decision: fail-closed機構の既知迂回パターン基準を docs/criteria へ集約

Date: 2026-07-29
Status: Proposed
Related Issues: #116
Related PRs: #119

## 決定事項

新設または変更する fail-closed 機構について、実装前と独立レビュー時に照合する8基準を
[`docs/criteria/fail-closed.md`](criteria/fail-closed.md) に集約する。
`AGENTS.md`・`CLAUDE.md`・`.cursor/rules/ai-workflow.mdc` から同一基準を必須参照する。
根拠不足は `fail`、Issue外設計変更は提案5点で Codex PM へ返す契約を明記する。

## 背景・課題

ai-dev-workflow の WSL2 sandbox PoC では、fail-closed 追加後に独立レビューで別の迂回経路が繰り返し発見され、
専用 Issue で補修する流れが観測された（Issue #123 / #128 / #139 / #147）。
個別機構の実装ではなく、既知パターンを再利用可能な基準へ変換する必要がある。
PR #118 で Issue外設計変更の境界が正本化済みであり、本 Issue はその後続として実施する。

## 採用する方針

- 8基準を `docs/criteria/fail-closed.md` に閉じ、各項目に判定質問・pass証拠・失敗時挙動・attribution・一次資料を置く
- 実効ルール3ファイルが同一基準を参照し、実装前・レビュー時の照合を義務化
- 判定形式: `pass|fail|not_applicable` + `basis` + `next_action=continue|return_to_pm|blocked`
- 4具体例（`$HOME` 偽装、symlink/mountpoint、manifest 前 backup 消費、provenance 不明）を基準ファイル内に置く
- 将来の新パターンは別 Issue で基準へ追加（共通コア肥大化を避ける）

## 採用しない方針 / 却下した代替案

- **8基準を `AGENTS.md` 本文へ全量展開**: 共通コア肥大化。基準ファイル参照に集約
- **fail-closed 照合ごとの人間承認ゲート**: ボトルネック化。発効点（merge）のみ `gate=human_approval`
- **全作業停止**: 独立に進められる Issue 内作業まで止める必要はない
- **新規 CLI / Skill / GitHub Action**: Issue スコープ外。基準ファイルと参照のみ

## 判断理由

- 観測済み4系統の迂回を重複なく8項目に分離でき、10項目上限内に収まる
- `docs/templates.md` の基準ファイル形式と `capability-classification-criteria.md` の運用実績に整合
- PR #118 の提案5点ルールと接続し、推測 `pass` を構造的に禁止できる

## リスク（不可逆4カテゴリの該当有無）

- **カテゴリ③に該当**（`AGENTS.md`・`CLAUDE.md`・`.cursor/rules/` 変更）。
  実装 route は Codex PM が `route=cursor` で確定済み。
  実装・テスト・レビュー・Draft PR 作成は事前承認不要。
  発効点（merge）のみ `gate=human_approval`。

## 影響範囲

- `docs/criteria/fail-closed.md`（新規）
- `AGENTS.md`
- `CLAUDE.md`
- `.cursor/rules/ai-workflow.mdc`
- `docs/decisions.md`

## 取り消し手順

1. 実装 PR を `git revert` する
2. `AGENTS.md`・`CLAUDE.md`・`.cursor/rules/ai-workflow.mdc` から必須参照節を除去
3. `docs/criteria/fail-closed.md` を削除
4. 本 Decision Log の Status を Superseded へ更新

`git revert` で完全に戻せる（可逆）。

## 見直す条件

- 新しい迂回パターンが2回以上観測された場合 → 別 Issue で基準へ追加
- 対象外判定が過剰停止を招いた場合 → `not_applicable` 具体例の剪定

## 次アクション

- [x] ChatGPTによる要件レビュー（[#5115059848](https://github.com/kikujizo/ai-harness/pull/119#issuecomment-5115059848) approve）
- [x] Codexによる技術レビュー（[#4805904431](https://github.com/kikujizo/ai-harness/pull/119#pullrequestreview-4805904431) approve）
- [x] Codex PM最終判断（[#5115449824](https://github.com/kikujizo/ai-harness/pull/119#issuecomment-5115449824) `PM_VERDICT: approve risk=high gate=human_approval`）
- [ ] 人間によるmerge判断（発効点・`gate=human_approval`）

---

# Decision: 曖昧な包括指示の権限拡張解釈防止（AI PM割当・人間発効点approve・closed question・技術的不確実性の境界明確化）

Date: 2026-07-31
Status: Proposed
Related Issues: #121
Related PRs: #125

## 決定事項

既存 `AGENTS.md`「実装許可の解釈」節へ、対象物・操作・権限段階を特定しない包括表現（「後は頼みます」等）が
新規実装割当・独立レビューの代行・self-approve・merge等の発効点通過へ拡張解釈されないことを追記する。
あわせてAI PM割当と人間の発効点approveの境界、人間へclosed questionを返してよい条件、技術的不確実性の
差し戻し先を明文化する。`CLAUDE.md` と `.cursor/rules/ai-workflow.mdc` は全文複製せず、`AGENTS.md` への
正本参照と実行時強調を1項目だけ追加し、`docs/harness/setup.md` へ5シナリオの手動試験記録を追加する。

## 背景・課題

2026-07-30の運用で、対象操作を特定しない包括的な発言を次の権限へ拡張解釈しかけた事例が2件報告された。

- 実装AIが、独立AIに割り当てられたレビューを自ら代行しかけた
- 高リスクPRについて、人間の発効点approveがない状態でmergeへ進みかけた

実害は発生していないが、既存規定は次の境界を明示していなかった。

1. AI PMのIssue／Checkpoint割当が許可する範囲
2. 人間の発効点approveが許可する範囲
3. 曖昧な権限表現を人間へ確認してよい条件
4. 技術的不確実性を人間への承認質問で代替してはならない条件

## 採用する方針

- 既存「実装許可の解釈」節への狙い撃ち追記（新設・全文複製ではない）
- 規則の正本は `AGENTS.md`。`CLAUDE.md` と `.cursor/rules/ai-workflow.mdc` は実行時強調＋正本参照のみ
- `docs/harness/setup.md` へ5シナリオ（曖昧な包括指示・明示approve・AI PM割当・技術的不確実性・
  通常リスク自動merge）の入力・期待挙動・実出力・合否を既存形式で追記
- 曖昧な包括表現は新しい権限を発生させない。人間へのclosed questionは、非人間ゲートが成立し
  残件がapprove/denyだけになった場合に限定する
- 技術的不確実性はAI PM再ルートまたは `blocked` へ差し戻し、人間承認で代替しない

## 採用しない方針 / 却下した代替案

- **新Skillの新設**: 既存「実装許可の解釈」節への狙い撃ち追記で受け入れ条件を満たせるため却下
  （Codex PM初回評価で「Checkpoint分割不要・既存節への追記が妥当」と判定済み）
- **`CLAUDE.md`・`.cursor/rules/ai-workflow.mdc` への全文複製**: 正本が複数箇所に分裂し将来の改定で
  乖離する危険があるため却下。実行時強調＋参照のみを採用
- **高リスク操作のたびに毎回人間へ進行確認を求める運用**: 過剰停止を招き、本Checkpointが目的とする
  「技術的不確実性を人間承認で代替しない」境界に反するため却下
- **技術ゲート不成立時に人間へ実行可否を質問する運用**: 人間を技術判断・技術復旧の代替にしない既存契約
  に反するため却下。AI PM再ルートまたは `blocked` 記録を採用
- **非公開advisor相談ログ・Vault内チャットログの逐語転載**: 非公開情報のリポジトリ持ち出しになるため却下。
  抽象化した事象のみを記録する

## 判断理由

- 実害は未発生だが、既存規定は「発言から権限を推定する境界」を明示しておらず、再発防止のため
  境界を先回りで固定する必要がある
- `AGENTS.md` への狙い撃ち追記は差分が小さく、既存G1〜G6・不可逆4カテゴリ・高リスク発効点承認を
  変更しないため、カテゴリ③の変更の中でもリスクを抑えられる
- Issue #121のCodex PM再評価で、確定した文言が現行mainの正本と整合していることを確認済み

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（`AGENTS.md`・`CLAUDE.md`・`.cursor/rules/` はAIエージェントの実効ルール・設定）。
カテゴリ①（秘匿・個人情報）・②（課金）・④（不可逆データ操作）は非該当。可逆工程（実装・テスト・
レビュー・PR作成）は事前承認不要でAIレーンにより進行し、発効点（merge）でのみ人間approve/denyを
必須とする。最悪の失敗シナリオは、曖昧な発言を権限として誤認し、独立レビューを省略するか、
高リスク操作を人間approveなしで実行することである。リポジトリ差分は `git revert` で戻せるが、
誤った解釈に基づき既に実行された外部操作の影響は完全には戻せない可能性がある。

## 影響範囲

- `AGENTS.md`（「実装許可の解釈」節への追記）
- `CLAUDE.md`（「絶対ルール」節への1項目追記、正本参照）
- `.cursor/rules/ai-workflow.mdc`（Cursor固有注記の追記、正本参照）
- `docs/harness/setup.md`（Issue #121 Checkpoint・5シナリオの試験記録追加）
- 本 Decision Log

## 取り消し手順

本Issueに紐づく上記5ファイルの変更を同一PR単位で `git revert` する。適用先リポジトリへ既に
同期済みの場合は、正本revert後に各適用先へ再同期する。本Checkpointは既存G1〜G6・不可逆4カテゴリ・
高リスク発効点承認の文言を変更していないため、revertによる既存契約への副作用はない（可逆）。

## 見直す条件

- 追記した境界を適用してもなお、曖昧な包括表現からの権限拡張解釈事故が再発した場合
  （表現の判定基準を強化）
- 追記した境界が過剰停止（技術的に進行可能な場合まで人間へclosed questionを返す）を招いた場合
  （条件4の運用を見直す）
- 通常リスクPRの自動merge判断へ、本Checkpoint由来の新しい承認ゲートが誤って波及した場合（即座に是正）

## 次アクション

- [ ] ChatGPT要件レビュー
- [ ] Codex技術・差分レビュー
- [ ] 対象PRを明示した人間の発効点approve/deny
- [ ] approve後、AIによるmerge実行

---

# Decision: Issue外設計変更のPR実差分をmanifest照合で機械停止する（issue-manifest-diff）

Date: 2026-07-31
Status: Proposed
Related Issues: #122, #120
Related PRs: #124

## 決定事項

Issue本文に固定manifest（`issue-change-manifest/v1`）を1件だけ記載し、固定`base_sha`からPR headまでの
全tracked fileの`add|modify|delete`実差分（renameは`delete+add`へ正規化）と完全一致するかを
Node.js標準機能のみのcheckerで機械照合する。不一致・入力不正は`pass|fail|blocked`契約で
nonzero終了させ、独立レビュー前に停止できる状態にする。

## 背景・課題

親提案 #120 で新設した「Issue外の設計変更を実装前に提案へ分離するルール」が、導入当日に
ai-dev-workflow PR #169 で破られた（`docs/decisions.md`の許可範囲外に既存エントリの更新が混入）。
現状はIssue文章とPR差分を人手で比較しており、機械的な最初の壁がなかった。

## 採用する方針

- `harness/checks/issue-manifest-diff.cjs`（新規・Node.js標準機能のみ）でmanifest抽出・schema検証・
  git diffの正規化・比較を行う。CLI契約はIssue本文が定義する`--repo --issue --head`のみ
- `.github/workflows/issue-manifest-diff.yml`（新規）が`pull_request_target`（`opened/synchronize/reopened/edited`）で
  base branch上のcheckerをread-only実行する。PR head側のプログラム・test・workflowは実行しない。
  `pull_request`ではなく`pull_request_target`を使うのは、GitHub Actionsの仕様上`pull_request`は
  ワークフローファイル自体がPRのmerge commit版（PR側の変更を含む版）で実行され、PRが`.yml`自身を
  改変してcheckerの呼び出し・終了判定を無力化できてしまうため（Codex技術レビューで指摘・修正）。
  `pull_request_target`はワークフローファイルをbase repositoryのdefault branch側から取得するため
  PR側の`.yml`改変の影響を受けない。PR headの内容は`git diff`比較用のデータとしてのみ扱い、
  PR head側のファイルはcheckout・実行しない（`permissions`も読み取り専用のみに限定する）
- `docs/harness/sync-ownership.md`に`harness/checks/`をharness-ownedとして追加（`.github/`はrepo-ownedのまま変更しない）
- `harness/checks/issue-manifest-diff.test.cjs`（新規）は`node:test`のみを使い、実git fixture
  （`git init`→実コミット・rename・mode変更・symlink/submodule相当のcacheinfo操作）で
  正常系・異常系を再現する。テスト不能をskip・終了コード0にしない

## 採用しない方針 / 却下した代替案

- **CLIに`--pr`フラグを追加し、checker自身がPR本文の`Related Issue: #<n>`行を解析する2モード設計**:
  Issue本文が定義するCLI契約は`--repo --issue --head`のみであり、`--pr`はIssue外の独自仕様判断に
  当たるため却下。advisor相談（2026-07-31）でも同じ指摘を受けた。related-issue行の抽出・検証は
  `.github/workflows/issue-manifest-diff.yml`側の責務とし、確定したissue番号だけをcheckerへ渡す
- **rename/copy検出を自前で再実装する**: `git diff --no-renames`（rename検出無効化。`-C`/`--find-copies`も
  付与しない）を使えば、rename→delete+add、copy→add(+別途modify)がgitの標準出力としてそのまま
  Issue本文の正規化規則と一致するため、自前実装は不要と判断し却下
- **外部npm packageでの引数解析・YAML/JSON検証**: 「Node.js標準機能だけで実装し、外部npm packageを
  追加しない」の確定事項に反するため却下。`fetch`はNode組み込みのためpackage追加に当たらない

## 判断理由

- Issue本文が定義していないCLI拒否・依存追加は「実装せずIssueへ返す」対象であり、実装判断で
  勝手に拡張しないことを優先した
- `git diff --no-renames --name-status -z`はIssue本文の差分正規化規則（rename→delete+add、
  copy→add＋別途modify、mode/symlink/submodule変更→modify）とそのまま一致し、追加ロジックなしで
  正しく実現できることをローカルの実git fixtureで確認済み
- 実git fixtureテストにより、AC4が要求する正常系・異常系（exact match、余分な変更、不足変更、
  add/modify/delete/rename、generated file、manifest欠落・重複・不正JSON、不正base、非ancestor）を
  すべて再現し、`node --test`で24件全通過を確認した

## 実装判断（Issue本文が明示していない詳細・独立レビュー対象として明記）

Issue本文はすべてのエッジケースを一意に定めていない。以下は実装時に確定させた判断であり、
独立レビュー（ChatGPT要件・Codex技術）で意図的に照合してもらう対象とする。

1. **glob文字の定義**: manifest pathの禁止規則「globを禁止」に対し、`*?[]{}`を禁止文字集合とした
2. **manifest markerの異常系の割り振り**: start/end markerが「両方0件」は`manifest_missing`、
   それ以外の不正な組み合わせ（複数件・片方欠落・順序逆転）はすべて`manifest_ambiguous`とした
3. **stop_reasonの優先順位**: 同一PRで「余分な変更」と「不足変更」が両方観測された場合、
   `stop_reason=diff_not_in_manifest`を優先する（manifest外ファイルの混入の方が危険度が高いため）。
   両方の行（`unexpected_change=`・`missing_change=`）は出力に残す
4. **実差分側の重複pathガード**: 「manifestと実差分の双方を重複排除せず、重複があれば入力不正として
   停止する」という規則のうち、実差分側で重複が観測された場合（通常のgit diffでは発生しない）は
   専用enumがないため`checker_internal_error`にマップした
5. **related-issue行の抽出責務**: `.github/workflows/issue-manifest-diff.yml`側に置き、
   checker本体（`--repo --issue --head`契約）には持たせない
6. **root相対pathの厳密検査**: Issue本文「pathはリポジトリルート相対、`/`区切り」に対し、
   バックスラッシュ区切り（`docs\decisions.md`）とWindowsドライブ形式（`C:\...`・`C:/...`）も
   `manifest_schema_invalid`として拒否する（ChatGPT要件レビューで欠落を指摘・修正）
7. **出力行のsort順**: 「path一覧はbyte順でsortして比較する」に対し、`unexpected_change=`・
   `missing_change=`の出力行はUTF-8 byte列（`Buffer.compare`）でsortする。JS標準の文字列比較
   （UTF-16コード単位順）はサロゲートペア（絵文字等）を含むとbyte順と逆転するため使用しない
   （ChatGPT要件レビューで指摘・修正）

## リスク（不可逆4カテゴリの該当有無）

- **カテゴリ③に該当**（`.github/workflows`の新設とharness-owned配布範囲の変更）。`risk=high gate=human_approval`
- 実装・テスト・PR作成・独立レビュー（ChatGPT要件・Codex技術）はAI工程として進める。merge発効点で
  人間のapprove/denyを必須とする（今回の承認範囲はIssue #122コメントに明記のとおり実装・PR作成まで）
- 初回導入PRはbase branchにcheckerがまだ存在しないため、本checker自身による機械検査の対象外。
  通常テストと独立レビューで補完する（Issue本文に明記済みの既知の限界）
- branch protection設定自体は変更しないため、fail/blockedは運用契約上のレビュー・merge停止であり、
  GitHubの強制マージ阻止ではない

## 影響範囲

- `harness/checks/issue-manifest-diff.cjs`（新規）
- `harness/checks/issue-manifest-diff.test.cjs`（新規）
- `.github/workflows/issue-manifest-diff.yml`（新規）
- `docs/harness/sync-ownership.md`
- 本 Decision Log

## 取り消し手順

1. 実装PRを`git revert`する
2. `.github/workflows/issue-manifest-diff.yml`を削除する
3. `harness/checks/issue-manifest-diff.*`を削除する
4. `docs/harness/sync-ownership.md`から`harness/checks/`分類を戻す
5. 本Decision LogのStatusを`Superseded`へ更新する

`git revert`で完全に戻せる（可逆）。ただし、誤って`pass`と判定した期間中にmanifest外変更が
mergeされていた場合、その下流影響は本PRのrevertだけでは取り消せない（Issue本文に明記済み）。

## 見直す条件

- 初回導入PR自体の機械的阻止、またはGitHub上の強制阻止（branch protection required check化）が
  必要になった場合 → 別Checkpointで再設計
- 適用先リポジトリ（ai-dev-workflowなど）への配線が必要になった場合 → 別Checkpointとして扱う
  （Issue本文の仮定に明記済み）
- 上記「実装判断」7項目のいずれかに独立レビューから修正要求が入った場合 → 該当箇所を修正し本エントリを更新

## レビュー記録

| 項目 | 結果 | 証跡 |
|---|---|---|
| ChatGPT要件レビュー（1回目） | request-changes risk=high（AC1: pathのバックスラッシュ・Windowsドライブ拒否漏れ、詳細仕様: byte順sort未実装） | [PRコメント](https://github.com/kikujizo/ai-harness/pull/124) |
| Codex技術レビュー（1回目） | request-changes risk=high（AC5: `pull_request`はワークフロー定義自体がPR側で改変可能なため権威ある判定にならない） | [#5143007038](https://github.com/kikujizo/ai-harness/pull/124#issuecomment-5143007038) |
| 対応 | 上記2件を修正（`pull_request_target`へ変更、`validatePathRule`にバックスラッシュ・ドライブ形式拒否を追加、`compareBytes`でUTF-8 byte順sortに変更）。実装判断6・7として本エントリへ追記、テスト追加、`node --test`で29件全通過を再確認 | 本PR追加commit |
| 再レビュー | 依頼中 | (未確定) |
| merge | 未実施 | - |

## 次アクション

- [x] Claude Codeによる実装・テスト・PR作成（本エントリ）
- [ ] ChatGPTによる要件レビュー（1回目request-changes→修正済み→再レビュー依頼中）
- [ ] Codexによる技術レビュー（1回目request-changes→修正済み→再レビュー依頼中）
- [ ] 人間によるmerge判断（発効点・`gate=human_approval`）

---

# Decision: 既知のsuccess-propagation迂回をPRレビュー前にblocking検出する（fail-closed-success-propagation）

Date: 2026-08-01
Status: Proposed
Related Issues: #123
Related PRs: #127

## 決定事項

変更された shell・Node.js test・GitHub Workflow について、既知の success-propagation 迂回（SP001〜SP004）と静的に成否伝播を証明できない箇所を、`harness/checks/fail-closed-success-propagation.cjs` で機械検出し、独立レビュー前に成功扱いせず停止する。PR 上の権威ある判定は `pull_request_target` ＋ read-only ＋ base branch 上の checker で行い、PR head 側コードは checkout / require / exec しない。

## 背景・課題

親提案 #120 の fail-closed 基準導入直後、ai-dev-workflow PR #157（実行不能を skip して成功）と PR #156（未処理 `sleep 5` 後に終了コード 0）が確認された。現状は実装後レビューでの人手確認に依存しており、既知迂回を PR レビュー前に blocking 検出する仕組みがなかった。

## 採用する方針

- 固定構文契約 `success-propagation-fixed/v1`（checker 出力 `syntax_contract=...`）で SP001〜SP004 を既知パターン検出。CLI 契約は `--base <commit_sha> --head <commit_sha>` のみ
- shell 候補同一性: 同一 `TARGET_COMMAND` 開始行は 1 候補。SP001 `fail` 時は SP002 `unknown` を重複付与しない
- Node.js: `raw_view` / `code_view` 分離、対応可能 condition と限定 implicit return のみ `fail`、それ以外は `unknown`
- Workflow / composite: `jobs.*.steps` と `runs.steps`（composite）のみ step 候補。job reusable・dynamic matrix・`uses:`・`run: >` は `unknown` または契約どおり `fail`
- `harness/checks/fail-closed-success-propagation.test.cjs`（新規）で AC1〜AC5 相当を実 git fixture で再現
- `.github/workflows/fail-closed-success-propagation.yml`（新規）を `pull_request_target`（opened / synchronize / reopened）で発火。base branch 上の checker を read-only 実行
- `docs/criteria/fail-closed.md` へ checker の適用範囲・候補同一性・`unknown` blocking・構造解析分離・checker pass の限界を追記
- 個別 finding は `pass|fail|unknown`、PR 全体は `pass|fail|blocked`。`unknown` が1件でも PR 全体を `blocked` ＋ nonzero

## 採用しない方針 / 却下した代替案

- **完全な shell / JavaScript / YAML 構文・意味解析（AST 等）を本 PR で導入**: 固定構文 v3 で構造解析を分離し別 Checkpoint へ送るため却下
- **fail-closed 基準2〜8の機械検査を同一 PR で導入**: 粒度超過のため却下（別 Checkpoint）
- **inline ignore / allowlist / warning-only 経路**: 迂回経路を増やすため却下
- **PR head 側 checker の実行**: 信頼境界を破るため却下
- **`pull_request` イベントの使用**: ワークフロー定義自体が PR 側で改変可能なため却下（Issue #122 と同様に `pull_request_target` を採用）

## 判断理由

- Checkpoint 1（Issue #122 / PR #124）で確立した manifest 照合と同型の信頼境界（base branch 上 checker、PR head 非実行）を踏襲できる
- 導入直後に実測された2件の迂回に限定することで、3〜5ファイル・半日粒度に収まる
- `unknown` を PR 全体 `blocked` とすることで、静的解析不能を成功扱いしない fail-closed 契約を維持できる

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（`.github/workflows` へ blocking 判定を追加）。
`risk=high gate=human_approval`。実装・テスト・PR 作成は AI 工程として進め、merge 発効点のみ人間 approve/deny を必須とする。

最悪の失敗は既知迂回を `pass` にして違反を見逃すこと、または `unknown` 過剰判定で正常 PR を継続停止すること。Workflow と checker は `git revert` で戻せるが、見逃し期間中に merge された下流影響は revert だけでは戻らない。

## 影響範囲

- `harness/checks/fail-closed-success-propagation.cjs`（新規）
- `harness/checks/fail-closed-success-propagation.test.cjs`（新規）
- `.github/workflows/fail-closed-success-propagation.yml`（新規）
- `docs/criteria/fail-closed.md`
- 本 Decision Log

## 取り消し手順

1. 実装 PR を `git revert` する
2. `.github/workflows/fail-closed-success-propagation.yml` を削除する
3. `harness/checks/fail-closed-success-propagation.*` を削除する
4. `docs/criteria/fail-closed.md` の checker 節を戻す
5. 本 Decision Log の Status を `Superseded` へ更新する

## 見直す条件

- `unknown` 過剰判定が運用上のボトルネックになった場合 → 検出ルールの見直しを別 Issue で行う
- 基準2〜8の機械検査が必要になった場合 → 別 Checkpoint として分割する
- branch protection への required check 化が必要になった場合 → 別 Checkpoint で再設計

## レビュー記録

| 項目 | 結果 | 証跡 |
|---|---|---|
| ChatGPT要件レビュー | 未実施 | - |
| Codex独立技術レビュー | 未実施 | - |
| merge | 未実施 | - |

## 次アクション

- [x] Cursor による実装・テスト・PR 作成（本エントリ）
- [ ] ChatGPT 要件レビュー
- [ ] Codex 独立技術レビュー
- [ ] 人間による merge 判断（発効点・`gate=human_approval`）

---

# Decision: harness-sync PRのbaseをmainへ固定しstacked PRを禁止する

Date: 2026-08-06
Status: Proposed
Related Issues: #128, #85
Related PRs: #130

## 決定事項

harness-sync で作成・確認・処置する同期 PR について、base を常に `main` に固定し、既存 OPEN 同期 PR への stack（既存 OPEN PR の head branch を base にした新規同期 PR）を禁止する。既存 OPEN 同期 PR が 1 件以上ある場合は新規同期 PR を作成しない。再作成は既存 OPEN 同期 PR を close または取り下げ、OPEN 件数が 0 になったことを確認した後に限る。自動 close、自動 rebase、自動 base 変更は行わない。

## 背景・課題

Issue #85 / #128 で、harness-sync 同期 PR の base が `main` 以外（feature branch や既存同期 PR の head branch）になるケースや、既存 OPEN 同期 PR がある状態で新規同期 PR を作成する stacked 運用が発生しうる。これにより merge 候補の判定が曖昧になり、誤 base や重複同期 PR が残存するリスクがある。

## 採用する方針

- `AGENTS.md` に harness-sync 固有の運用規則を追記する（通常 PR の G1〜G6・リスク分類・承認条件は変更しない）
- `docs/harness/sync-ownership.md` に許可・停止判断の運用例を追記する（guard / verify-merge の機械契約変更は行わない）
- base は常に `main`。再作成時も `main`
- 既存 OPEN 同期 PR がある場合は新規作成を停止し、既存 PR の source、base、state を確認する
- 個別処置は別 Issue へ分離し、Codex PM が route を確定する
- 例外は原則なし。緊急復旧等は Decision Log 記録＋カテゴリ③発効点で人間 approve

## 採用しない方針 / 却下した代替案

- **既存 OPEN 同期 PR へ stack する**: base 固定と OPEN 件数制御を破るため却下
- **OPEN 同期 PR を残したまま新規同期 PR を作る**: 重複同期 PR と誤 merge リスクのため却下
- **既存 PR を自動 close する**: 個別 PR の処置を本 Issue で自動化せず、別 Issue へ分離して Codex PM が route を確定するため却下
- **既存 PR を自動 rebase または自動 base 変更する**: 同期内容の意図を破壊しうるため却下
- **通常 PR へ base 固定・stack 禁止を拡張する**: 本 Decision のスコープ外のため却下
- **guard / verify-merge の契約を今回変更する**: 文書正本化のみのスコープのため却下
- **例外を恒常運用へする**: 運用の曖昧化を招くため却下

## 判断理由

- harness-sync 同期 PR はテンプレート同期という単一目的であり、base を `main` に固定することで merge 候補の判定を単純化できる
- stacked PR や OPEN 重複は、どの同期 PR が正本かを人間が判断しづらくする
- 文書正本化のみで実装・テスト・PR 作成を先行でき、発効点（merge）でのみ人間 approve を要求する運用と整合する

## リスク（不可逆4カテゴリの該当有無）

- カテゴリ① 非該当
- カテゴリ② 非該当
- カテゴリ③ **該当**（`AGENTS.md` 正本変更）
- カテゴリ④ 非該当

`risk=high` `gate=human_approval`。実装・テスト・PR 作成は先行可能。発効点は実装 PR の merge。Cursor とは独立した ChatGPT 要件レビューと Codex 技術レビューが必要。Decision Log 記録後、merge 直前に人間 approve／deny が必要。approve 後の merge 実行は AI が行う。

## このPRの最悪の失敗は何か・それは戻せるか

1. **規則が広すぎて通常 PR まで不必要に停止する**: 文書上の適用範囲が曖昧だと、通常 PR の base/stack 判断まで harness-sync 規則が及ぶ。`git revert` と Decision Log の `Superseded` 更新で戻せる。
2. **規則が曖昧で、誤 base、stacked PR、OPEN のままの再作成を許す**: 運用例と AGENTS 節の表現が不十分だと、意図しない PR が merge 候補に残る。同上、`git revert` で戻せる。

## 影響範囲

- `AGENTS.md`（harness-sync 固有節の追記のみ）
- `docs/harness/sync-ownership.md`（許可・停止判断例の追記のみ）
- `docs/decisions.md`（本 Decision Log エントリ）
- 通常 PR、G1〜G6、既存 guard / verify-merge の契約には影響しない

## 例外条件

原則なし。緊急復旧等の例外は、対象 PR、理由、依存関係、取り消し手順を Decision Log へ記録し、カテゴリ③の発効点で人間 approve を得る。例外を通常運用へ一般化しない。

## 取り消し手順

1. 実装 PR を revert する
2. `AGENTS.md` の harness-sync 固有規則を戻す
3. `docs/harness/sync-ownership.md` の運用例を戻す
4. Decision Log の Status を `Superseded` へ更新する
5. 通常 PR、G1〜G6、既存 guard / verify-merge の契約が元の状態であることを確認する

## 見直す条件

- harness-sync 以外の PR 種別へ規則が誤適用された場合
- stacked PR や OPEN 重複が文書規則だけでは防止できないと判明した場合（guard / verify-merge 変更は別 Issue）
- 適用先リポジトリ数の増加により、同期 PR の運用負荷が変化した場合

## レビュー記録

| 項目 | 結果 | 証跡 |
|---|---|---|
| Draft PR | 作成済み | [#130](https://github.com/kikujizo/ai-harness/pull/130) |
| ChatGPT要件レビュー | 未実施 | - |
| Codex独立技術レビュー | 未実施 | - |
| merge | 未実施 | - |

## 次アクション

- [x] Cursor による実装・テスト・PR 作成（本エントリ）
- [ ] ChatGPT 要件レビュー
- [ ] Codex 独立技術レビュー
- [ ] 人間による merge 判断（発効点・`gate=human_approval`）

---

# Decision: 高リスク承認v2契約の実効ルール同期（Issue #133）

Date: 2026-08-10
Status: Accepted
Related Issues: #133, #134

## 決定事項

Issue #134 で `AGENTS.md` / `pm-review` に正本化した高リスク承認v2契約を、
`CLAUDE.md` と `docs/harness/roles/chatgpt.md` / `codex.md` / `claude-code.md` へ同期する。
実装開始承認（`implementation_start`）と発効点承認（`merge` / `settings_apply` / `execution`）を分離し、
各AI経路で承認前route禁止・v2 record・approve後gate除去を明文化する。

## 背景・課題

#134 merge後も `CLAUDE.md` と貼付用role文書に旧契約（「発効点のみ人間approve」「カテゴリ③事前承認不要」
「実装開始は止めない」等）が残り、AIごとに解釈が分かれていた。
#133 は #134 の全面運用適用に必須の同期Checkpointである。

## 採用する方針

- **二段階移行**: #134で正本（`AGENTS.md` / `pm-review`）を先行変更し、#133で実効・貼付用ルールを同期
- **Cursor非変更**: `.cursor/rules/ai-workflow.mdc` と `docs/harness/roles/cursor.md` は現mainで
  `AGENTS.md` 参照型であり独自の旧契約を持たないため変更しない
- **ask≠v2 record**: `.claude/settings.json` の `ask` はローカル権限の追加防御。v2承認recordの代替ではない
- **#133 merge後の全面適用**: #133がmerge/完了し同期完了記録がGitHub上で確認できた時点で
  `approval_contract_sync_pending` を解除し、#133以外の新規高リスク案件へv2契約を全面適用
- **カテゴリ③**: 権限・パイプライン自己変更（`CLAUDE.md` / role文書の同期はカテゴリ③ high-risk）

## 採用しない方針 / 却下した代替案

- **#134 mergeだけで同期完了とみなす案**: 実効ファイルに旧契約が残るため却下
- **cursor.md / ai-workflow.mdc の同時変更**: AGENTS参照型で独自旧契約がないため不要
- **`.claude/settings.json` の権限値変更**: askは維持し、文書上の意味づけのみ同期

## 判断理由

- 正本と実効ルールの乖離を解消し、どのAI経路でも同じ承認順序を強制できる
- Cursor側は既にAGENTS参照型のため、変更せず二重定義を避ける
- settings JSONは機械壁として維持し、v2 recordとの役割分離を文書で明確化

## リスク（不可逆4カテゴリの該当有無）

カテゴリ③に該当（AI実効ルール・貼付用role文書の権限・パイプライン契約同期）。

## 影響範囲

- `CLAUDE.md`
- `docs/harness/roles/chatgpt.md` / `codex.md` / `claude-code.md`
- 本 Decision Log
- 変更しない: `AGENTS.md` / `pm-review` / `ai-workflow.mdc` / `cursor.md` / `.claude/settings.json`

## 取り消し手順

1. 本Issueの実装PRを `git revert`
2. 上記5ファイルを旧契約へ戻す
3. 本 Decision Log エントリの Status を `Superseded` に更新
4. #134正本との整合をCodex PMが再確認

## 見直す条件

- #133が中止・仕様変更された場合はCodex PMへ戻す
- 将来、verdict parser / 機械state machine実装が必要になった場合は別Checkpoint
- `.claude/settings.json` またはCursor実効ルールの変更が必要と判明した場合はmanifest拡張せず再評価

## 次アクション

- [ ] #133 PR merge後、`approval_contract_sync_pending` 解除を記録
- [ ] 通常の新規高リスク案件へv2契約を全面適用

---

# Decision: ループ設計・plan-gate・orchestrationの高リスク集合SSOTと承認境界（Issue #166）

Date: 2026-09-09
Status: Accepted
Related Issues: #166, #159, #160
Related PRs: #165

## 決定事項

PR #165（merge commit `ecf08d93c13091bcefbfc7f922b5369dcedae43e`）で採択・mergeされた判断を、会話履歴なしで説明できるよう本Decisionへ自己完結して記録する。本Decisionが新たに決めた運用変更ではない。記録する判断は次の5点である。

1. ループ設計・plan-gate・orchestrationの高リスク集合は、各所で閉じた列挙を持たず、ルート `AGENTS.md`「リスク分類」を正本として参照する。
2. このDecision単体では現行mainの高リスク集合を増減させない。Issue #147 / PR #151 の包括規則は先取りしない。
3. 通常リスクでは、可逆な準備・実装・テスト・レビュー・PR作成に人間承認を要求しない。
4. 高リスクでは `implementation_start` の人間approve後に実装開始し、merge / settings_apply / execution の発効点承認は別scopeとする。`implementation_start` 承認を発効点へ流用しない。
5. 発効点approve後の実操作はAIが担当する。独立レビュー・CI・`HIGH_RISK_TECH_GATE`は人間承認で代替しない。

## 背景・課題

PR #165 は、ループ入口ごとに「不可逆4カテゴリ」等を閉じて列挙していた高リスク集合を、ルート `AGENTS.md`「リスク分類」へ委譲した。Codex技術PMは、この判断のDecision LogをPR #165のmerge前ゲートではなく、merge後に直ちに成立させる後続Checkpoint（`DECISION_LOG_STATE: required_post_merge_checkpoint`）と判定した。

Issue #159 の固定4ファイルscopeに Decision Log を混在させるとscopeが壊れるため、記録は本Checkpoint（Issue #166）で `docs/decisions.md` のみに行う。Issue #159 を会話履歴なしで close 判定できるようにする。

## 採用する方針

- 高リスク集合を各ループ入口にコピーせず、`AGENTS.md`「リスク分類」へ委譲する。
- 高リスクでは `implementation_start` と発効点承認（merge / settings_apply / execution）を別scopeとして扱う。
- 発効点approve後の実操作はAI担当とする。
- 独立レビュー・固定HEAD CI・`HIGH_RISK_TECH_GATE`を、人間承認とは独立したゲートとして維持する。
- 本記録は Accepted とする（PR #165 は人間merge承認後に merge 済みのため）。

## 採用しない方針 / 却下した代替案

- **各入口に「不可逆4カテゴリ」等の高リスク集合を閉じて列挙し続ける案**: 正本変更時にドリフトするため却下。
- **高リスクでも `implementation_start` 承認不要とする案**: root `AGENTS.md` と矛盾し、実装開始ゲートが空くため却下。
- **`implementation_start` 承認を merge / settings_apply / execution へ流用する案**: scope分離契約に反するため却下。
- **Decision LogをPR #165へ5ファイル目として混在させる案**: Issue #159 の固定4ファイルscopeを壊すため却下。
- **Issue #147 / PR #151 の包括規則を先取りする案**: Issue #159 の前提同期scopeを超えるため却下。

## 判断理由

- 高リスク集合の正本を1箇所にすることで、入口ごとのコピードリフトを止める。
- `implementation_start` と発効点を分けることで、「誰に実装を任せるか」と「merge等を発効するか」の承認流用を防ぐ。
- 人間承認はゲートを代替しない。独立レビュー・CI・技術ゲートを空にしない。
- Decision Logを親PRから分離することで、Issue #159 の固定scopeを守りつつ、判断理由を後から参照できる。

## 承認との境界

- この Accepted Decision は、新たな merge / settings_apply / execution 承認を意味しない。
- PR #165 の merge 承認を、本Checkpointや別scopeへ流用しない。
- `implementation_start` と発効点承認は別scopeである。一方の承認をもう一方へ流用しない。
- 親PR #165 の高リスク承認・レビュー・`HIGH_RISK_TECH_GATE` を本Checkpointへ流用しない。本Checkpoint自体は通常リスクの記録追記である。

## リスク（不可逆4カテゴリの該当有無）

本Checkpoint（`docs/decisions.md` への記録追記）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当
- ③ 権限・パイプライン自己変更: 非該当（記録のみ。`AGENTS.md` 等の契約本文は変更しない）
- ④ 不可逆データ操作: 非該当

`risk=normal`。親PR #165 の `risk=high` を本記録へ継承しない。

## 影響範囲

- `docs/decisions.md`（本エントリの追記のみ）
- 変更しない: PR #165 の merge 済み4ファイル（`.agents/skills/loop-design/SKILL.md` / `.agents/skills/plan-gate/SKILL.md` / `docs/harness/loops/principles.md` / `docs/harness/ops/orchestration.md`）、`AGENTS.md`、`CLAUDE.md`、`.agents/**`、`.github/**`、`docs/templates.md`

## 取り消し手順

1. この Decision Log 追記を含む実装PRを `git revert` し、本Decisionの Status を `Superseded` とする。
2. それだけでは PR #165 の merge 済み4ファイル変更は取り消されない。
3. PR #165 の判断自体を撤回する場合は、4ファイルを戻す別Checkpointを作成し、その時点の risk 分類・独立レビュー・CI・必要な技術ゲート・人間承認を新規に成立させる。親PR #165 の旧承認・旧レビュー・旧技術ゲートは流用しない。

## 見直す条件

- ルート `AGENTS.md`「リスク分類」が改定され、本記録の5点と意味がずれた場合
- Issue #147 / PR #151 の包括規則が別Checkpointとして成立した場合（その成立をもって本Decisionが包括規則を発効したことにはならない）
- `implementation_start` と発効点の分離契約が正本側で改定された場合

## 次アクション

本Decision Logが実装PRの人間mergeにより成立したあと:

- [ ] Issue #159 を close する
- [ ] Issue #160 を、その時点の現行 main を基準に独立再評価する
- [ ] Issue #160 の過去の route 記録を自動流用しない

---

# Decision: 通常フローの役割変更とClaude Code追加レビューの設計判断を親PR発効前に正本記録する（Issue #173）

Date: 2026-12-01
Status: Accepted
Related Issues: #173, #171
Related PRs: #172

## 決定事項

Issue #171（https://github.com/kikujizo/ai-harness/issues/171）に対する Codex 技術PM判断（https://github.com/kikujizo/ai-harness/issues/171#issuecomment-7297421197）の確定事項1〜4を、1件の設計判断として採択し、本 Decision Log に自己完結して記録する。親PRは PR #172（https://github.com/kikujizo/ai-harness/pull/172）、比較・レビューの証拠とする現HEADは `6c3ffd8462532d9cbe729ede3bd07db7b26483d7`、記録時点の main は `3527c715b5680013b5bd8fabd3b97390a5a1c884` である。

**Status: Accepted が表すもの**は、この設計判断の採択である。PR #172 の merge 承認でも発効でもない。PR #172 は未merge・未発効であり、現HEADは merge 保留である。本記録は現行の実効契約を置換しない。親PRの発効までは変更前契約を適用する。本記録Checkpoint（Issue #173 https://github.com/kikujizo/ai-harness/issues/173）と親PRは、それぞれ固有の `implementation_start` 承認・正式 route・発効点承認を必要とし、承認を相互に流用しない。

### 1. 通常フローの役割変更

通常フローから ChatGPT の要件充足レビューを外す。ChatGPT は仕様化・起票・オーナー窓口（高リスク承認 record の作成、非エンジニア向け結果説明）を担う。Cursor、および例外委譲された Claude Code の実装に対しては、独立した Codex が、受け入れ条件ごとの充足 / 未充足・根拠・意図ズレの表を先に示し、その後に技術レビューを行う。Codex 自身が実装したときの独立レビュー規則は維持する。仕様が曖昧な場合は `needs-info` でオーナー窓口へ戻す。

### 2. 実効2ファイルと役割文書4本を同時に発効する理由

親Checkpointの発効対象は次の6ファイルであり、同じ版として同時に発効させる。実装順は実効2ファイルを先に更新し、その後に役割文書4本を同期する。発効自体は分割しない。

| 区分 | パス |
|---|---|
| 実効ルール | `AGENTS.md` |
| 実効ルール | `CLAUDE.md` |
| 役割文書 | `docs/harness/roles/chatgpt.md` |
| 役割文書 | `docs/harness/roles/codex.md` |
| 役割文書 | `docs/harness/roles/cursor.md` |
| 役割文書 | `docs/harness/roles/claude-code.md` |

同時発効の理由は、実効 `AGENTS.md` と実効 `CLAUDE.md` のあいだに残る起動条件・レビュー担当の矛盾を解消し、役割文書4本も同じ版に揃えたうえで、親Issueの AC4 を確認できるようにするためである。親PRの現行5ファイルでは旧 `CLAUDE.md` との矛盾が残り、要件レビュー（https://github.com/kikujizo/ai-harness/pull/172#issuecomment-7259374362）と Claude Code 追加レビュー（https://github.com/kikujizo/ai-harness/pull/172#issuecomment-7297075205）の2件の `request-changes` がある。新旧の実効規定が混在すると AC4 を満たせない。

修正対象は、`CLAUDE.md` の例外委譲限定の起動と「Codex ＋ ChatGPT」指定、および `docs/harness/roles/claude-code.md` の例外委譲限定の参加条件と導入文である。`AGENTS.md` と `CLAUDE.md` はいずれもカテゴリ③であり、現行の束ね規定により6ファイルを許容する、というのが PM 判断である。旧5ファイル承認は拡張しない。再承認前の現HEADは証拠として保持し、既存PRへ6ファイル目を入れるのは新しい正式 route の確定後とする。

### 3. 記録PRを先行させる順序

Decision Log は、本ファイル1件だけの別Checkpointで親PRより先に main へ入れる。旧 base のまま親PRを追従すると、先行した `docs/decisions.md` が親PRの manifest 外差分として検出される。そのため親Issueの manifest は、記録反映後に読み戻した main の実測 SHA で固定し直す。順序の前例は Issue #162（https://github.com/kikujizo/ai-harness/issues/162）→ PR #163（https://github.com/kikujizo/ai-harness/pull/163）→ PR #161（https://github.com/kikujizo/ai-harness/pull/161）である。

### 4. Claude Code 追加レビューの週3回の数え方

Claude Code の追加レビューは、例外委譲による実装とは別の参加経路とする。高リスクでは必須、それ以外は Codex PM の裁量、週3回を上限とする。通常フローの既定レビュアーにはしない。定義の正本は上流 `AGENTS.md` に置き、関連文書から参照し、下流へ同期する。上限の根拠はオーナー決定（https://github.com/kikujizo/ai-dev-workflow/issues/82#issuecomment-7249784443）である。今回進行中の親PRレビューには先取り適用しない。

計数は次のすべてを満たす。

- **期間**: 月曜 00:00 から翌月曜 00:00 直前まで（JST）。翌月曜 00:00 は次の週に属する。
- **対象**: Claude Code が追加レビューを実際に起動するたび1回。高リスクの必須分と、それ以外の裁量分の両方を数える。
- **除外**: 例外委譲による実装、および代替AIのレビューは、この週3回の対象外である。
- **重複**: オーナー運用の ai-harness と ai-dev-workflow は別枠にせず、1つの週次上限へ重複なく通算する。同一起動を両リポジトリで二重に数えない。同一起動の再掲は増分なし（その起動は1回のまま）である。再実行、または別 HEAD での新規起動は、各1回として追加する。
- **残数確認**: Codex PM は起動前に残数を照合する。残数が不明なら起動しない。
- **起動記録**: 対象PRの GitHub コメントに、PR、HEAD、起動時刻、起動識別子を記録する。
- **上限時の処置**: 上限到達、残数不明、または実装者本人である場合は、Claude Code に依頼しない。必須レビューは、それを満たせる独立候補へ再ルーティングする。候補がなければ `blocked` とする。自己レビュー、および必須レビューの省略は禁止する。

計数例: 同一起動をコメントへ再掲しても回数は増えない。別 HEAD で新たに起動すれば1回増える。その週の4回目の起動依頼は停止する。

G1〜G6、高リスク技術ゲート、承認・verdict 契約、例外委譲条件1〜3は維持する。本記録はそれらを変更しない。

### 承認境界

- Accepted は設計判断の採択である。PR #172（https://github.com/kikujizo/ai-harness/pull/172）は未発効であり、本 Status はその merge 承認ではない。
- 本Checkpointと親PRには、それぞれ固有の実装開始承認と発効点承認が必要である。親PRの承認を本記録へ流用せず、本記録の承認を親PRの実装開始・merge・設定反映へ流用しない。
- 本記録Checkpoint自身にも、独自の `implementation_start`、独立レビュー、CI、`HIGH_RISK_TECH_GATE`、固定 HEAD に対する別の `merge` 承認、v2 record の GitHub readback と完全一致確認が必要である。実装開始承認（https://github.com/kikujizo/ai-harness/issues/173#issuecomment-7300509714）は merge を許可しない。

### 後続順序

次の順で進める。前の段が GitHub 上で確認できるまで、次の段へ進まない。

1. 本記録PRを merge し、main を読み戻す。
2. Issue #171（https://github.com/kikujizo/ai-harness/issues/171）の本文と6ファイル manifest を、読み戻した新 main の実測 SHA で更新する。
3. 更新後の本文から計算した新 subject で、実装開始承認と正式 route を改めて確定する。現行 subject の承認は流用しない。
4. PR #172（https://github.com/kikujizo/ai-harness/pull/172）を新 main へ追従させて修正し、新しい HEAD で manifest、CI、変更前契約による独立レビュー（ChatGPT 要件レビュー、Codex 独立技術レビュー、Claude Code の高リスク追加レビュー）、`HIGH_RISK_TECH_GATE` を再確認する。旧 HEAD `6c3ffd8462532d9cbe729ede3bd07db7b26483d7` のレビュー・CI・技術ゲートは新 HEAD へ流用しない。
5. PR #172 固有の merge 承認を取り、v2 record の readback が完全一致してから、AI が merge する。

概要文書、下流同期、設定反映は、上記の発効手順とは別工程である。

- `README.md` と `docs/harness/setup.md` の概要文同期は、上流 main の反映と読み戻しの後の、別の通常リスク候補 Issue とする。その Issue で PM が評価し、親PRの発効条件にはしない。
- ChatGPT・Codex の設定への再貼付は、発効後の別 `settings_apply` として扱う。
- 下流 Issue #534（https://github.com/kikujizo/ai-dev-workflow/issues/534）は、上流 main の反映と読み戻しの後に着手範囲を再評価する。承認済み範囲を越える場合は、新しい proposal で承認する。

## 背景・課題

PR #172 は実効 AI ルールを変えるカテゴリ③の `risk=high` 案件である。固定 HEAD では CI の成功は確認されている一方、2件の `request-changes` により親Issueの AC4 は未充足で、実装範囲の再確定が必要だった。PM 判断は、`CLAUDE.md` を同じ Checkpoint に含めて6ファイルを同時発効させ、その理由・却下案・取り消し手順を Decision Log へ親PRの発効前に残すことである。

現行の包括規則は、後続 AI が真実として参照する Decision Log への書き込み自体を `risk=high` とする（https://github.com/kikujizo/ai-harness/blob/3527c715b5680013b5bd8fabd3b97390a5a1c884/AGENTS.md#L95）。そのため記録も親PRとは別の高リスク Checkpoint とし、独自の承認とゲートを通す。

## 採用する方針

- 確定事項1〜4を、上記と同じ意味で1件の Accepted Decision に記録する。
- 6ファイルは、実効2ファイルの矛盾解消と役割文書4本の同一版化のため、同時に発効させる。実効2ファイルを先に書き、続けて役割文書4本を同期する。
- Decision Log は先行する独立 Checkpoint とする。親Issueの manifest は、記録が main に入った後の実測 SHA で作り直す。
- 週3回は、対象・除外・重複・残数確認・起動記録・上限時の処置をセットで数える。同一起動の再掲は増分なし、別 HEAD の新規起動は1回追加、4回目は依頼を停止する。
- 見直す条件に当たった変更は、別途 PM 評価を経る。本記録の本文を黙って書き換えない。
- 親PRが発効するまでは変更前契約を適用し、進行中の親PRレビューへ新しい役割と計数を先取り適用しない。

## 採用しない方針 / 却下した代替案

- **`CLAUDE.md` を別 Checkpoint に分けて後から同期する**: 個別差分は小さくなる。一方で新旧の実効ルールが同時に存在し、例外委譲限定の起動条件と旧レビュー担当が残る。AC4 を満たす同時発効にならないため却下。
- **親PRを旧5ファイル承認のまま拡張する**: 承認対象と manifest を逸脱するため却下。記録PRの先行後に、新 subject の承認と正式 route が必要である。
- **Decision Log を親PRに同梱する、または親PRの発効後に記録する**: 役割変更と正式記録の scope・承認が混在し、PM が定めた先行記録の順序に反するため却下。
- **`README.md` と `docs/harness/setup.md` を親Issueに束ねる**: 説明上の負債であり、実効ルールの同時発効条件ではない。高リスク変更の scope を不要に広げるため却下。上流発効後の別 Checkpoint とする。
- **追加レビューを例外委譲条件だけで起動する**: 追加レビューは例外委譲とは別の参加経路であるため却下。
- **週3回を超過する、残数が不明なまま起動する、または自己実装の必須レビューを省略する**: 高リスク追加レビューの要件と独立性を損なうため却下。
- **Accepted を親PRの merge 承認と解釈する**: 設計判断の採択と発効点承認を分ける契約に反するため却下。
- **今回の親PRレビューに、新しい役割と週次計数を先取り適用する**: 変更前契約に反するため却下。

## 判断理由

- 実効 `AGENTS.md` と `CLAUDE.md` が同じ版で揃って初めて、親Issueの AC4 を確認できる。役割文書だけ先に、または実効ファイルだけ先に発効すると、起動条件とレビュー担当が分裂する。
- 旧5ファイルの承認範囲へ6ファイル目を足すことは、subject と manifest の固定に反する。束ねてよいのは、再承認された6ファイルとして同時に発効する場合である。
- 記録を親PRへ混ぜると、先行すべき `docs/decisions.md` が親の manifest 外差分になる。記録を先に main へ入れ、親の base をその SHA へ更新する順序が、前例とも一致する。
- 週3回の上限は、必須追加レビューを依頼できるかどうかに関わる。対象・除外・重複・残数・記録・停止を同時に定めないと、リポジトリ別の数え方や再掲の扱いで上限が空洞化する。
- Accepted と親PRの未発効を同じエントリに書くことで、記録の merge を役割変更の発効と誤読する事故を防ぐ。

## リスク（不可逆4カテゴリの該当有無）

本Checkpoint（`docs/decisions.md` への記録追記）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当（追加課金なし）
- ③ 権限・パイプライン自己変更: 非該当（本Checkpointは Decision Log の追記のみ。親PRのカテゴリ③とは別であり、`AGENTS.md` と `CLAUDE.md` は変更しない）
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** 後続 AI が本エントリを正本として判断に使うため、`risk=high` とする。不可逆4カテゴリの直接該当がないことを理由に通常リスクへ下げない。親PRの `risk=high` を本記録の分類の代わりにせず、本記録の `risk=high` を親PRの merge 許可にもしない。

最大のリスクは、誤った Accepted 記録が承認済みの実効ルールと誤認され、後続 AI が独立レビューを欠いたまま処理を発効させることである。本エントリでは `HIGH_RISK_TECH_GATE: passed` と書かない。

## 影響範囲

- `docs/decisions.md`（本エントリの追記のみ）
- 変更しない: Issue #171（https://github.com/kikujizo/ai-harness/issues/171）の本文・manifest、PR #172（https://github.com/kikujizo/ai-harness/pull/172）のブランチ・本文・差分、`AGENTS.md`、`CLAUDE.md`、役割文書4本、`README.md`、`docs/harness/setup.md`、下流 Issue #534（https://github.com/kikujizo/ai-dev-workflow/issues/534）、ChatGPT・Codex の設定

本記録の反映だけでは、役割変更も週次計数も発効しない。

## 取り消し手順

- 記録PRの merge 前に判断を撤回する場合は、PM へ差し戻し、当該記録PRを発効させない。
- merge 後に記録自体を取り消す場合は、別の承認済み Checkpoint で、当該記録PRの revert、または履歴を保持した `Superseded` の記録を行う。正本への書き込みは包括規則に該当するため、その時点のリスク分類、独立レビュー、CI、技術ゲート、必要な人間承認を新規に成立させる。古い承認は流用しない。
- 本 Decision Log の記録や撤回だけでは、親PRの実効ルールは変わらない。親PRが未発効なら、発効を止めて再評価する。発効済みの役割変更自体を撤回するなら、6ファイルを整合して戻す別 Checkpoint を作る。下流同期と、適用済みの設定反映も、別対象・別 scope で確認する。
- 文書の revert は可能である。一方で、後続 AI が本記録を参照して既に発効させた処理、依頼、設定反映の副作用は、記録の訂正や revert だけでは戻せない場合がある（**不可逆**）。撤回時も監査記録とゲートを維持する。

## 見直す条件

次のいずれかが起きた場合は、本記録を黙って改訂せず、別途 PM 評価へ戻す。

- 実効ルール間の矛盾が、6ファイル同時発効の後も残る、または再発した場合
- 追加レビューの残数を、起動前に一意へ照合できなくなった場合
- 必須の独立レビューを、独立候補で確保できない事例が生じた場合
- 週3回という運用上の上限を変える必要が生じた場合
- 本 scope が `docs/decisions.md` 以外へ広がりそうな場合（広げず Codex 技術PMへ戻す）

## 次アクション

- [x] Cursor が `docs/decisions.md` へ本エントリを追記し、Issue #173 専用の記録PRを作成する
- [ ] 現行契約での ChatGPT 要件レビュー
- [ ] Codex 独立技術レビュー
- [ ] CI と Codex による `HIGH_RISK_TECH_GATE` の確認
- [ ] 固定 HEAD に対する別 scope の merge 承認と、v2 record の readback 完全一致確認
- [ ] 記録PRの merge と main の読み戻し
- [ ] 読み戻した main SHA で Issue #171 の本文と6ファイル manifest を更新する（本PRではやらない）
- [ ] 新 subject での実装開始承認と正式 route の確定（本PRの承認は流用しない）
- [ ] PR #172 を新 main へ追従し、新 HEAD で manifest・CI・変更前契約の独立レビュー・技術ゲートを再確認する
- [ ] PR #172 固有の merge 承認のあと、AI が merge する
- [ ] 上流mainの反映・読み戻し後、概要文書の同期は別の通常リスク候補IssueでPM評価する。既存の下流Issue #534 は着手範囲を再評価し、承認済み範囲を越える場合に新proposalを作成する。設定への再貼付は発効後の別 `settings_apply` として扱う。

---

# Decision: 現行対話レーンは既存の権限内で判断地点まで連続処理する（Issue #178）

Date: 2026-12-04
Status: Accepted
Related Issues: #178, #177
Related PRs: なし

## 決定事項

オーナーが採択した現行対話レーンの進行方針を、1件の Accepted 記録として残す。出典は https://github.com/kikujizo/ai-dev-workflow/issues/82#issuecomment-7399665059 。永続化対象の実装 Checkpoint は https://github.com/kikujizo/ai-harness/issues/177 であり、本記録はそのルール改定、下流同期、設定反映を含まない。

**Status: Accepted が表すもの**は、この進行方針の採択である。`implementation_start`、`merge`、`settings_apply`、`execution` の承認ではない。固定 subject、scope、HEAD の承認、独立レビュー、CI、技術ゲート、v2 record の readback は、それぞれの対象と scope で別途成立させる。本記録の implementation_start 承認（https://github.com/kikujizo/ai-harness/issues/178#issuecomment-7400696776）は merge へ流用しない。

方針の中身は次の5点で、互いに置き換えない。

1. **連続進行**: 現行の対話レーンでは、明示された目的と、その時点で有効な権限・割当・承認の範囲に収まる工程を続ける。途中経過だけでは止めない。
2. **直接取得と記録**: GitHub の一次資料を直接取得する。記録できるときは GitHub へ記録する。人間に技術判定、転記、不要な再指示をさせない。
3. **人間への報告境界**: 人間向けの最終報告は原則、完了、人間の実際の意思決定、AI では解消できない停止に限る。
4. **承認窓口**: 承認の質問は原則、人間の回答を直接観測して記録できる ChatGPT 窓口に集約する。同じ承認を別の窓口で重ねて答えさせない。既存の、許可された代理経路は維持する。
5. **能力が足りないときの引継ぎ**: 起動、書込み、または権限が足りないときは、その時点でできる処理を終える。残件は最小の引継ぎ1件にまとめる。存在しない自動化や実行権限を仮定しない。

## 背景・課題

オーナーは、将来の自動化の完成を待たず、現在の手動の対話レーンで手順を改善することを要求した。停止条件は、人間の判断が必要になる地点である。前回の将来設計評価（https://github.com/kikujizo/ai-dev-workflow/issues/82#issuecomment-7399556824）より、現行手順の改善を優先する。

この採択は方針決定である。上流の共通正本へルールとして書き込む作業は Issue #177（https://github.com/kikujizo/ai-harness/issues/177）であり、本 Issue の merge と main の読み戻しの後に、manifest をその新 main SHA へ固定し直してから別 proposal で評価する。

上流 `AGENTS.md` の包括規則は、後続 AI が真実として参照する Decision Log への書き込みを `risk=high` とする（固定 base `f0a180ce745b9e9f5baff1dacafffe9dc3066494` の https://github.com/kikujizo/ai-harness/blob/f0a180ce745b9e9f5baff1dacafffe9dc3066494/AGENTS.md ）。そのため本記録は高リスク Checkpoint として、独自の実装開始承認と、発効点では別 scope の承認を要する。

## 採用する方針

- 上記5点を、オーナー採択コメントと同じ意味で1件の Accepted Decision に記録する。
- 処理してよい範囲は、明示された目的と、既存の有効な権限・割当・承認の内側に限る。
- GitHub から直接読み、書けるときは GitHub に残す。チャットだけに判断を残さない。
- 人間へ返すのは原則、完了、人間が決める事項、AI では解けない停止である。
- 承認質問は原則、ChatGPT 窓口に集約する。許可された代理経路、別 scope、固定 HEAD、独立レビュー、CI、v2 record の readback と検証、費用制約は維持する。
- 起動、書込み、権限が不足するときは、済んだ作業と残る最小引継ぎ1件で止める。
- 本方針は、固定 subject、scope、HEAD、独立レビュー、CI、技術ゲート、v2 record/readback、費用制約を新設も緩和もしない。
- Issue #177 のルール改定、下流同期、ChatGPT と Codex の設定反映は、本記録では変更しない。設定が未反映の間も、現行規約で可能な上記の運用は行う。

## 採用しない方針 / 却下した代替案

- **オーナーの方針採択を implementation_start、merge、settings_apply、execution の承認として使う**: 採択コメント自身が、方針決定はそれらの代替ではないと明記している。却下。
- **本記録の implementation_start 承認を merge に流用する**: scope が違う。却下。
- **Issue #177 のルール改定、下流同期、設定反映をこの記録と同時に行う**: 対象と承認が混ざる。却下。
- **工程ごとの途中経過を人間へ報告して次の指示を待つ**: 採択された停止条件は、人間の判断が必要な地点である。却下。
- **GitHub を直接読めるのに、人間へ転記や技術判定を求める**: 採択が禁じている。却下。
- **承認質問を ChatGPT 以外の窓口でも重ねて出す**: 二重回答になるため却下。許可された代理経路は維持する。
- **起動できない実行手段や、未実装の自動化があるものとして先へ進む**: 能力不足時は最小引継ぎにまとめる、という採択に反する。却下。
- **固定 subject、scope、HEAD、独立レビュー、CI、技術ゲート、v2 record/readback、費用制約を、連続処理のために省略する**: 既存ゲートの維持が採択に含まれている。却下。

## 判断理由

- 出典はオーナー採択コメント1件に固定し、要約が採択を超えないように5点へ分けた。
- 連続進行、直接取得と記録、報告境界、承認窓口、能力不足時の引継ぎは、止め方と依頼先が違うため同じ文に混ぜない。
- 方針の採択と発効点の承認を同じ Status に書くと、後続 AI が記録の merge を実装許可や merge 許可と読む。Accepted の意味をエントリ内に書いた。
- 包括規則により、この追記自体が risk=high である。通常リスクへ下げない。

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本 Checkpoint（`docs/decisions.md` への記録追記）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当。費用制約は維持し、追加課金は導入しない
- ③ 権限・パイプライン自己変更: 非該当。`AGENTS.md`、`CLAUDE.md`、Workflow、設定は変更しない
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** 後続 AI が本エントリを正本として判断に使うため、`risk=high` とする。不可逆4カテゴリへ直接該当しないことを理由に通常リスクへ下げない。

最大の懸念は、Accepted を実装開始や merge の許可と読み、独立レビューや別 scope の承認を欠いたまま後続を発効させることである。本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

## 影響範囲

- `docs/decisions.md`（本エントリの追記のみ）
- 変更しない: Issue #177（https://github.com/kikujizo/ai-harness/issues/177）の本文と manifest、`AGENTS.md`、`CLAUDE.md`、役割文書、Workflow、権限、設定、下流の説明文書、ChatGPT と Codex の設定貼付

本記録の反映だけでは、実効ルールも設定も変わらない。

## 取り消し手順

- 記録 PR の merge 前に判断を撤回する場合は、PM へ差し戻し、当該 PR を発効させない。
- merge 後に記録自体を取り消す場合は、別の承認済み Checkpoint で、当該 PR の revert、または履歴を保持した `Superseded` の記録を行う。正本への書き込みは包括規則に該当するため、その時点のリスク分類、独立レビュー、CI、技術ゲート、必要な人間承認を新規に成立させる。古い承認は流用しない。
- 文書の revert は可能である。後続 AI が本記録を参照して既に進めた処理の副作用は、記録の訂正だけでは戻せない場合がある（**不可逆**）。

## 見直す条件

- オーナーがこの進行方針を撤回または置換した場合
- 連続処理が、固定 subject、scope、HEAD、独立レビュー、CI、技術ゲート、v2 record/readback、費用制約のいずれかと衝突した場合（衝突した側を黙って緩和せず、PM へ戻す）
- 承認を直接観測して記録できる窓口が ChatGPT 以外へ移る場合
- 本 scope が `docs/decisions.md` 以外へ広がりそうな場合（広げず Codex 技術 PM へ戻す）

## 次アクション

- [ ] Codex が受け入れ条件の照合を技術レビューより先に行う
- [ ] 高リスクの追加レビュー（Claude Code、または正規の独立候補。省略しない）
- [ ] 固定 HEAD の CI と、別主体による `HIGH_RISK_TECH_GATE` の確認（実装担当は passed を自己確定しない）
- [ ] 別 scope=`merge` の人間 approve と、v2 record の readback（本 implementation_start は流用しない）
- [ ] 記録 PR の merge と main の読み戻し
- [ ] 読み戻した main SHA で Issue #177 の manifest を再固定し、別 proposal で implementation_start を評価する（本 PR ではやらない）

---

# Decision: merge判断と実行の分離方針を上流Decision Logへ記録する（Issue #182）

Date: 2026-12-04
Status: Accepted
Related Issues: #182, #181
Related PRs: なし

## 決定事項

オーナーが採択した「mergeの判断と実行を分離し、既存権限と必要なゲートを満たすAIが実行できる」方針を、実効ルールの変更より先に、1件の Accepted 記録として残す。出典は採択コメント https://github.com/kikujizo/ai-dev-workflow/issues/82#issuecomment-7410448241 と、その対象である監査要件 https://github.com/kikujizo/ai-dev-workflow/issues/82#issuecomment-7410346872 である。実効ルールへ書く作業は https://github.com/kikujizo/ai-harness/issues/181 であり、本記録はその改定、下流同期、設定反映を含まない。

**Status: Accepted が表すもの**は、この設計判断の採択である。本 Issue https://github.com/kikujizo/ai-harness/issues/182 、上流 Issue https://github.com/kikujizo/ai-harness/issues/181 、下流 Issue https://github.com/kikujizo/ai-dev-workflow/issues/509 の `implementation_start`、`merge`、`settings_apply`、`execution` の承認ではない。本記録の implementation_start 承認 https://github.com/kikujizo/ai-harness/issues/182#issuecomment-7411702098 は、merge へ流用しない。

方針の中身は次の5点で、互いに置き換えない。

1. **判断と実行の分離**: merge可否の専門判断、独立レビュー、PM判定、CI、技術ゲート、不可逆操作の人間承認を、merge操作の実行者から分離する。規約変更が発効した後は、必要条件、GitHub権限、対象リポジトリへのアクセスを持つAIが、固定対象に対して既存ゲート成立後の merge 操作と readback を実行できる。
2. **Actor≠Gate と既存ゲートの維持**: 自己承認を禁止する。実装者は独立 verdict を作成しない。独立 verdict の代替もしない。高リスクでは scope 別の人間 approve を要求する。通常リスクの G1〜G6、高リスク分類、Codex の独立レビュー、必要な Claude Code 追加レビューと週3回上限、CI、技術ゲート、別 scope、v2 approval record と readback/validation を維持する。役割、承認、レビュー権限を新設しない。拡大しない。
3. **40桁 SHA の完全一致**: SHA は GitHub API から取得した40桁の値を、そのまま一貫して照合する。39桁など、桁が足りない値を推測で補完しない。PR の HEAD、base、main、レビュー、CI、proposal、approval record のいずれかが一致しない場合は、merge を停止する。自動照合の実装は、必要性を PM が別に評価する。本記録では実装しない。
4. **現行契約の適用と PR #546 の区別**: 現在の契約が変わるまでは、その契約を適用する。https://github.com/kikujizo/ai-dev-workflow/pull/546 は、Issue #182 が指定するとおり、既存契約の下で40桁 SHA の再検証、レビュー、CI、approval/readback の証拠が成立して完了した処理として区別する。本方針の適用例でも、遡及根拠でもない。本記録は PR #546 の本文、差分、承認を変更せず、その証拠を本エントリで再判定しない。記録時点に GitHub API から取得した値は、base `c94a5fd73d435197f7cb612bc3024b4aa5c02df0`、head `897ac5ed6f1b2d3c5ce6f7d21ab887b9b5ad7e3d`、merge commit `934568ad911be23243b2b3c506360c806ca97503`、`merged_at` `2026-12-04T12:07:31Z`（2026-12-04 21:07 JST）である。base、head、merge commit はいずれも40桁であり、本エントリは桁を補完していない。
5. **依存順**: 次の順で進める。前の段が GitHub 上で確認できるまで、次の段へ進まない。
   1. 本 Decision Log 記録の merge と main の readback。
   2. 上流 Issue #181 の新しい proposal、`implementation_start` 承認、route、実装、独立レビュー、CI、技術ゲート、別の merge 承認。
   3. 上流 main の readback。
   4. 下流 Issue #509 などを、scope と manifest の再評価と個別承認の対象として扱う。
   5. ChatGPT と Codex の `settings_apply` は、それぞれ別の proposal、承認、実適用、独立 readback とする。二度貼りを避けるため、両方とも最終の下流 main SHA の後に実施する。

## 背景・課題

オーナーは、merge の実行者を特定の AI に固定したまま止める状態を、判断とゲートを残したうえで解消する方針を採択した。上流の実効ルールには、全ゲート成立後に AI が merge できる契約と、役割表上の merge 禁止が並んでいる。その改定候補が Issue #181（https://github.com/kikujizo/ai-harness/issues/181）である。下流には、既存ゲート成立後のmerge実行者にChatGPTも加えることを提案した既存Checkpoint https://github.com/kikujizo/ai-dev-workflow/issues/509 がある。範囲が狭く、上流の反映後に再評価する対象である。

先に、判断、根拠、棄却案、下流同期と設定反映の順序、取り消し手順を、上流 `docs/decisions.md` へ1件残す。実効ファイル、役割文書、Workflow、権限、設定、下流リポジトリは、この記録では変えない。

上流 `AGENTS.md` の包括規則は、後続 AI が真実として参照する Decision Log への書き込みを `risk=high` とする。固定 base `8e894dc5d754bc8bec47aff0bd5dce579a0a421a` の該当箇所は https://github.com/kikujizo/ai-harness/blob/8e894dc5d754bc8bec47aff0bd5dce579a0a421a/AGENTS.md である。記録時点の上流 main も同じ SHA である。そのため本記録は高リスク Checkpoint として、独自の実装開始承認と、発効点では別 scope の承認を要する。

## 採用する方針

- 上記5点を、Issue #182 の本文と同じ意味で1件の Accepted Decision に記録する。
- 規約変更の発効後に merge を実行できるのは、必要条件、GitHub 権限、対象リポジトリへのアクセスを持ち、固定対象について既存ゲートが成立している AI である。
- 実行者を増やしても、判断、独立レビュー、PM 判定、CI、技術ゲート、高リスクの scope 別人間承認、v2 record の readback と validation は残す。
- SHA は API の40桁をそのまま照合する。不一致と桁不足は merge 停止である。
- PR #546 は当時の契約で完了した履歴として残し、新方針の説明例に使わない。
- Issue #181 と下流 Issue #509 などは、それぞれ独立した Checkpoint のまま、上の依存順でのみ進む。
- 設定の貼付は ChatGPT と Codex で分け、最終の下流 main SHA の後に行う。
- 本方針は、G1〜G6、高リスク分類、独立レビュー、週3回上限、CI、技術ゲート、別 scope、v2 record/readback、費用制約を新設も緩和もしない。追加課金は導入しない。

## 採用しない方針 / 却下した代替案

- **オーナーの方針採択を `implementation_start`、`merge`、`settings_apply`、`execution` の承認として使う**: メリットは、工程が一つに見えること。デメリットは、採択コメントが、未提示の固定 subject と proposal に対するそれらの承認ではないと明記していること。却下理由は、設計判断の採択と発効点の承認を分ける契約に反すること。
- **本 Decision Log の記録だけで merge 実行権を発効させる**: メリットは、記録と同時に実行者が増えること。デメリットは、実効ルール、権限、承認が未変更のまま実行権だけが先に立つこと。却下理由は、発効が Issue #181 と別 scope の承認に属すること。
- **PR #546 を新方針の遡及適用例にする、または本記録で PR #546 を変更する**: メリットは、直近の完了例を新方針の説明に使えること。デメリットは、当時の契約と承認の意味が後から変わること。却下理由は、契約が変わるまでは現行契約を適用する、という判断4に反すること。
- **Issue #181 の実効ルール変更、または下流 Issue #509 の本文と manifest の変更を本記録に同梱する**: メリットは、依存する変更が一度に見えること。デメリットは、承認 subject、manifest、リスクが混ざること。却下理由は、それぞれを独立 Checkpoint として保つ、という判断5に反すること。
- **ChatGPT と Codex の設定反映を1回にまとめ、最終の下流 main SHA より前に貼る**: メリットは、貼付回数が減って見えること。デメリットは、上流と下流の版が揃う前の貼付になり、二度貼りが残ること。却下理由は、設定を別々に扱い、両方とも最終下流 SHA の後に行う、という判断5に反すること。
- **39桁などの SHA を推測で40桁へ補完する、または HEAD、base、main、レビュー、CI、proposal、record の不一致のまま merge する**: メリットは、転記ミスで処理が止まらないこと。デメリットは、別 HEAD や別 proposal への承認流用になること。却下理由は、API の40桁をそのまま照合し、不一致では停止する、という判断3に反すること。
- **実装者が自分の独立 verdict を作る、または自己承認する**: メリットは、担当の往復が減ること。デメリットは、Actor≠Gate が崩れること。却下理由は、実装者と独立 verdict、および高リスクの人間承認を分ける、という判断2に反すること。
- **G1〜G6、高リスク分類、Codex 独立レビュー、Claude Code 追加レビューの週3回上限、CI、技術ゲート、別 scope、v2 record/readback を緩めて実行者を増やす**: メリットは、手順が短く見えること。デメリットは、実行者の分離が判断とゲートの省略にすり替わること。却下理由は、既存ゲートを維持し、役割、承認、レビュー権限を新設も拡大もしない、という判断2に反すること。
- **自動 SHA 照合を本 Checkpoint で実装する**: メリットは、桁不足を機械的に止められること。デメリットは、Decision Log 追記の範囲を超えること。却下理由は、必要性を PM が別に評価する、という判断3に反すること。
- **実行者を増やすために追加課金のある経路を導入する**: メリットは、候補が増えること。デメリットは、費用制約を超えること。却下理由は、追加課金なしを維持するスコープに反すること。

## 判断理由

- 出典を採択コメント1件と、その対象である監査要件1件に固定し、Issue #182 の判断1〜5と同じ意味で5点へ分けた。要約が採択を超えないようにした。
- 実行者を判断者から分けることと、既存ゲートを残すことは同時に必要である。片方だけでは、役割、承認、レビュー権限を新設も拡大もしない、という条件を満たせない。
- PR #546 の API 観測値を40桁のまま書き、新方針の例から外すことで、完了済みの処理とこれからの契約変更を混ぜない。
- Issue #181 と下流 Issue #509 などを独立のまま依存順に置くことで、記録の merge が実効ルールや下流同期の承認にならない。
- SHA の完全一致、桁不足の拒否、不一致時の停止、自己承認禁止、Actor≠Gate を判断本文に置いた。
- Accepted の意味を同じエントリに書くことで、記録の merge を merge 実行権の発効と読む事故を防ぐ。
- 包括規則により、この追記自体が `risk=high` である。不可逆4カテゴリへ直接該当しないことを理由に、通常リスクへ下げない。

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本 Checkpoint（`docs/decisions.md` への記録追記）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当。費用制約は維持し、追加課金は導入しない
- ③ 権限・パイプライン自己変更: 非該当。`AGENTS.md`、`CLAUDE.md`、役割文書、Workflow、権限、設定は変更しない
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** 後続 AI が本エントリを正本として判断に使うため、`risk=high` とする。不可逆4カテゴリへ直接該当しないことを理由に通常リスクへ下げない。

最大の懸念は、Accepted を merge 実行権の発効と読み、独立レビュー、CI、技術ゲート、別 scope の承認を欠いたまま後続を発効させることである。本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

## 影響範囲

- `docs/decisions.md`（本エントリの追記のみ）
- 変更しない: 既存の Decision 本文、`AGENTS.md`、`CLAUDE.md`、役割文書、Workflow、権限、設定、Issue #181（https://github.com/kikujizo/ai-harness/issues/181）の本文と manifest、下流リポジトリ、下流 Issue #509（https://github.com/kikujizo/ai-dev-workflow/issues/509）の本文と manifest、PR #546（https://github.com/kikujizo/ai-dev-workflow/pull/546）

本記録の反映だけでは、merge 実行権も実効ルールも設定も変わらない。

## 取り消し手順

- 記録 PR の merge 前に判断を撤回する場合は、PM へ差し戻し、当該 PR を発効させない。
- merge 後に記録自体を取り消す場合は、別の承認済み Checkpoint で、当該 PR の revert、または履歴を保持した `Superseded` の記録を行う。正本への書き込みは包括規則に該当するため、その時点のリスク分類、独立レビュー、CI、技術ゲート、必要な人間承認を新規に成立させる。古い承認は流用しない。
- 文書の revert は可能である。後続 AI が本記録を参照して既に実施した操作の副作用は、記録の訂正や revert だけでは戻せない場合がある（**不可逆**）。撤回時は、その影響を別途評価する。
- 本記録の撤回だけでは、Issue #181 と下流 Issue の実効ルールは変わらない。未発効なら発効を止めて再評価する。発効済みの契約変更を戻す場合は、別 Checkpoint で対象ファイルを整合して戻す。

## 見直す条件

次のいずれかが起きた場合は、本記録を黙って改訂せず、別途 PM 評価へ戻す。

- オーナーがこの方針を撤回または置換した場合
- 本方針が、必要なゲートと衝突した場合（衝突した側を黙って緩和せず、PM へ戻す）
- 40桁の SHA、または実際の利用権限を確認できない場合
- 本 scope が `docs/decisions.md` 以外へ広がりそうな場合（広げず Codex 技術 PM へ戻す）

## 次アクション

- [x] Cursor が `docs/decisions.md` へ本エントリを追記し、Issue #182 専用の記録 PR を作成する
- [ ] Codex が固定 HEAD で、受け入れ条件の照合を技術レビューより先に行う。実装者は独立 verdict を作成しない
- [ ] 高リスクの追加レビュー。実装依頼 https://github.com/kikujizo/ai-harness/issues/182#issuecomment-7412088660 は、今週の Claude Code 追加レビュー起動記録が 3/3 のため Claude Code を起動しない、と記録している。週3回上限の規則自体は維持する。適格な別 AI 候補で確保し、候補がなければ省略せず `blocked` とする
- [ ] 固定 HEAD の期待 CI と、別主体による `HIGH_RISK_TECH_GATE` の確認。実装担当は `passed` を自己確定しない
- [ ] 別 scope=`merge` の人間 approve と、v2 record の readback。subject は `pr:#<N>@<40-hex HEAD>` とする。本 implementation_start は流用しない
- [ ] 記録 PR の merge と main の readback。本 PR では merge しない
- [ ] 読み戻した上流 main SHA の後に、Issue #181 を新しい proposal から評価する（本 PR ではやらない）
- [ ] 上流 main の readback の後に、下流 Issue #509 などの scope と manifest を再評価し、個別承認する（本 PR ではやらない）
- [ ] ChatGPT と Codex の `settings_apply` は、最終の下流 main SHA の後に、別 proposal、別承認、実適用、独立 readback として扱う（本 PR ではやらない）

---

# Decision: Claude Code追加レビューの週次上限撤廃を実効前に記録する（Issue #185）

Date: 2026-12-05
Status: Accepted
Related Issues: #185, #184
Related PRs: なし

## 決定事項

オーナーが採択した、Claude Code追加レビューの週次上限を撤廃する方針を、実効ルールの変更より先に、1件の Accepted 記録として残す。出典は https://github.com/kikujizo/ai-dev-workflow/issues/536#issuecomment-7429633249 。親Checkpointは https://github.com/kikujizo/ai-harness/issues/184 。本記録の対象は https://github.com/kikujizo/ai-harness/issues/185 であり、実効ルール、役割文書、下流同期、設定反映、タスク登録、実ホスト実行を含まない。

**Status: Accepted が表すもの**は、この採択方針の記録である。実効ルールの発効ではない。本 Issue https://github.com/kikujizo/ai-harness/issues/185 の `implementation_start` 承認 https://github.com/kikujizo/ai-harness/issues/185#issuecomment-7434768197 は、proposal https://github.com/kikujizo/ai-harness/issues/185#issuecomment-7433111410 の `scope=implementation_start` と `proposed_route=cursor` にだけ対応する。`merge`、`settings_apply`、`execution` へ流用しない。subject は `issue:#185@sha256:12a1bcb6e303` である。

方針の中身は次の4点で、互いに置き換えない。

1. **撤廃する対象**: Claude Code追加レビューの週次回数、残数照合、残数不明時の停止を廃止する。オーナー指示の文言は「Claude Codeはいつでも使えます。週次制限は無意味なので現時点から破棄」である。
2. **実効までの境界**: 本 Decision Log の追記と、その記録PRの merge だけでは実効ルールは変わらない。上流の実効ルールと必要な役割文書、および下流文書の別 Checkpoint が完了するまでは、現行 `AGENTS.md` の週次計数、上限、残数照合、残数不明時の停止を適用する。固定 base `952fbcc3ea7a753d5c2c801ee59efa259afa1d6e` の正本は https://github.com/kikujizo/ai-harness/blob/952fbcc3ea7a753d5c2c801ee59efa259afa1d6e/AGENTS.md の「Claude Code追加レビューの週次計数（正本）」である。記録時点の上流 main も同じ SHA である。
3. **維持する安全契約**: 高リスク案件の追加レビュー必須、レビュー独立、自己レビュー禁止、Claude Code自身が実装した場合の独立レビュー、既存の承認境界、その他の技術ゲートを維持する。週次上限だけを撤廃する採択であり、安全ゲートは緩和しない。高リスク追加レビューは省略しない。現行規則の下で Claude Code を起動できないときは、適格な独立AI候補へ振り向け、候補がなければ `blocked` とする。
4. **この記録が発効させないもの**: 実効ルール変更、下流同期、設定反映、レビュー省略。既存 Decision 本文は変更しない。Issue #173（https://github.com/kikujizo/ai-harness/issues/173）の週3回の数え方と、Issue #182（https://github.com/kikujizo/ai-harness/issues/182）の週3回上限維持の文言も、本記録では書き換えず、`Superseded` にもしない。

## 背景・課題

オーナーは、Claude Codeの週次レビュー上限を現時点から破棄すると指示した。記録コメントは、正本に週次上限の記述が残っているため、指示の記録と、正本および下流の更新を分ける、と述べている。親 Issue #184（https://github.com/kikujizo/ai-harness/issues/184）は、その採択を上流と下流へ矛盾なく反映する順序を、Decision Log の先行記録から始めると定めている。

Issue #185（https://github.com/kikujizo/ai-harness/issues/185）は、その先行記録だけを扱う。承認済みの範囲は、採択方針の記録と実効開始を分け、実効ルールと上下流文書の別 Checkpoint が完了するまでは現行の週次計数を適用する、と定めている。

上流 `AGENTS.md` の包括規則は、後続 AI が真実として参照する Decision Log への書き込みを `risk=high` とする。固定 base `952fbcc3ea7a753d5c2c801ee59efa259afa1d6e` の該当箇所は https://github.com/kikujizo/ai-harness/blob/952fbcc3ea7a753d5c2c801ee59efa259afa1d6e/AGENTS.md である。そのため本記録は高リスク Checkpoint として、独自の実装開始承認と、発効点では別 scope の承認を要する。

## 採用する方針

- 上記4点を、Issue #185 の受け入れ条件と同じ意味で1件の Accepted Decision に記録する。
- 撤廃対象は、週次回数、残数照合、残数不明時の停止である。
- 上流の実効ルールと役割文書、および下流文書の同期が GitHub 上で確認できるまで、現行 `AGENTS.md` の週次計数を適用する。
- 高リスク追加レビューの必須、レビュー独立、自己レビュー禁止、実装者本人に対する独立レビュー、承認境界、技術ゲートは残す。
- 本記録の反映後も、実効ルール変更、下流同期、設定反映、レビュー省略は未発効のままである。
- 既存 Decision 本文は履歴として残す。過去エントリの Status 変更が必要かは、実効ルール同期の別 Checkpoint が判断する。本記録はその書き換えを許可しない。
- 依存順は次のとおりとする。前の段が GitHub 上で確認できるまで、次の段へ進まない。
  1. 本 Decision Log 記録の merge と main の readback。
  2. 読み戻した上流 main SHA の後に、親 Issue #184 の順序に従い、上流 `AGENTS.md` と必要な役割文書から週次計数、上限、残数不明時の停止を除く別 Checkpoint。
  3. その上流 main の readback の後に、下流 `ai-dev-workflow` の既存契約を維持して同期する別 Checkpoint。
  4. 設定反映、タスク登録、AI設定への貼付、実ホスト実行は、それぞれの別対象と別 scope に残す。

## 採用しない方針 / 却下した代替案

- **オーナー採択、または本 Accepted を、現行 `AGENTS.md` の週次計数を今すぐ止める許可として使う**: メリットは、オーナーの「現時点から破棄」を記録と同時に運用へ載せられること。デメリットは、承認済みの Issue #185 が、同期完了までは現行の週次計数を適用すると分けていること。却下理由は、採択の記録と実効開始を分ける契約に反すること。
- **本記録の merge を、実効ルール変更、下流同期、設定反映、レビュー省略の発効として使う**: メリットは、後続の工程が一度に進んで見えること。デメリットは、未変更の実効ルールと承認が先に飛ばされること。却下理由は、それらが別 Checkpoint と別 scope に属すること。
- **本記録の `implementation_start` 承認を `merge`、`settings_apply`、`execution` に流用する**: メリットは、承認が一つに見えること。デメリットは、scope と subject が違うこと。却下理由は、実装開始承認を発効点へ流用しない契約に反すること。
- **`AGENTS.md`、`CLAUDE.md`、役割文書、下流、設定、タスク、実ホストの変更を本記録に同梱する**: メリットは、依存する変更が一度に見えること。デメリットは、manifest、subject、リスクが混ざること。却下理由は、Issue #185 の変更対象が `docs/decisions.md` の追記1件であること。
- **週次記録が上限に達していること、または将来撤廃されることを理由に、高リスク追加レビューを省略する**: メリットは、起動できない Claude Code を待たずに通過できること。デメリットは、必須レビューが欠けること。却下理由は、省略を禁止し、適格な独立候補がなければ `blocked` とする契約に反すること。
- **既存 Decision 本文を本 PR で書き換え、または `Superseded` にする**: メリットは、週3回の古い文言と新しい採択が同じファイルで矛盾して見えなくなること。デメリットは、過去の判断の意味が後から変わること。却下理由は、既存本文と過去の判断を変更しない、という受け入れ条件に反すること。
- **`docs/decisions.md` だけの差分であることを理由に通常リスクへ下げる**: メリットは、発効点の人間承認を省略できること。デメリットは、後続 AI が誤った正本を承認済みルールと読むこと。却下理由は、包括規則が Decision Log への書き込みを `risk=high` とすること。
- **本エントリで `HIGH_RISK_TECH_GATE: passed` を宣言する**: メリットは、記録と同時に技術ゲートが済んだように見えること。デメリットは、実装担当が別主体の判定を先取りすること。却下理由は、技術ゲートの最終判定を実装担当が自己確定しない契約に反すること。
- **実装者が自分の独立 verdict を作る**: メリットは、担当の往復が減ること。デメリットは、レビュー独立が崩れること。却下理由は、自己レビューを禁止する契約に反すること。

## 判断理由

- 出典をオーナー指示の記録1件に固定し、Issue #185 の受け入れ条件と同じ意味で4点へ分けた。要約が採択を超えないようにした。
- 撤廃対象を週次回数、残数照合、残数不明時の停止に限った。高リスク追加レビューの必須、独立性、自己レビュー禁止、実装者本人の独立レビュー、承認境界、技術ゲートは同じエントリに残した。
- Accepted の意味を同じエントリに書いた。記録の merge を、週次上限の運用停止や実効ルールの発効と読む事故を防ぐ。
- 既存の Issue #173（https://github.com/kikujizo/ai-harness/issues/173）と Issue #182（https://github.com/kikujizo/ai-harness/issues/182）の本文を残すことで、過去の週3回の判断を本記録が黙って無効にしたことにはならない。
- 依存順を親 Issue #184 の順序に合わせ、記録の merge が上流改定や下流同期の承認にならないようにした。
- 包括規則により、この追記自体が `risk=high` である。不可逆4カテゴリへ直接該当しないことを理由に、通常リスクへ下げない。

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本 Checkpoint（`docs/decisions.md` への記録追記）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当。費用制約は維持し、追加課金は導入しない
- ③ 権限・パイプライン自己変更: 非該当。`AGENTS.md`、`CLAUDE.md`、役割文書、Workflow、権限、設定は変更しない
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** 後続 AI が本エントリを正本として判断に使うため、`risk=high` とする。不可逆4カテゴリへ直接該当しないことを理由に通常リスクへ下げない。

最大の懸念は、Accepted を週次上限の即時廃止と読み、現行の週次計数、独立レビュー、別 scope の承認を欠いたまま後続を発効させることである。本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

## 影響範囲

- `docs/decisions.md`（本エントリの追記のみ）
- 変更しない: 既存の Decision 本文、`AGENTS.md`、`CLAUDE.md`、役割文書、Workflow、権限、設定、タスク、実ホスト、Issue #184（https://github.com/kikujizo/ai-harness/issues/184）の本文、下流リポジトリ

本記録の反映だけでは、週次上限の運用も、実効ルールも、設定も変わらない。同期完了までは現行 `AGENTS.md` の週次計数を適用する。

## 取り消し手順

- 記録 PR の merge 前に判断を撤回する場合は、PM へ差し戻し、当該 PR を発効させない。
- merge 後に記録自体を取り消す場合は、別の承認済み Checkpoint で、当該 PR の revert、または履歴を保持した `Superseded` の記録を行う。正本への書き込みは包括規則に該当するため、その時点のリスク分類、独立レビュー、CI、技術ゲート、必要な人間承認を新規に成立させる。古い承認は流用しない。
- 文書の revert は可能である。後続 AI が本記録を参照して既に実施した操作の副作用は、記録の訂正や revert だけでは戻せない場合がある（**不可逆**）。撤回時は、その影響を別途評価する。
- 本記録の撤回だけでは、未着手の実効ルール同期は始まらない。同期が既に発効している場合は、別 Checkpoint で対象ファイルを整合して戻す。

## 見直す条件

次のいずれかが起きた場合は、本記録を黙って改訂せず、別途 PM 評価へ戻す。

- オーナーがこの採択方針を撤回または置換した場合
- 実効ルール同期が、維持するとした安全契約と衝突した場合（衝突した側を黙って緩和せず、PM へ戻す）
- 過去エントリの週3回の文言を、本記録の承認で書き換える必要が生じた場合（本記録では書き換えない）
- 本 scope が `docs/decisions.md` 以外へ広がりそうな場合（広げず Codex 技術 PM へ戻す）

## 次アクション

- [x] Cursor が `docs/decisions.md` へ本エントリを追記し、Issue #185 専用の記録 PR を作成する
- [ ] Codex が固定 HEAD で、受け入れ条件の照合を技術レビューより先に行う。実装者は独立 verdict を作成しない
- [ ] 高リスクの追加レビュー。route 確定 https://github.com/kikujizo/ai-harness/issues/185#issuecomment-7434805022 は、現行週次記録が 3/3 のため Claude Code を起動しない、と記録している。本エントリはその計数を再監査しない。同期完了までは現行の週次計数を適用し、追加レビューは省略しない。適格な別 AI 候補で確保し、候補がなければ `blocked` とする
- [ ] 固定 HEAD の期待 CI と、別主体による `HIGH_RISK_TECH_GATE` の確認。実装担当は `passed` を自己確定しない。自動 trigger の期待 workflow は、固定 base 上の `Issue manifest diff` と `Fail-closed success propagation` である。`Harness dispatch pilot` は `workflow_dispatch` のみのため、この自動ゲートの期待集合に入れない
- [ ] 別 scope=`merge` の人間 approve と、v2 record の readback。subject は `pr:#<N>@<40-hex HEAD>` とする。本 implementation_start は流用しない
- [ ] 記録 PR の merge と main の readback。本 PR では merge しない
- [ ] 読み戻した上流 main SHA の後に、親 Issue #184 の順序で、上流の実効ルールと必要な役割文書から週次計数を除く別 Checkpoint を評価する（本 PR ではやらない）
- [ ] その上流 main の readback の後に、下流 `ai-dev-workflow` を同期する別 Checkpoint を評価する（本 PR ではやらない）
- [ ] 設定反映、タスク登録、AI設定への貼付、実ホスト実行は、別対象と別 scope のままにする（本 PR ではやらない）

---

# Decision: 初回workflow導入に限る期待集合の例外を発効前に記録する（Issue #212）

Date: 2026-12-18
Status: Accepted
Related Issues: #212
Related PRs: #215

## 決定事項

baseにworkflowが1本も無いリポジトリへ初めてworkflowを導入するPRに限り、承認manifest内の新規workflowを期待集合に含め、`CI_STATUS` を判定できるようにする。条件の正本は `AGENTS.md`「初回workflow導入PRの限定例外」とし、`.agents/skills/pm-review/SKILL.md` は正本を参照する。既存の条文は変えない。それ以外のPRの期待集合と判定、`CI_STATUS` の値、G4、独立レビュー、承認、fail-closedも変えない。

**Status: Accepted が表すもの**は、この設計判断の記録である。実効ルールの発効、導入先での適用、merge承認を意味しない。`implementation_start` の承認は、`merge`、`settings_apply`、`execution` へ流用しない。本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

**発効と適用の確認条件**は次のとおりとする。本Decision Logの追記、または当該PRのmergeだけでは、どれも成立しない。

1. **正本の発効**: 当該PRが `kikujizo/ai-harness` の `main` へmergeされた後、GitHubから取得した `main` のSHAで、`AGENTS.md` とSkillの「初回workflow導入PRの限定例外」が、mergeしたPRの固定HEADと同文であることを確認し、記録した時点で発効する。`kikujizo/ai-harness` 自身への適用も、これで成立する。
2. **導入先への適用と同期**: 導入先ごとに判定する。正本の発効後、GitHubから取得した導入先の `main` のSHAで、`AGENTS.md` の同節が、発効した正本の `AGENTS.md` の同節と同文であることを確認し、記録した時点で成立する。導入先がpm-review Skillを置いている場合は、そのSkillの同節が、発効した正本のSkillの同節と同文であることも確認する。見出しの階層と番号だけの違いは、同文とみなす。同文でない場合は成立しない。
3. **記録する項目**: 対象リポジトリ、同節を取り込んだmerge済みPRのURLと固定HEAD（40桁。複数に分かれた場合は最後のPR。初期commitに含まれPRが無い場合は、その旨）、確認した `main` のSHA（40桁）、比べた正本のSHA（40桁。1ではmergeしたPRの固定HEAD、2では発効を確認した正本の `main` のSHA）、確認したファイルと節、確認日時、確認者。記録先は、正本の発効はIssue #212、導入先はそのPR、PRが無い場合は対象のIssueとする。
4. **確認できない場合**: 未発効または未同期として扱い、限定例外を適用しない。対象PRは `CI_STATUS: unknown` で停止し、`passed` にも `not-applicable` にもしない。
5. **既存PR**: 1または2の記録より前に作成されたPRへは、PRごとに適用を認めるPM評価が記録されるまで適用せず、4と同じ扱いにする。

## 背景・課題

Issue #212（https://github.com/kikujizo/ai-harness/issues/212）は、baseにworkflowが無く、承認済みIssueが初回workflow導入と自然CI成功を要求する高リスクPRを、既存の `CI_STATUS` のまま判定できる契約を求めている。起票時に参照した正本は https://github.com/kikujizo/ai-harness/blob/1d06d1c61998df2f8d9f5464208ac8c671675e3b/AGENTS.md#L678-L728 である。そこでは期待集合をPRのbase SHAから確定し、base SHA上に当該PR操作へ適用される自動workflowが0本であることを確認できた場合だけ `not-applicable` とする。非CIだけを根拠に、初回workflowの成功へ読み替える経路は無い。

事例は https://github.com/kikujizo/recipe-memo/pull/18 と https://github.com/kikujizo/recipe-memo/issues/17 である。固定事例は base `1055bad47dcbc75761533d5655e201c32f3dee8f`、HEAD `898ac5c271cd69715720dba2f05c84a41c06e5ef` で、baseのworkflowは0本であり、自然pushによるCI成功が要求されていた。PM判定は https://github.com/kikujizo/recipe-memo/pull/18#issuecomment-7774205229 、X3原文は https://github.com/kikujizo/recipe-memo/pull/18#issuecomment-7771472780 、G4記録は https://github.com/kikujizo/recipe-memo/pull/18#issuecomment-7761090001 、事例runは https://github.com/kikujizo/recipe-memo/actions/runs/49254953582 である。この事例は契約の動機である。本エントリのAcceptedによって、recipe-memoへ適用済みにはしない。

`AGENTS.md` と `.agents/skills/pm-review/SKILL.md` の変更は、カテゴリ③に該当する。Decision Logへの書き込みは、後続AIが参照する正本の変更として、包括規則により `risk=high` である。

## 採用する方針

限定例外は、合格の条件を6項目のチェックリストで定め、1つでも確認できなければ停止する方式にする。停止時の値の決め方も、1つに定める。

採用しなかった案は次のとおり。

- 自然CIを必須とするPR全般へ広げる案: baseにworkflowがあるPRの判定にも条件が及び、Issue #212の対象を超える
- 既存の「期待workflowの確定」と「`CI_STATUS`」を書き換える案: 通常PRの判定が変わる読み方を生む
- Skillに条件を再掲する案: 正本と食い違う
- 証拠不足を `passed` または `not-applicable` にする案、`CI_STATUS` の値を増やす案、レビューや承認を免除する案

## 判断理由

対象を初回導入だけに絞り、既存の条文を残すことで、通常PRへの影響を避けた。分岐ごとの手順を並べる書き方では、書き漏らした組み合わせが誤った合格につながる。合格の条件だけを列挙すれば、書かれていない状態はすべて停止になる。

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本Checkpoint（`AGENTS.md`、`.agents/skills/pm-review/SKILL.md`、`docs/decisions.md`）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当。追加費用は導入しない
- ③ 権限・パイプライン自己変更: 該当。`AGENTS.md` と `.agents/skills/pm-review/SKILL.md` の変更は、正本とAIエージェント設定の変更である
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** Decision Logへの書き込みは、後続AIが本エントリを正本として判断に使う。カテゴリ③と包括規則の双方に該当するため、`risk=high` とする。片方だけを見て通常リスクへ下げない。

最大の懸念は、Acceptedまたはmergeを発効と読み、mainのreadback、導入先の確認、独立レビュー、別scopeの承認を欠いたまま後続を進めることである。本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

## 影響範囲

- `AGENTS.md`（「`CI_STATUS`」の後に「初回workflow導入PRの限定例外」を追加。既存の条文は変更しない）
- `.agents/skills/pm-review/SKILL.md`（手順8の後に、正本を参照する同名の節を追加。既存の手順は変更しない）
- `docs/decisions.md`（本エントリの末尾追記のみ）
- 変更しない: 既存のDecision本文、workflow、検証スクリプト、役割定義、その他の文書、recipe-memoのコードとPR

本記録の追記と、当該PRのmergeだけでは、実効ルールは発効しない。導入先への適用も、既存PRへの適用も、この記録だけでは起きない。

## 取り消し手順

- 記録を含むPRのmerge前に判断を撤回する場合は、PMへ差し戻し、当該PRを発効させない。
- merge後に記録または条文を取り消す場合は、別の承認済みCheckpointで、当該PRのrevert、または履歴を保持した `Superseded` の記録を行う。正本とDecision Logへの書き込みはカテゴリ③および包括規則に該当するため、その時点のリスク分類、独立レビュー、CI、技術ゲート、必要な人間承認を新規に成立させる。古い承認は流用しない。
- 文書のrevertは可能である。後続AIが本記録を参照して既に実施した操作の副作用は、記録の訂正やrevertだけでは戻せない場合がある（**不可逆**）。撤回時は、その影響を別途評価する。
- 本記録の撤回だけでは、未着手の導入先同期は始まらない。同期が既に発効している場合は、別Checkpointで対象を整合して戻す。

## 見直す条件

次のいずれかが起きた場合は、本記録を黙って改訂せず、別途PM評価へ戻す。

- 限定例外を、base上にworkflowが1本以上あるPRへ広げる必要が生じた場合（本記録では広げない）
- 既存の `CI_STATUS` の値では判定できない事例が出た場合（本記録では値を足さない）
- 導入先の同期が、維持するとしたG4、独立レビュー、承認、fail-closedと衝突した場合（衝突した側を黙って緩和せず、PMへ戻す）
- 本scopeが、指定の3ファイル以外へ広がりそうな場合（広げずCodex技術PMへ戻す）

## 次アクション

- [x] Cursor が `AGENTS.md`、`.agents/skills/pm-review/SKILL.md`、`docs/decisions.md` の指定箇所へ、本契約と本エントリを追記する
- [ ] 固定HEADのレビュー。受け入れ条件の照合を技術レビューより先に行う。実装者は独立レビューを確定しない
- [ ] 必要な独立レビュー。実装者自身は、そのレビューを代行しない
- [ ] 固定HEADのCIと、実装者以外の別主体による技術ゲート。実装担当は `HIGH_RISK_TECH_GATE: passed` を自己確定しない
- [ ] 別scopeの発効点承認と、必要なreadback。subjectは対象scopeの現行契約に従う。`implementation_start` の承認はmergeへ流用しない
- [ ] merge後に、「発効と適用の確認条件」の1と3に従って正本の発効を確認し、記録する
- [ ] 導入先ごとに、「発効と適用の確認条件」の2と3に従って適用と同期を確認し、記録する。既存PRへの適用は同5に従う（本記録ではrecipe-memoへ適用しない）

---

# Decision: 配送・受領の事実を、AIの種類によらず証拠に基づいて記録する（Issue #214）

Date: 2026-12-19
Status: Accepted
Related Issues: #214, #25, #188
Related PRs: 本エントリを追加するPR

## 決定事項

通常のIssue/PRコメントへ配送・送信・受領の事実を記録する条件と、状態の定義を、`AGENTS.md`「配送・受領の事実記録（正本）」の1か所に置く。本エントリでは再定義しない。既存の条文は変えない。

上流と下流の順序は次のとおりとする。

1. `kikujizo/ai-harness` で、独立レビュー、CI、技術ゲート、別scopeの人間承認を満たしてmergeし、`main` を読み戻して反映を確認する。
2. 1の確認後に限り、`ai-dev-workflow` への同期が必要かをPMが判断する。必要な場合は、別のCheckpointでmanifestとbaseを固定し、独立レビュー、承認、発効の条件を個別に満たす。

上流のmergeだけで、下流へ適用済みとはしない。下流のIssueは、本Checkpointでは作成しない。

## 背景・課題

Issue #214（https://github.com/kikujizo/ai-harness/issues/214）は、配送と受領の記録を、AIサービスの種類ではなく、実際の記録者、既存の書込権限、確認できる証拠で扱うことを求めている。記録者の原則は https://github.com/kikujizo/ai-harness/issues/25 、全体の監査は https://github.com/kikujizo/ai-harness/issues/188 にある。送信元の成功応答を、相手の受領と読み替える余地が残っていた。

## 採用する方針

投稿してよい条件と、配送の状態を分けて定める。投稿の条件を1つでも確認できなければ投稿せず、配送結果の証拠だけが足りない場合は、証拠不足を示す状態で記録する。

採用しなかった案は次のとおり。

- AIサービスごとの許可リストや禁止リストを作る案: サービスが増減するたびに改訂が要り、実際の権限とも食い違う
- 役割文書やSkillにも状態の定義を置く案: 正本と食い違う
- 証拠不足のときは何も記録しない案: 配送の結果が分からないという事実が残らない

## 判断理由

状態を証拠だけで決めれば、どのAIが記録しても同じ結果になる。書込権限と役割の制限は既存の規則のまま残すため、権限は広がらない。

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本Checkpoint（`AGENTS.md`、`docs/decisions.md`）について:

- ① 秘匿・個人情報: 非該当。記録に載せないものを正本で定める
- ② 課金: 非該当。追加費用は導入しない
- ③ 権限・パイプライン自己変更: 該当。`AGENTS.md` は正本である。書込権限そのものは変えない
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** Decision Logへの書き込みは、後続AIが本エントリを正本として判断に使う。`risk=high` とする。本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

## 影響範囲

- `AGENTS.md`（「出力契約（正本）」の箇条書きの後に「配送・受領の事実記録（正本）」を追加。既存の条文は変更しない）
- `docs/decisions.md`（本エントリの末尾追記のみ）
- 変更しない: 既存のDecision本文、Skill、役割文書、workflow、検証スクリプト、過去の記録、`ai-dev-workflow`

## 取り消し手順

- merge前に撤回する場合は、PMへ差し戻し、当該PRを発効させない。
- merge後に取り消す場合は、別の承認済みCheckpointで、当該PRのrevert、または履歴を保持した `Superseded` の記録を行う。その時点のリスク分類、独立レビュー、CI、技術ゲート、必要な人間承認を新規に成立させ、古い承認recordを流用しない。
- 既に送信や受領された事実は、記録を戻しても取り消されない（**不可逆**）。

## 見直す条件

次のいずれかが起きた場合は、本記録を黙って改訂せず、別途PM評価へ戻す。

- 定めた状態では表せない配送の事例が出た場合
- 既存の書込制限や、正式レビュー・承認の規則と衝突した場合
- 本scopeが、指定の2ファイル以外へ広がりそうな場合

## 次アクション

- [x] Cursor が `AGENTS.md` と `docs/decisions.md` の指定箇所へ、正本の節と本エントリを追記する
- [ ] 固定HEADの独立レビュー。実装者自身は代行しない
- [ ] 固定HEADのCIと、実装者以外の別主体による技術ゲート
- [ ] 別scopeの発効点承認とreadback。`implementation_start` の承認はmergeへ流用しない
- [ ] merge後に `main` を読み戻し、反映をIssue #214へ記録する
- [ ] その後、`ai-dev-workflow` への同期が必要かをPMが判断する

---

# Decision: オーナーへの確認は、元に戻せない操作・課金・この決まりをゆるめる変更の3つだけにする（Issue #217）

Date: 2026-12-19
Status: Accepted
Related Issues: #217, #188
Related PRs: 本エントリを追加するPR

## 決定事項

オーナー（人間）の確認が必要なのは、元に戻せない操作、課金、この決まりをゆるめる変更の3つだけとする。定義は `AGENTS.md`「オーナーへ確認する操作（正本）」の1か所に置く。高リスクの実装開始と merge は、この3つに当たらない限り確認しない。高リスクPRの merge は、同ファイル「高リスクのmerge条件」を満たしたときにAIが行う。

本Issueの実装開始と merge の根拠は、2026-12-19 にオーナーが対話で述べた次の決定である。これは新しい規則の先取りではなく、この改定を merge まで進めることへの個別の指示である。他の案件へ流用しない。`HUMAN_APPROVAL_RECORD: v2` は、本Issueについては作成しない。

1. merge は、高リスクでも AI のゲートを設計どおり通ったら行う。merge 承認はやめる。
2. 技術判断はしない。確認が要るのは、元に戻せない操作と、課金が発生する場合である。それ以外は、基本ルールに沿っている限り確認しない。発言の「課金を指せる場合」は、課金が発生する場合と解釈した。
3. merge 承認も不要である。
4. 規則文書の変更も、この歯止めつきで、事前の確認なしに進めてよい。歯止めは、元に戻せない操作と課金は確認するという決まり自体をゆるめるときだけ、必ず確認する。

## 背景・課題

それまでは、高リスクの実装開始と、merge・設定反映・実行の直前に、人間の approve/deny を求めていた。オーナーは技術判断をしない。AI のゲートを通った merge を、人間が止める手続きは使わない。

関連する改定計画は https://github.com/kikujizo/ai-harness/issues/188#issuecomment-7848524211 、先行適用の記録は https://github.com/kikujizo/ai-harness/pull/216#issuecomment-7848421608 である。

## 採用する方針

- 確認の定義は `AGENTS.md`「オーナーへ確認する操作（正本）」だけに置く。他のファイルは参照にする
- 高リスクの意味は、高リスクの merge 条件と追加レビューが必須であることとする。4カテゴリ、包括規則、high と normal の境界は変えない
- 高リスクでも、PM評価で `route` を確定する。`implementation_start` と `PROPOSED_ROUTE` は廃止し、過去の記録を読むための互換説明を1か所に残す
- `HUMAN_APPROVAL_RECORD: v2` は、残る scope（`merge`、`settings_apply`、`execution`）について残す。`scope=merge` は、正本の3項目に当たる場合だけ使う
- 基準、knowledge、Skill、inbox の昇格や停止は、実装AIと別の主体によるレビューの approve を要する。発火回数などの証拠と、AIが自分だけで昇格できないことは変えない
- 独立レビュー、追加レビュー、CI判定、レビュー担当の条件は変えない

## 採用しない方針 / 却下した代替案

- 高リスクの merge を、これまでどおり人間の approve のあとで行う案: オーナーは技術判断をしないため却下
- 確認をすべてなくす案: 元に戻せない操作と課金の歯止めがなくなるため却下
- `HUMAN_APPROVAL_RECORD: v2` を廃止する案: 残る scope の記録が弱くなるため却下
- 進行中の https://github.com/kikujizo/ai-harness/pull/207 と https://github.com/kikujizo/ai-harness/pull/191 を、本Issueで閉じるか直す案: 本Issueの範囲を超えるため却下

## 判断理由

確認を3つに限ると、人間が技術判断を代行しなくなる。戻せない操作と課金と、その歯止めをゆるめる変更には確認が残る。判定できない場合は確認する側に倒す。

## 変更の前後

- 前: 高リスクの実装開始の前と、merge・設定反映・実行の直前に、人間の approve/deny が必要だった
- 後: 確認は正本の3つだけである。高リスクの実装は、PM評価と正式な割当がそろえば始める。merge は、固定HEADで高リスクの merge 条件がそろったときに行う。3つに当たる場合と、merge や設定反映をきっかけに元に戻せない操作または課金が自動で動く場合は、その前に確認する

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本Checkpoint（manifest の26ファイル）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当。追加費用は導入しない
- ③ 権限・パイプライン自己変更: 該当。`AGENTS.md`、`CLAUDE.md`、役割文書、Skill、AI設定の変更である
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** Decision Log と規則文書への書き込みは、後続AIが正本として参照する。`risk=high` とする。

最大のリスクは、AIのレビューがそろって見落とした規則の誤りが、人間の目を通らずに発効することである。文書は revert で戻せる。その間に誤った規則で下した判断は残りうる。revert のときは、本 Decision Log に訂正を追記する。元に戻せない操作と課金には確認が残る。

本エントリは `HIGH_RISK_TECH_GATE: passed` を宣言しない。

## 影響範囲

- manifest の26ファイル。正本は `AGENTS.md`。他は参照に直す
- 変えない: 独立レビュー、レビュー担当、Claude Code 追加レビューの参加条件と移行境界、CI判定、main への直接 push 禁止、秘密情報の禁止、費用の制約、昇格に必要な証拠、`.claude/settings.json` の権限設定、過去の Decision と session-notes
- 進行中の https://github.com/kikujizo/ai-harness/pull/207 と https://github.com/kikujizo/ai-harness/pull/191 は、本Issueでは閉じない。承認に関する記述は本Issueに一本化する

## 取り消し手順

- merge 前に撤回する場合は、PMへ差し戻し、当該PRを発効させない
- merge 後に取り消す場合は、その時点の規則に従って revert PR を出す。文書の revert は可能である。誤った規則で既に下した判断は、revert だけでは戻らない（**不可逆**）。revert のときは、本 Decision Log に訂正を追記する
- 古い承認recordを、新しい対象へ流用しない

## 発効する時点

新しい規則は、本IssueのPRが `main` へ merge され、`main` を読み戻した時点から使う。本エントリの追記だけでは発効しない。それより前は、変更前の規則を使う。

## 進行中の案件に使う規則

発言4は、本Issueだけに使う。他の案件へ流用しない。発効より前に進んでいる作業は、変更前の規則に従う。発効後の操作は、新しい規則に従う。https://github.com/kikujizo/ai-harness/pull/207 と https://github.com/kikujizo/ai-harness/pull/191 の残りの扱いは、本Issueの merge 後に Codex PM が判定する。

## 見直す条件

次のいずれかが起きた場合は、本記録を黙って改訂せず、別途PM評価へ戻す。

- 正本の3つの範囲を狭める、確認を省く、または人間以外の回答で代える必要が生じた場合（その変更自体が、merge 前の確認の対象である）
- 残る scope の承認recordでは、確認が必要な操作を記録できない場合
- 下流の同期が、維持するとした独立レビュー、CI、追加レビューと衝突した場合

## 次アクション

- [x] Cursor が manifest の26ファイルを、本契約に合わせて直す
- [ ] 固定HEADの独立レビュー。実装者自身は代行しない
- [ ] 高リスクで必須の追加レビュー。実装者自身は代行しない
- [ ] 固定HEADのCIと、実装者以外の別主体による技術ゲート
- [ ] merge 後に `main` を読み戻し、反映を記録する
- [ ] その後、`kikujizo/ai-dev-workflow` への同期が必要かを PM が判断する。同期は別 Checkpoint とする。本Issueでは同期しない

## 下流への同期

`kikujizo/ai-dev-workflow` への同期は、本Issueに含めない。上流の merge と `main` の読み戻しの後に、別 Checkpoint で扱う。上流の merge だけでは、下流へ適用済みとはしない。

---

# Decision: Issueの粒度を、独立して価値を確認できる単位で決める（Issue #219）

Date: 2026-12-19
Status: Accepted
Related Issues: #219, #188, #205, #217
Related PRs: 本エントリを追加するPR

## 決定事項

Issueの粒度は、変更ファイル数・所要時間・受け入れ条件の件数の超過だけを理由に、分割や差し戻しをしない。1 Issue は、独立して価値を確認できる1つの Checkpoint とする。数値は計画とレビューの負荷の目安とし、正本は `AGENTS.md`「Issue粒度」に置く。他の役割文書・Skill・テンプレは参照にとどめる。

## 背景・課題

これまで、変更3〜5ファイル・半日・受け入れ条件5項目を上限として扱い、超過を分割や差し戻しの根拠にしていた。同一到達状態に必要な変更が、数だけで Issue を分けられたり差し戻されたりするケースがあった。承認境界の改定は Issue #217 で発効済みであり、粒度の定義だけを現在の `main` から切り出す。

関連: https://github.com/kikujizo/ai-harness/issues/188#issuecomment-7669254065 、https://github.com/kikujizo/ai-harness/issues/188#issuecomment-7669548729 、https://github.com/kikujizo/ai-harness/pull/207#issuecomment-7850755007

## 採用する方針

- `AGENTS.md`「Issue粒度」に、独立価値・リスククラス・責任境界による分離、および設計・準備と実施の同一 Checkpoint 許容を明記する
- 束ねは同一リスククラス内のみ、通常リスクと自動マージ対象外の混在禁止、数合わせの詰め込み禁止、受け入れ条件が5項目を超えるときの小見出し区分は維持する
- 受け入れ条件の観測可能性、1 Issue = 1 Checkpoint、リスク分類・承認・レビュー・merge条件は変えない

## 採用しない方針 / 却下した代替案

- 数値超過をこれまでどおり分割・差し戻しの唯一の根拠とし続ける案: オーナー要求と矛盾するため却下
- 数値目安自体を削除し、判断基準を本文からなくす案: 計画とレビューの負荷の目安がなくなるため却下
- 下流 `ai-dev-workflow` への同期を本Issueに含める案: 範囲外のため却下

## 判断理由

独立して受け入れ・利用できる成果の境界で分けると、部分マージ後も価値を確認しやすい。ファイル数や件数だけで機械的に分けると、到達状態が割れる。目安は残し、合否の閾値にはしない。

## 変更の前後

- 前: 変更3〜5ファイル・半日・受け入れ条件5項目を超えたら分割。数値は既定の上限として、束ねは上限超過を例外的に許容する形だった。設計判断と実装作業は一律に別Issueとしていた
- 後: 数値は計画とレビューの負荷の目安。超過だけを理由に分割・差し戻ししない。別成果・異リスク・別責任境界で分ける。同一到達状態に必要で設計単独では価値がない設計・準備と実施は同一 Checkpoint に含めてよい

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本Checkpoint（manifest の7ファイル）について:

- ① 秘匿・個人情報: 非該当
- ② 課金: 非該当
- ③ 権限・パイプライン自己変更: 該当。`AGENTS.md`、役割文書、Skill の変更である
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** Decision Log と規則文書への書き込みは、後続AIが正本として参照する。`risk=high` とする。

最大のリスクは、Issue が大きくなりレビューの見落としが増えることである。文書は revert で戻せる。

## 影響範囲

- manifest の7ファイル: `AGENTS.md`、`.agents/skills/design-check/SKILL.md`、`.agents/skills/pm-review/SKILL.md`、`docs/decisions.md`、`docs/harness/roles/chatgpt.md`、`docs/harness/roles/codex.md`、`docs/templates.md`
- 変えない: リスク分類、承認、レビュー独立、自動マージ条件、高リスクの merge 条件、`docs/harness/roles/codex.md` のプロセスレビュー頻度（3〜5 Issueごと）の記述
- 範囲外: 下流同期、ChatGPT・Codex 貼付設定、Issue #189・#187

## 取り消し手順

- merge 前に撤回する場合は、PMへ差し戻し、当該PRを発効させない
- merge 後に取り消す場合は、当該変更を revert する PR を出し、マージする。本 Decision Log に訂正を追記する

## 発効する時点

新しい規則は、本IssueのPRが `main` へ merge され、`main` を読み戻した時点から使う。本エントリの追記だけでは発効しない。

## 見直す条件

次のいずれかが起きた場合は、別途PM評価へ戻す。

- 目安の削除や、数値超過だけを再び分割・差し戻しの根拠に戻す必要が生じた場合
- 大きすぎる Issue が連続し、独立レビューで見落としが増えたと観測された場合

## 次アクション

- [x] Cursor が manifest の7ファイルを本契約に合わせて直す
- [ ] 固定HEADの独立レビュー。実装者自身は代行しない
- [ ] 高リスクで必須の追加レビュー。実装者自身は代行しない
- [ ] 固定HEADのCIと、実装者以外の別主体による技術ゲート
- [ ] merge 後に `main` を読み戻し、反映を記録する

## 下流への同期

`kikujizo/ai-dev-workflow` への同期は、本Issueに含めない。上流の merge と `main` の読み戻しの後に、別 Checkpoint で扱う。上流の merge だけでは、下流へ適用済みとはしない。

---

# Decision: 対話レーンで宛先つきの完成済み引継ぎプロンプトを1件示す（Issue #189）

Date: 2026-12-19
Status: Accepted
Related Issues: #189, #177, #187, #217, #219
Related PRs: https://github.com/kikujizo/ai-harness/pull/221

## 決定事項

自動連携が未完成の間、次工程を他のAIに直接引き継げないときは、引継ぎ元のAIが宛先を明示した完成済み引継ぎプロンプトを1件示す。定義はルート `AGENTS.md`「現行対話レーンの連続進行（正本）」「直接取得と記録」に1か所だけ置き、体裁は `docs/templates.md`「引継ぎプロンプト（対話レーン）」を参照する。人間は完成済みプロンプトを編集せず1回貼るだけとし、証拠・判断の転記や GitHub への代投稿は引き続き禁止する。

## 背景・課題

オーナー要求により、手動でAI間を繋ぐ間は各AIが完成済みプロンプトを提供し、人間は1回貼るだけとする必要があった。従来の「引継ぎ1件」は最小依頼を定めていたが、貼付可能な完成形は定めていなかった。Issue #217 発効後、`implementation_start` と旧 proposal に紐づく承認record（comment 7500991381、7500996231）は現行規則と重複し `approval_record_ambiguous` となり、本Checkpointは PM評価からやり直す。

関連: https://github.com/kikujizo/ai-harness/issues/189 、https://github.com/kikujizo/ai-harness/issues/177 、https://github.com/kikujizo/ai-dev-workflow/issues/82

## 採用する方針

- `AGENTS.md`「直接取得と記録」に引継ぎ規則を集約し、直接起動・1回貼付・`blocked`・転記禁止を定める
- 起動用プロンプトと ChatGPT・Codex の貼付型設定（`settings_apply`）を区別する
- 役割文書と GitHubドリヴン記録は参照にとどめ、`docs/templates.md` に短い手本を置く

## 採用しない方針 / 却下した代替案

- 人間に報告の選別・要約・URL収集を継続させる案: オーナー要求と矛盾するため却下
- 旧 proposal と重複承認recordを流用して merge する案: Issue #217 後の現行規則に合わないため却下

## 判断理由

証拠は GitHub から直接取得する契約を維持しつつ、起動だけを人間の1回貼付に限定すると、中継負荷を最小化できる。プロンプトを承認recordと混同しない明記で、承認の3項目と v2 record を弱めない。

## 変更の前後

- 前: 書けない・起動できないときは「引継ぎ1件」と `blocked` を述べるが、完成済みプロンプトの体裁と貼付1回の区別は定義が薄かった
- 後: 宛先つき完成済み引継ぎプロンプト1件、届け方（直接起動または人間の無編集1回貼付）、転記禁止の明示、テンプレ参照。直接連携できるときや起動不要のときはプロンプトを出さない。追補として、GitHub取得不能・プロンプト編集・宛先AI一時不能時の `blocked` と出し直し、引継ぎプロンプトを承認recordと混同しない明記を「直接取得と記録」に集約。`pm-review`・stall-rescue adapters も同経路に揃えた

## リスク（不可逆4カテゴリ、および包括規則の該当有無）

本Checkpoint（manifest の5ファイル）について:

- ① 秘匿・個人情報: 非該当（プロンプトへ secret を書かない旨を手本に明記）
- ② 課金: 非該当
- ③ 権限・パイプライン自己変更: 該当。`AGENTS.md`、役割文書、テンプレ、Decision Log の変更である
- ④ 不可逆データ操作: 非該当

**包括規則に該当する。** Decision Log と規則文書への書き込みは、後続AIが正本として参照する。`risk=high` とする。

最大のリスクは、起動用プロンプトの貼付が証拠・判断の人間転記の抜け道と誤読されることである。文書は revert で戻せる。

## 影響範囲

- manifest の5ファイル: `AGENTS.md`、`docs/decisions.md`、`docs/harness/roles/chatgpt.md`、`docs/harness/roles/codex.md`、`docs/templates.md`。レビュー追補で `.agents/skills/pm-review/SKILL.md` と `.agents/skills/stall-rescue/references/adapters.md` も同契約に揃える
- 変えない: 独立レビュー、実装割当、CI、技術ゲート、merge条件、「オーナーへ確認する操作（正本）」、承認recordの規則、GitHubドリヴン記録の趣旨
- 範囲外: 下流 `kikujizo/ai-dev-workflow` への同期、ChatGPT・Codex 貼付型設定への反映、自動連携の完成

## 取り消し手順

- merge 前に撤回する場合は、PMへ差し戻し、当該PRを発効させない
- merge 後に取り消す場合は、当該変更を revert する PR を出し、マージする。本 Decision Log に訂正を追記する

## 発効する時点

新しい規則は、本IssueのPRが `main` へ merge され、`main` を読み戻した時点から使う。本エントリの追記だけでは発効しない。

## 見直す条件

次のいずれかが起きた場合は、別途PM評価へ戻す。

- 自動連携が完成し、手動貼付規則を縮小または廃止する必要が生じた場合
- 引継ぎプロンプトが転記の抜け道として繰り返し使われたと観測された場合

## 次アクション

- [x] Cursor が manifest の5ファイルを本契約に合わせて直す
- [ ] 固定HEADの独立レビュー。実装者自身は代行しない
- [ ] 高リスクで必須の追加レビュー。実装者自身は代行しない
- [ ] 固定HEADのCIと、実装者以外の別主体による技術ゲート
- [ ] merge 後に `main` を読み戻し、反映を記録する

## 下流への同期

`kikujizo/ai-dev-workflow` への同期と、ChatGPT・Codex の貼付型設定への反映は、本Issueに含めない。上流の merge と `main` の読み戻しの後に、別 Checkpoint で扱う。上流の merge だけでは、下流へ適用済みとはしない。
