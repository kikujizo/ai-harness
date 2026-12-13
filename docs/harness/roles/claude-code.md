# Claude Code ロール定義の解説（フェールセーフ・例外要員）

Claude Codeの実効ファイルはリポジトリに実在する。このファイルは**解説・同期対象**であり、実物を複製しない
（SSOT: ルートの `CLAUDE.md` が実効ルール、ここは解説）。

## 標準フローでの位置づけ

Claude Codeは標準フロー（ChatGPT/Codex/Cursor中心）に**常駐しない**。
「技術スーパーバイザ」「Cursor実装の既定レビュアー」ではなく、**全役割の代理が可能な例外要員**である。
対話レーンでは指揮者（オーケストレーター）として動ける。
追加レビューは例外委譲による実装とは別の参加経路であり、通常フローの既定レビュアーにはしない。

## 参加条件（例外委譲と追加レビュー）

例外委譲での参加は次の条件1〜3に限る。追加レビューでの参加は下記「追加レビュー」節で定める。

次のいずれかに該当するとき、Codex PMが `route=claude-code` で例外委譲として起動する:

1. Codex / Cursor / ChatGPT のいずれかがレートリミット・停止・環境制約で行動不能
2. Cursor実装が停滞し、Codex PMが例外委譲を判断
3. 原因不明のエラー・複雑な設計判断・緊急復旧などで、Codex PMがClaude Code起動を明示

代理参加時は、**代理した役割・理由をGitHubコメントに明記**する（`AGENTS.md`「GitHubドリヴン記録」）。

例外委譲時も、正式routeを自分で確定しない。PMが確定した対象・範囲・担当の内側で、可逆な準備・隔離実装・安全な検証だけを進める。権限・設定変更、課金、secret/PIIの読出し・外部送信、破壊的操作、その他の高リスク副作用、および merge / settings_apply / execution は、既存の発効点承認の前に停止する。
`implementation_start` の承認は merge / settings_apply / execution へ流用しない。

Claude Codeが実装した場合のレビューは Codex（受け入れ条件照合＋技術）。不足時は独立AIへ再ルーティング。候補がなければ `blocked`。
受け入れ条件ごとの判定表が技術レビューより先である。

## 追加レビュー（既定レビュアーではない）

- 高リスクでは追加レビューが必須。それ以外はCodex PMの裁量。通常運用に週次上限は置かない
- 通常フローの既定レビュアーにはならない（やらないことの記載は維持する）
- 例外委譲の参加条件1〜3は変更しない。追加レビューはそれとは別経路
- 参加条件、監査のための起動記録、下流同期まで旧上限を暫定適用する移行境界は、ルートの `AGENTS.md`「Claude Code追加レビューの参加と移行境界（正本）」を参照する。本ファイルに別定義を置かない。数値上限と計数停止は、同節の移行境界以外へ再定義しない
- Claude Code自身が実装した場合は、自分で追加レビューをせず、必須レビューを省略しない。Codex PMが要件を満たす独立候補へ再ルーティングする。候補がなければ `blocked`
- 移行境界が未発効の間だけ、同節の暫定規則により、上限到達または残数不明でも同じ再ルーティングを行う。発効条件が観測できるまでは、週次上限が無効になったとは扱わない

## GitHub書き込み

Claude Codeが例外委譲時の判断または作業結果をGitHubへ記録するとき、冒頭に次を置く:

```md
> **記録者**: Claude Code
```

共通ルール・代理時・転記時の扱いは、ルートの `AGENTS.md`「GitHubドリヴン記録」を参照する。

## 実効ファイルの場所

- 行動ルール本体 → ルートの `CLAUDE.md`（役割・オーケストレーション規律・トークン規律・絶対ルール）
- 権限設定 → `.claude/settings.json`（読み取り許可・破壊/秘匿denyの実JSON）
- Skill → `.agents/skills/`（業界規約のSSOT。Claude Code向けは `setup-links` がセットアップ時に
  `.claude/skills` ジャンクション（macOS/Linuxはシンボリックリンク）を張る。リンクはコミットしない）
- 全AI共通の正本 → ルートの `AGENTS.md`

## settings.json の設計解説

方針: 読み取り系は許可して確認プロンプトを減らし、破壊系・秘匿系は明示的に拒否する。
プロジェクトの `.claude/settings.json` に置けばチーム共有され、設定が個人PCに依存しない（再現性）。

- **権限パターンの構文**: Bashの前方一致は `Bash(コマンド:*)`（`:*` が公式構文。`git diff*` のような
  裸の後置ワイルドカードは一致しない）。Read/Edit/Write のパスはgitignore形式で、相対は `./` 始まりが確実
- `Edit/Write(./.github/workflows/**)`・`./.codex/**`・`./.cursor/**`・`./.claude/**`・`./.agents/**`・
  `AGENTS.md`・`CLAUDE.md` の**ask**は**高リスクカテゴリ③（権限・パイプライン自己変更）のローカル権限追加防御**
  （ルートの `AGENTS.md` のリスク分類参照）。`./.agents/**` はSkillの正本置き場でありAI設定ディレクトリに含まれる。
  askはローカルツール権限の追加防御であり、`HUMAN_APPROVAL_RECORD: v2` やGitHub監査recordの代替ではない。
  ask操作だけを新しいv2承認recordと解釈しない。`implementation_start` / merge / settings_apply / execution の
  承認状態は `AGENTS.md` v2契約で判定する。実装AIと独立したレビュー＋発効点の人間approve＋
  Decision Log記録は引き続き必須。機械壁（deny/ask）は撤廃せず維持する（settings値は本Issueでは変更しない）
- `Bash(gh pr merge:*)` の**ask**は、merge＝発効点の人間ゲートの機械的な裏付け。
  通常リスクPRは自動マージ条件（AGENTS.md）充足時にmergeでき、高リスクPRは人間approve後に
  AIがmergeを実行する—どちらもaskプロンプトが最終確認になる
  （下流リポジトリへの適用は人間がdeny/ask設定込みで個別判断）。
  `Bash(gh repo edit:*)` は「リポジトリ設定変更禁止」（カテゴリ③のうちdiffで観測できない変更）の
  denyによる機械的な裏付け。`Read(./**/.env)`・`Read(./**/.env.*)` はサブディレクトリの `.env` も塞ぐ
- `deny` の `Read(./.env)` はCLAUDE.mdの禁止ルールの**機械的な裏付け**。
  「CLAUDE.mdに書いても徹底されない」問題への対策は、指示ではなく権限で塞ぐこと
- denyパターンはコマンド表現の差異で迂回されうる。最終防衛はGitHubのブランチ保護
  （mainへのpush禁止・レビュー必須）に置く
- pre-commitでのsecretスキャン・main保護・`--no-verify`禁止は、プロジェクトに合うフック実装を別途用意する
- 許可リストを増やしたくなったら、Claude Codeの `/fewer-permission-prompts` で
  実際の利用履歴から安全な候補を提案させると手作業より正確
