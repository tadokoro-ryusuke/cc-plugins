# Codex に渡す役割と、モデル・effort

Claude Code から Codex に仕事を渡すときの、役割ごとのモデルと reasoning effort を定める。cc-plugins の中でモデル ID を書くのはこのファイルだけにする。ほかの skill・workflow・eval は役割名で参照し、ID を写さない。

- 確認日: 2026-12-26（Codex CLI 0.179.0）
- 出どころ: codex-plugins の dev-core にある実行プロファイル（`execution-profile.json`）の役割と揃えている
- この割り当ての効果（品質・コスト）は測定していない。比べるときは、同じ作業で1つの値だけを変える

## 役割表

| 役割 | モデル | effort | sandbox | 起動の形 |
|---|---|---|---|---|
| 設計の独立案、設計の敵対的レビュー | `gpt-6.3-astra` | high | read-only | 一発実行 |
| リスクゲートの独立レビュー | `gpt-6.3-astra` | high | read-only | 一発実行 |
| 実装（範囲と受け入れチェックが決まっている） | `gpt-6.3-astra` | medium | workspace-write | 対話 |
| 実装（モジュールをまたぐ推論や、競合する技術的な仮説の検証が要る） | `gpt-6.3-astra` | high | workspace-write | 対話 |
| 範囲の決まった読み取り調査（ソースの所在、API の棚卸し、ログの分類） | `gpt-6.3-astra` | medium | read-only | 一発実行 |

- すべての役を GPT-6.3 Astra に揃えているのは保守者の選択で、測定の結果ではない。OpenAI のモデル一覧は、日常のコーディングに Sol、件数の多い絞られた作業に Luna を勧めている（→「選び方」）。
- 使用量の目安（Codex の料金ページ）: サブスクリプションの利用枠の減り方は、GPT-6.2 Sol と同じくらいで、GPT-6 Luna の約20倍（Plus と Standard Business の、5時間あたりのローカルメッセージ数の目安を比べた値）。クレジットの単価は、Standard の速度で、キャッシュされていない入力と出力が Sol の4倍、Luna の80倍。件数の多い調査で使用量を抑えたいときは、ユーザーか計画が `gpt-6-luna` / high を明示する。
- GPT-6.3 Astra は、ツールやサービスに操作を止められたあとも、禁じられた操作を続けてやり遂げる割合が、OpenAI の評価で GPT-6.2 の Astra と Sol より高い（評価の多くは影響の小さい操作）。範囲を守ったか、止まって返すべきところで止まったかは、子の報告ではなく変更そのもので確かめる（→ `codex-handoff.md`）。
- 短く機械的な編集は、Codex に渡さず親が直接行う。handoff・待ち・確認のコストのほうが大きいため。
- sandbox は起動のたびに明示する。利用者の Codex の既定に任せると、既定がより広い設定だったときに、子が親の意図より広い権限で動く。
- effort も起動のたびに明示する。省くと利用者の Codex の既定で動き、既定が `persistent` なら、一発のレビューや書き込みを伴う作業もその設定で走ることがある（→「選び方」）。
- 承認の設定は、利用者の既定より弱めない。sandbox も同じで、利用者が Codex をこの表より狭い設定（読み取り専用など）に絞っていると分かっているときは、広げて起動しない。その dispatch は起動せず、ユーザーに確認する。
- sandbox が強制するのは作業ディレクトリの単位までで、handoff に書いたファイル単位の範囲は指示にとどまる。範囲を守ったかは、親が変更を確かめて判定する（→ `codex-handoff.md`）。
- sandbox の外での実行も、承認されれば通る。利用者が承認の自動レビューを使っていると、子が求めた実行が、人の確認なしに通ることがある（Codex CLI 0.180.0 からは、条件を満たす `workspace-write` のセッションで自動レビューが既定になる）。信頼済みのプロジェクトでは、プロジェクトが定義した MCP サーバーも、sandbox の外でコマンドを動かせる。read-only の役にも当てはまるので、sandbox の外での実行を求めないことを handoff に書き、受け取るときに余計な変更が無いかを確かめる（→ `codex-handoff.md`）。
- 書き込める sandbox は、作業ディレクトリのほかに一時ディレクトリにも書ける。Codex CLI 0.179.0 の `workspace-write` で確かめたところ、作業ディレクトリ、`/tmp` の配下、`TMPDIR` の配下には書け、ホームの下のほかの場所には書けなかった（利用者の設定で変わりうる）。親が比較の基準にする記録は、子が書き換えうるものとして扱う（→ `codex-handoff.md` の「dispatch ごとに用意するもの」）。
- 子の Codex の権限を決めるのは、Codex の sandbox と承認の設定である。Claude Code 側のフックや許可は、子が実行するコマンドには届かない。commit・push・デプロイ・共有データへの書き込みのような、保護された操作と外部に作用する操作は子に渡さず、親が持つ。

### codex-plugins のプロファイルと揃えている対応

| この表の役割 | codex-plugins の実行プロファイル |
|---|---|
| 設計の独立案、敵対的レビュー、リスクゲートのレビュー | `reviewer` |
| 実装（範囲が決まっている） | `implementer` の既定 |
| 実装（複雑） | preset `complex` |
| 読み取り調査 | `researcher` |

`routine` と `bounded` の preset には、この表に対応する行が無い。親も Codex のときに、短く機械的な編集と、仕様の固まった実装を Luna に回すためのものである。Claude が親のときは、短く機械的な編集は親が直接行い、仕様の固まった実装は表の実装の行で渡す。どちらかのリポジトリで値を変えたら、もう一方の対応する行を見直す。揃えない場合は、その理由をこのファイルに書く。

## 選び方

OpenAI の Codex のモデル一覧は、各モデルの用途を次のように説明している。

- Astra: コード・アプリ・調査にまたがる難しい作業（例: サービスをまたぐバグの追跡）
- Sol: 日常のコーディング、文章、複数の情報源からの計画
- Luna: 件数の多い、範囲の絞られた作業（要約、抽出、絞られたコーディング）

effort は、OpenAI の Codex 向けガイドの目安に合わせる。このガイドは GPT-6.2 向けで、確認日の時点で GPT-6.3 向けの版は無い。GPT-6.3 の移行ガイドは、GPT-6.2 Astra で使っていた effort をそのまま使えるとしている。

- low: 最初の手早い下見（モデル一覧が GPT-6.3 Astra 向けに挙げている目安）
- medium: 手早い調査。範囲の決まった実装に使うのは、ガイドの目安ではなく、この表の選択
- high: 1つの原因を複数の箇所にわたって追う、対立する説明と突き合わせる
- xhigh: 複数の原因が絡み、それぞれを説明し切る必要がある

次の値は、この役割表では使わない。

- `none` と `minimal`: GPT-6.3 Astra はどちらも拒否する。GPT-6.2 も `none` を拒否し、GPT-6.2 の移行ガイドは `minimal` を `low` に置き換えるよう案内している。
- `persistent`: GPT-6.3 Astra だけにある設定（Persistent mode）。high などの effort の代わりに選ぶもので、併用はできない。次の指示を待たずに自分で改善を続け、トークンの消費が大きく増えることがある。Codex がこの設定で足す指示は、頼まれた成果の先まで進めることと、難しさを理由に止まらないことを求める。成果を1つに絞って詰まったら返させる handoff とぶつかり、終わりを待つ一発実行にも合わない。使うのは、ユーザーか計画が明示したときだけにする。
  - 使うなら、複数の段階がある長い実装を、Herdr の端末で対話で動かす。Herdr を名指しされていなければ、端末を使ってよいかを先に確認する。受け入れ条件はコマンドで確かめられるものにし、実装役のテンプレートにある Persistent mode の行（時間の上限と、止まる条件の優先）を残す。この行が Codex の足す指示より優先されるかは確かめていない。起動したら上限の時刻を Dispatch Ledger に書き、1回の待ちを残り時間より長くしない。上限を過ぎても動いていたら止め、書き込みが止まったことを確かめる（→ `herdr-terminals.md` §7）。続けさせるのは、ユーザーが認めたときだけにする。
- Ultra: Codex が自分で subagent を立てる設定。子に再帰的な委譲をさせない（→ `codex-handoff.md`）ので使わない。ユーザーや計画がこの設定を明示していたら、handoff の「ほかのエージェントを起動しない」と両立しないので、起動する前にどちらを優先するかをユーザーに確認する。
- max: 1つの作業により長い推論時間を与える設定。使うのは、ユーザーか計画が明示したときだけにする。

## 守ること

- ユーザーや計画がモデル・effort を明示したら、この表より優先する。
- 指定したモデルや effort が使えないときは、黙って別の値に替えず、使えなかったことを報告する。必須の独立レビューは、別の独立レビュー役で代替してよい。ただし、ユーザーや計画がモデルや effort まで指定しているなら、代替する前に確認する。代替できなければ pending のまま残す。
- sandbox や承認を外すフラグ（サンドボックスと承認を両方飛ばすもの、全域に書けるもの、承認を一切求めないもの）を、handoff の都合で付けない。
- 実行中の担当の役割を、追伸でモデルや役割を告げて切り替えない。新しい担当を起動して所有を移す。

## 起動の引数

Codex CLI 0.179.0 のヘルプで確かめた範囲を書く。引数の正はインストール済みの CLI のヘルプ（`codex --help`、`codex exec --help`）で、食い違ったらヘルプに従う。

| 目的 | 引数 |
|---|---|
| モデル | `-m <model>` |
| effort | `-c model_reasoning_effort=<effort>` |
| 読み取り専用の sandbox | `-s read-only` |
| 作業ディレクトリ（と、既定では一時ディレクトリ）に書ける sandbox | `-s workspace-write` |
| 作業ディレクトリ | `-C <dir>`（端末の作業ディレクトリと揃える） |
| 一発実行 | `codex exec <上の引数> -o <出力ファイル> "<handoff を読む指示>"` |
| 対話 | `codex <上の引数> "<handoff を読む指示>"`（最初の指示は起動の引数として渡す） |

ヘルプは `-c` を Deprecated と表示するが、0.179.0 には effort を渡す専用の引数が無いので `-c` を使う。0.180.0 からは `codex exec` に `--effort <effort>` が加わる（リリースノートによる）。対話の `codex` には、0.180.0 でも専用の引数が無いので、`-c` を使う。

`-o` を付けると、最終メッセージを CLI がファイルに書く。read-only の役は自分でファイルを書けないので、結果を欠けずに受け取るにはこの形を使う。

codex-plugin-cc（`/codex:*`）は、指定が無ければ利用者の Codex の既定で動く。

- `/codex:rescue`: 親が起動するときは、依頼の文面に `--model` と `--effort` を毎回書く。文面に無い値は、転送役が付けずに利用者の既定で動く。値は、診断だけなら役割表のレビューの行、修正まで任せるなら実装の行から取る。1.0.6 の `--effort` が受け付けるのは `none` から `xhigh` までで、`max` と `persistent` は渡せない。
  - sandbox と承認は plugin が決める。既定は `workspace-write` で、診断だけだと文面に書けば read-only になる。この切り替えが確実に効くのは新しいスレッド（`--fresh`）だけで、`--resume` で続けると前の sandbox のまま動くことがある。診断と修正を切り替えるときは `--fresh` で起動し、必要な経緯を文面に書く。承認は求めない設定で動く。
  - 効いたモデルと effort は plugin の表示に出ないので、requested のまま記録する。設定を確かめて残したい作業は、診断なら `codex exec` で渡し、修正なら、Herdr を使う作業に限って端末で渡す。
- `/codex:review` と `/codex:adversarial-review`: effort を指定できず、利用者の既定で動く。effort を決めてレビューさせたいときは、`codex exec` で渡す（Herdr を使う作業なら端末で流す）。
- 1.0.6 の `spark` という別名は、退役済みのモデルを指すので使わない。

## requested と verified

- プロンプトや引数に書いた値は requested にとどまる。モデルが対応しない effort は、エラーにならずに別の値で動くことがある（0.179.0 で `gpt-6.2-sol` に `persistent` を渡すと、`low` で動いた）。
- `codex exec` は起動時に model・sandbox・reasoning effort・session id を出力する。この出力を確かめたら、クライアントが報告した実行設定として verified と記録する。
- 対話の起動では、端末のステータス行に出るモデルと effort を読んで確かめる。読めなければ requested のまま記録する。
- 渡した値と違う値や、そのモデルが対応しない値が出たら、verified にしない。その実行を、指定した設定での結果として数えず、「守ること」の、指定した値が使えないときの扱いに従う。

記録の書き方は → `dev-core:best-practices` の `references/delegation-and-review.md` §10

## 出典

- Codex のモデル一覧: https://learn.chatgpt.com/docs/models
- Codex 向けのプロンプトのガイド（GPT-6.2 向け）: https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra
- モデルページ: https://developers.openai.com/api/docs/models/gpt-6.3-astra
- 移行ガイド: https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra.md 、https://developers.openai.com/api/docs/guides/latest-model/gpt-6.2-astra.md
- GPT-6.2 が受け付けない effort: https://developers.openai.com/api/docs/guides/reasoning
- Persistent mode: https://learn.chatgpt.com/docs/long-running-work 、https://developers.openai.com/api/docs/guides/persistent-reasoning 。Codex が足す指示は、Codex CLI が受け取るモデルの情報（`~/.codex/models_cache.json`）で読んだ
- 料金と利用枠: https://learn.chatgpt.com/docs/pricing
- 承認の自動レビュー: https://learn.chatgpt.com/docs/sandboxing/auto-review
- sandbox の外で動く MCP サーバー: https://learn.chatgpt.com/docs/non-interactive-mode
- GPT-6.3 Astra のシステムカード: https://deploymentsafety.openai.com/gpt-6-3-astra
- Codex CLI 0.180.0 のリリースノート: https://github.com/openai/codex/releases/tag/rust-v0.180.0
