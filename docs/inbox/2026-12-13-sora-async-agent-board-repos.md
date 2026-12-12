# 参考: Antigravity・Muse・Grok Bot の非同期ボードと、近い公開リポジトリ

- 状態: 未消化（inbox）。正本へは未反映
- 収集: 2026-12-13 00:03以降（日本時間）
- 帰属: `source-derived`（このファイルは昇格していない。層の記録だけ先に付ける）
- 出所: そら（@sora_biz）の X 記事。記事本文は fxtwitter の API 応答。公開リポジトリは GitHub の README とリポジトリ情報
- 消化の担当: ChatGPT。判断と、必要なら昇格提案まで。基準・`AGENTS.md`・役割文書は書き換えない

## このファイルの使い方

ChatGPT は本文だけで、消化するか捨てるかを判断できること。会話の記憶は前提にしない。

判断に使う正本:

- 昇格ゲート: `docs/harness/knowledge/reflux.md`
- 外部変化の選別: `docs/harness/ops/trend-watch.md`（前提を変えるか、ギャップを安く埋めるか、放置すると事故るか。どれも満たさなければ捨てる）
- 提案の形: `docs/templates.md` の昇格提案

この資料を読んだ回数は、ゲート①の「2回参照」には数えない。

依頼は、進行中のハーネスへ「参考になりそうなリポジトリ」のメモを残すことだった。置く場所は、未消化の外部参考用であるこの `docs/inbox/`。下流の `ai-dev-workflow` は触っていない。

## 出典

| 何 | URL | 時点 |
|---|---|---|
| 記事ポスト | https://x.com/sora_biz/status/2131652530086248849 | 2026-12-12 16:29（日本時間） |
| 記事 | https://x.com/i/article/2128715152770187264 | タイトル「もうコピペはいらない。Antigravity・Muse・Grok Botを安全につなぐ方法」。API 上の更新時刻は公開と同じ 2026-12-12 16:29（日本時間） |
| 記事が載せる Varun Mohan 氏の発表 | https://x.com/_mohansolo/status/2127598572006744189 | 記事は 2026-12-01 の公式発表としている。本文は今回取り直していない |
| 記事が載せる図解ポスト | https://x.com/sora_biz/status/2127320478079480138 | 記事は 2026-11-30 としている。本文は今回取り直していない |
| 記事が載せる初版ボード | https://x.com/sora_biz/status/2125563378047582693 | 記事は 2026-11-25 としている。本文は今回取り直していない |
| 記事が載せる巡回ルール | https://x.com/sora_biz/status/2126161976011456918 | 記事は 2026-11-27 としている。本文は今回取り直していない |
| 規約 | https://antigravity.google/terms/ | 記事の「参考・一次ソース」。ページ本文は今回読んでいない |
| Rules | https://antigravity.google/docs/rules | 同上 |
| Permissions | https://antigravity.google/docs/permissions | 同上 |

著者の公開プロフィール（API）: AIエージェントの活用を発信。PdM / 一級建築士。@winsmux 開発。Hermes Agent Contributor。サイトは sora-bluesky.com。GitHub の公開アカウントは `Sora-bluesky`。

収集時点の記事ポスト件数（fxtwitter）: 返信1、リポスト1、引用0、いいね21、ブックマーク42、表示3693。返信1件の本文は取っていない。

図は4枚。API が返す見出しは「全体像」「12月規約の OK と NG」「書き込み権限の分離と追記専用受信箱」「交互巡回と2つの安全弁」。画像の中の文字は読んでいない。

## 記事の要旨

クラウドの調査メモを、ローカルのチャットへ手で貼り直すのをやめたい、という運用記である。対象は Google Antigravity、Meta Muse、Grok Bot の3体。記事は、Grok Bot をローカルのコーディング CLI である Grok Build とは別製品だと書いている。

記事が置く境界:

- 認証トークンは抜かない。ローカルの別ツールは公式 CLI（記事の例は `agy -p`）か、Agent Client Protocol、公式の MCP / Skills / Rules / Hooks / Plugins でつなぐ。
- クラウド側（Muse、Grok Bot）はトークンを共有せず、Cloudflare Workers と非公開 GitHub を挟んだ非同期のファイル連携にする。
- 書ける場所を分ける。Antigravity だけが指示ボードを更新し、各クラウド体は自分の追記専用受信箱に新規ファイルを1件足すだけ。受信箱は読むだけ、ボードはクラウド側からは読むだけ。
- Worker は新規作成だけを受け、重複は HTTP 409、秘密情報に似たパターンは HTTP 422 で保存前に止める。新着一覧の `INDEX.jsonl` は Worker だけが1行追記する。
- 新着も版の変化もなければその場で終わる。本番切替、方針変更、外部への送信や公開、ログイン復旧は承認待ちで止める。
- 最初は非公開リポジトリに `board/` と `inbox/` を切り、Worker を1本立て、2体で回してから3体目を足す、という3ステップ。

「個人枠のまま追加コストほぼ0円」は著者の運用談である。測定手順は記事に無い。

記事本文には、この Worker と非公開ボードの実装リポジトリの URL は無い。

## 著者の公開リポジトリで当たったもの

`user:Sora-bluesky antigravity OR inbox OR muse OR cloudflare` で公開リポジトリを検索した。当たったのは次の1件。公開32件を1件ずつ開いてはいない。

| リポジトリ | 収集時点 | 記事との関係 |
|---|---|---|
| https://github.com/Sora-bluesky/antigravity-orchestra | star 6、MIT、archived。最終 push は 2026-07-21 21:57（日本時間）。README の Last Updated は 2026-07-21 | 著者の古いテンプレート。Antigravity が窓口で、Codex CLI に設計・デバッグ・レビューを渡す。Windows / PowerShell。クラウドの追記専用受信箱は README に無い |

README が残している注意: ヘッドレスの `agy -p` では、ワークスペースの `.agents/` と `AGENTS.md` は注入されない。確認したと書いてある版は agy 1.1.5。対話の `agy` か IDE で開く前提。この注意は 2026-07-21 の README にある。2026-12 の記事が `agy -p` を公式に許された使い方として挙げていることと、同じコマンドの話である。現行の agy でまだそうかは、今回動かして確かめていない。

このテンプレートの参照元として README が挙げているのは [DeL-TaiseiOzaki/claude-code-orchestra](https://github.com/DeL-TaiseiOzaki/claude-code-orchestra)。そちらは今回開いていない。

## 記事の部品に近い公開リポジトリ

記事の実装そのものではない。README とリポジトリ情報まで読んだ。ソースの突合はしていない。star は採用理由に使わない。0 のものは形の参考であり、依存先ではない。

### ローカルで公式の経路を使う側

| リポジトリ | 収集時点 | README から読めること | 記事のどの部品か |
|---|---|---|---|
| https://github.com/agentclientprotocol/agent-client-protocol | star 4867、Apache-2.0。最終 push は 2026-12-12 03:34（日本時間）。説明は「any editor to any agent」。安定プロトコル版は README 上 `1` | エディタとコーディングエージェントの通信を JSON で揃える仕様とスキーマ。実装のランタイムは別クレート | 記事が「外部アプリから操作する共通規格」として名前を出している Agent Client Protocol の正本 |
| https://github.com/openclaw/acpx | star 3529、MIT、pre-1.0。最終 push は 2026-12-13 00:03（日本時間）。npm の `acpx` | ACP のヘッドレス CLI。Codex、Claude Code、Cursor、Antigravity などの起動プロファイルを同じコマンド形で持つ。セッション、JSON 出力、権限モードがある | 記事の「ローカルは公式経路」に近いクライアント。Antigravity の起動は `agy -p` の包みではない |

`agents/Antigravity.md` に書いてあること:

- 既定の `acpx antigravity` は、公式の ACP ランタイムを起動する。Antigravity IDE とも CLI とも別のダウンロードとサインイン。`agy --print` や CLI のストリーミング JSON は包まない。
- インストール済み CLI が `agy --help` に `acp` を出す場合だけ、設定で `agy acp` に差し替えられる。差し替えは CLI 自身のサインインを使う。
- アカウントのトークンをプロジェクト設定へコピーしない、と書いてある。
- `--approve-all` でも、Antigravity の選択式の質問は自動では答えず、人が答えるクライアントへ戻す、と書いてある。通常のツール権限は acpx の権限ポリシーに従う。

### クラウドから非公開 GitHub へ、追記に近い書き込みをする側

どちらも Cloudflare Workers の無料枠で動き、GitHub を保存先にし、リポジトリを触るトークンは Worker の secret に置く。記事の「新規作成だけ、409、422、INDEX.jsonl は Worker だけ」とは一致していない。

| リポジトリ | 収集時点 | README が書いているガード | 記事より広いところ |
|---|---|---|---|
| https://github.com/albertvalleeduval/brain-mcp | star 0、MIT、template。最終 push は 2026-10-21 07:18（日本時間） | `add_to_inbox(filename, content)` は `inbox/` へ置き、上書きしない。書き込みのたびに API キー、トークン、秘密鍵に似た中身を拒否する。ログイン用の GitHub OAuth と、リポジトリ用の fine-grained PAT は分ける。PAT は claude.ai に渡さない | PAT の権限は Contents の読み書き。`upsert_file` は既知フォルダへの作成と更新ができる。`decisions/` は追記、`inbox/` の削除もある。HTTP 409 / 422 と `INDEX.jsonl` の記述は README に無い |
| https://github.com/MihaiBarascu/second-brain-mcp | star 0、MIT。作成は 2026-12-05、最終 push は 2026-12-05 23:14（日本時間）。サイズは 45KB | `add_to_inbox` は受信箱ノート1枚に行を足し、そのファイルの現在の SHA を送る。他者が先に書くとコミットは失敗する。GitHub トークンは対象リポジトリの Contents 読み書きに限る想定 | `write_note` はファイル全体を置き換え、同時編集は見ない、と Limitations にある。`allow_anywhere: true` はツール説明上の約束で、アクセス制御ではないと README が書いている。秘密情報パターンの拒否は README に無い |

## このハーネスとの当たり所

採否は書かない。いまの README と、この inbox の置き方から読める範囲だけ。`AGENTS.md` の本文は今回読み直していない。

すでにこちらにあるもの:

- 外部の記事は `docs/inbox/` に置き、読んだだけでは正本にしない。消化判断は ChatGPT、昇格は人間承認、と `docs/inbox/README.md` にある。
- 役割は分かれている。README の4役は、ChatGPT（仕様化・起票）、Codex（技術PM・独立レビュー）、Cursor（実装）、Claude Code（フェールセーフ。通常フローの既定レビュアーではない）。役割と、対話か CI かは別の軸、と README にある。
- 知見の正本還流用に `knowledge-reflux` がある。恒久 L1 という書き方は、既存 inbox の `docs/inbox/2026-12-07-u1-projects-core.md` にある。今回その条項を `AGENTS.md` で確認してはいない。
- ループ設計用に `loop-design` がある。記事の「差分が無ければ終わる」「高リスクは承認待ち」と、スキル本文のガードが同じ文かは、今回比べていない。

記事側にあって、こちらの手順には無いもの:

- クラウドのエージェントが、Worker 越しに受信箱へ新規ファイルを足す口。
- 指示ボードと受信箱で、書けるパスをプロセスごとに固定する、という公開された実装。
- ローカルの別エージェントを ACP のヘッドレス CLI から呼ぶ手順。

衝突しやすい読み方:

- 記事のクラウド体は、追記専用でも GitHub へ書く口を持つ。こちらは未消化の受信箱を人間と ChatGPT が読み、正本の書き換えは承認後である。記事の受信箱を、こちらの `docs/inbox/` の自動化として読まない。
- `brain-mcp` と `second-brain-mcp` の PAT は Contents の読み書きである。記事が言う「新規作成だけ」より広い。README が自分で、`allow_anywhere` はアクセス制御ではないと書いている。
- `acpx antigravity` は `agy -p` ではない。記事の許可例と、acpx の既定起動は別経路である。
- 著者の `antigravity-orchestra` は archived で、2026-07 のローカル二役テンプレートである。2026-12 の記事の非同期ボードとしては読めない。同じ README の `agy -p` では `AGENTS.md` が入らない、という注意を、記事の `agy -p` 例と並べて読む必要がある。現行版では未確認。
- 記事が人に残す操作（本番切替、方針変更、外部送信、ログイン復旧）は、既存 inbox がこちらの高リスクとして書いている範囲（秘匿、課金、権限、不可逆、包括規則）の言い換えではない。その列挙の正本確認は今回していない。
- 「ほぼ0円」、表示回数、規約改定の境界は、記事と記事が指す一次ソースの主張である。規約ページと Varun Mohan 氏のポスト本文は、この収集では読んでいない。

## 選別の材料

trend-watch の3条件に対する材料。結論欄は空。ChatGPT が埋める。

| 条件 | 材料 | 判定 |
|---|---|---|
| ハーネスの前提（コスト、役割、ルーティング）を変えるか | 役割を分け、書ける場所を分け、トークンを渡さない、という方向は README の役割分離に近い。変えるとしたら「クラウド体が GitHub へ書く」と「ローカルは ACP で呼ぶ」の2点で、どちらも今の手順には無い |  |
| いまのギャップを安く埋める新機能か | 近い公開物は、仕様（ACP）、ヘッドレスクライアント（acpx）、受信箱の形（brain-mcp、second-brain-mcp）に分かれている。記事の Worker（新規作成のみ、409、422、INDEX はサーバだけ）の公開実装は、この収集では見つかっていない。0 star の2件を、そのまま依存にすると README が自分で書いている穴が残る |  |
| 放置すると事故る変更か | 規約ページ自体は今回読んでいない。放置して事故る、とこの資料だけで言えるのは、`agy -p` ならハーネスの `AGENTS.md` も走ると読むことと、Contents 読み書きの PAT を「追記専用」と読むこと。どちらも記事の実装を入れなくても、読み方だけで起きる |  |

昇格ゲートに対する材料:

- 参照回数: この収集が1回目。ゲート①（同じ知見を2回参照）は未達。
- バイナリと観測手順に開けそうな候補は、この資料の中には無い。あるとしたら「`agy -p` を起動したとき、ワークスペースの `AGENTS.md` がプロンプトに入っているか」を、今の agy で見る観測。2026-07 の README の主張を、現行の合否には使えない。
- 出所は上の URL で足りる。`source-derived` と、こちら向けの解釈（`operationalization`）を混ぜて1項目にしない。

## 未確認

- 記事ポストへの返信1件の本文、著者、時刻。
- 記事が埋め込む4ポストと、規約・Rules・Permissions のページ本文。図4枚の中の文字。
- 著者の公開リポジトリのうち、検索語に掛からなかったものに、同じ Worker が無いか。
- `brain-mcp` と `second-brain-mcp` のソースが README どおりか。
- `acpx` の Antigravity プロファイルが、今の公式 ACP ランタイムで起動できるか。
- 現行の `agy -p` が `AGENTS.md` を注入するか。確認されているのは著者 README の agy 1.1.5。
- 「ほぼ0円」と利用枠の測定。

## 消化判断

ChatGPT が書く。収集者は埋めない。

- 判定: 未判断（消化する / 読み物で残す / 保留 / 捨てる）
- 理由:
- 採るなら、分ける知見（1項目1層）:
- 捨てるなら、捨てる範囲:
- 正本を変えないこと:
