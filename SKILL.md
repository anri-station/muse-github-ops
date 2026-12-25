---
name: github-ops
description: GitHub操作の経路ルーター（コネクターMCP／Muse内ブラウザ／gh CLI／git直接）。リポジトリ作成・公開パッケージのpush・ファイル更新・Issue/PR操作で、どの経路が何に使えて何で詰まるかを実測表で引いて最短経路を選ぶ。GitHubで何かする時はまずこれ。「リポジトリ作れない」「403」が出たら特にこれ。
---

# GitHub Ops（経路ルーター）

GitHub操作は経路ごとに権限の天井が違う。詰まってから経路を変えるのではなく、
操作ごとに最初から正しい経路を選ぶための表と手順。

## 経路と権限の実測表

| 経路 | 実体 | できること | できないこと／天井 |
|---|---|---|---|
| コネクターMCP | `/opt/hatch/bin/github`（公式GitHub MCP、GitHub App） | 選択済みリポジトリの読み（private含む）、`push_files`スナップショットpush、ファイル作成・更新・削除、ブランチ、Issue/PR、検索 | **リポジトリ新規作成は403** `Resource not accessible by integration`（App権限に作成が無い。2026-12-14／17／23／25に繰り返し実測）。Topics・Description・可視性変更・Settings系もツール無し。pushはUTF-8テキストのみ・実行ビット等のファイルモード保持なし・削除は別ツール |
| Muse内ブラウザ | 保存済みGitHubログイン（Secure Vault） | **リポジトリ新規作成（Public/Private）**、Description・Topics設定、Settings全般、Appのインストール対象リポジトリ選択 | 大量ファイルのアップロードには不向き（pushはコネクターへ渡す）。2FA等の追加認証が出たらユーザーの手が要る場合がある |
| gh CLI | VMに導入済みでも通常**未ログイン** | （ログインすれば）ほぼ全部 | コネクター経由のpush手順では `gh auth login` 等の別認証フローを新規に始めない（コネクターdocの規定）。トークンをチャットで受け取らない |
| git直接 | `git clone/ls-remote https://github.com/...` | Publicリポジトリの読み取り・clone・HEAD確認は認証なしで可 | pushは認証必須。VMのSSH鍵はGitHub未登録（`Permission denied (publickey)` 実測2026-12-25）なのでSSH push不可。HTTPS push用の資格情報も無い |

要点：**作成と設定はブラウザ、ファイルの中身はコネクター**。この分担が最短。
「コネクターで403→ユーザーの手作業をお願いする」は誤りで、ブラウザ経路で
自分で作れる（複数のPublic/privateリポジトリ公開で実証済み）。

## 標準フロー：新規パッケージのPublic公開

1. パッケージを永続場所に置く（`/tmp` に置かない。例 `~/workspace/<name>-pkg/<repo>/`）。
   個人情報・秘密情報のgrep点検（名前・アカウント・トークン・cookie等）を通す。
2. 既存確認：コネクター `search_repositories`（`user:<owner> <repo>`）で同名が無いか見る。
3. ブラウザで空リポジトリを作成（Public、README/.gitignore/ライセンス初期化なし）。
   Descriptionは作成時に付けられる。**Topicsは空リポジトリでは付けられない**
   （About欄自体が表示されない。2026-12-25実測）ので、初回push後にブラウザで追加する。
4. コネクター `push-files` でスナップショットpush（下記手順）。
5. 読み戻し検証：`get_file_contents` で主要ファイル、`list_commits` でHEAD、
   `git ls-remote https://github.com/<owner>/<repo>.git HEAD` で公開側からも見えるか。
   ブラウザでトップページのREADME表示も確認できるとなお良い。
6. 実行ビットが要るスクリプトは、push後にモードが落ちている前提でREADMEに
   `chmod +x` を書くか、利用側で付ける（スナップショットpushはモードを保持しない）。

## コネクターpush（snapshot）の手順

正本は `/opt/hatch/connectors/github/CONNECTOR.md` と
`references/snapshot-push.md`。要点だけ再掲する。

- 状態確認：`/opt/hatch/bin/github status` と `accounts`（ownerの `account_id` 特定。
  複数アカウント時は各コマンドに `--account`）。
- 読みは `call-read-tool`（レビュー済み読み取りツールのみ）、書きは `call-tool`
  （毎回承認カード）か専用の `push-files`。
- ファイル一覧はNUL区切りマニフェストをソース外に書く：
  `printf '%s\0' README.md SKILL.md bin/xw > paths.bin`
  （`.muse-github-snapshot-sync.json` 系は絶対に含めない。同期記録はソースの
  隣に置かれ、他リポジトリの情報や絶対パスを含みうる）
- push：
  `/opt/hatch/bin/github push-files --owner <owner> --repo <repo> --branch main --message '<msg>' --source-dir <abs-dir> --paths-file <paths.bin>`
- 空リポジトリへの初回pushは、push側が初期化する場合がある（生成READMEが
  残る／置き換わる）。空であることを直前に再確認してから実行する。
  実測例：空確認は `list_commits` の
  `409 Git Repository is empty` が明示証拠になる。push時に「Initial commit」が
  先に作られ、その上にスナップショットcommitが積まれた（生成READMEは
  選択したREADME.mdに置き換わり、余分なファイルは残らなかった）。
- 成功したら返った完全なcommit SHAと送信パスを、ソース隣の
  `<source-dir>.muse-github-snapshot-sync.json` に追記する（既存エントリ保持）。
  失敗・不明時は記録を進めず、現状を読み直してから再試行する（二重push防止）。
- 既存リポジトリの更新は、同期記録のSHAを基準にリモートと突き合わせてから。
  乖離・基準不明なら止めてユーザーに確認する。

## 操作別の経路早見

| 操作 | 経路 |
|---|---|
| リポジトリ作成／削除／可視性変更／Topics／Description／Settings | ブラウザ |
| Appの対象リポジトリ選択（privateが見えない時） | ブラウザ（install-url。コネクターdocの手順） |
| ファイルpush・更新・削除、ブランチ、Issue/PR、検索、読み | コネクターMCP |
| Publicリポジトリのclone・HEAD確認・差分取得 | git直接（HTTPS、認証なし） |
| リリース作成・タグ付け | コネクターに作成ツール無し（読みのみ）→ ブラウザ |
| コラボレーター招待 | コネクターは一覧読みのみ → ブラウザ |

## 詰まった時の切り分け

- `403 Resource not accessible by integration` → App権限の天井。リポジトリ作成・
  設定系ならブラウザへ即切替。対象リポジトリ未選択でも起きるので、privateが
  見えない場合はインストール対象の選択を疑う（再OAuthはしない）。
- リポジトリが見つからない → アカウント取り違え（`accounts` で確認）と
  インストール対象未選択を先に疑う。OAuth切断・再認可は最後の手段。
- ブラウザでログインできない → 保存済みログインの失効。Secure Vaultの
  再登録をユーザーにお願いする前に、コネクター経路で済む作業を先に片付ける。
- pushが検証で弾かれる → 非UTF-8・シンボリックリンク・2,000ファイル／16MiB超・
  マニフェスト末尾NUL欠けを疑う。対象を勝手に落とさず、理由を報告する。

## 状態チェック

`bin/gh-check` で経路の現況を一括確認できる（コネクター状態・アカウント・
ghログイン有無・SSH鍵の登録有無・任意でPublicリポジトリのHEAD）。
秘密情報は出力しない。

## ルーター `bin/ghops`（採用した型の実装）

調査で採用した型は文書だけでなくルーターに実装してある。全コマンドJSONレシート出力、
対象は `owner/repo` 明示必須（カレント推測なし）、書き込みはdry-runデフォルト＋`--yes`。

| 操作 | 経路とfallback |
|---|---|
| `status` | ローカル判定（コネクター接続／gh認証／git有無＋方針表示） |
| `repo-view` / `read-file` / `issues` / `prs` | コネクター → gh（認証済み時）→ git-public（Publicのみ）。読みはfallback可 |
| `tree` | gh（認証済み時）→ git-public clone。MCPカタログにツリー取得が無い穴を埋める |
| `search repos/issues/prs/code/commits` | コネクター → gh（`--` 区切りで除外クエリ対応）。両方死んだら正直に失敗を返す |
| `pr-gate` | マージ前にdiff stat＋checks（gh）／PR詳細（コネクター）を必ず見る関門 |
| `create-plan` | ブラウザ作成の手順書を生成。コネクター作成は403と分かっているので試さない |
| `push-snapshot` | コネクター単独。同期記録の混入・欠落ファイルを事前に弾く。失敗・不明時はfallbackせず止めて読み戻す（二重commit防止） |

切り捨てたもの：Copilot CLI連携、PRレビュー特化の自動コメント、swarm型リリース
オーケストレーション、対話プロンプト前提のコマンド、トークンを扱う認証フロー。
理由はどれも「経路選択」という本スキルの核から外れるか、承認ゲートと衝突するため。

## gh CLI経路（認証済み環境での型）

今のVMでは未ログインだが、認証済み環境（ユーザーの手元・別ホスト）では
ghが最速の経路になる。既存スキル調査（下記）から採用した型：

- **対象は明示する**：カレントリポジトリ推測に頼らず `-R <owner>/<repo>` を付ける。
  書き込み前に対象リポジトリを読み戻して確認する。
- **構造化出力**：`--json <fields>` ＋ `--jq '<expr>'` で機械可読にする。
  人間向け表示をパースしない。
- **非対話フラグ**：`gh issue create --title ... --body ...` のように
  対話プロンプトを出さない形で呼ぶ（エージェント実行では必須）。
- **検索の除外クエリは `--` で区切る**：`gh search issues -- "is:open -label:bug"`
  のようにしないと `-label` がフラグと解釈されて壊れる（aaddrick/gh-cli-search
  の指摘を採用）。
- **読み取りの定型**：概要 `gh repo view <owner>/<repo> --json ...`、
  ファイル一覧 `gh api repos/<owner>/<repo>/git/trees/<branch>?recursive=1 --jq '.tree[].path'`、
  ファイル内容 `gh api repos/<owner>/<repo>/contents/<path> --jq '.content' | base64 -d`、
  PRは `gh pr diff <n> --stat` と `gh pr checks <n>` をマージ判断の前に見る。
- **認証**：`GH_TOKEN` 環境変数が保存済み資格情報より優先される。
  トークンをチャット・ファイル・ログに残さない。Museのコネクターpush手順では
  ghの別認証フローを新規に始めない（コネクターdocの規定）。

## 調査・読み取りの意思決定ツリー

目的別に最初の1手を固定する（botingw/github-browser-skill の構成を参考に、
コネクター経路にも対応付けた）：

| 目的 | 最初の1手 | 次 |
|---|---|---|
| リポジトリを理解する | README＋メタデータ（`gh repo view` / コネクター `get_file_contents`） | ツリー一覧→主要ファイル |
| Issue/PRを読む | 本文＋コメント（`gh issue/pr view --comments` / コネクター `issue_read`・`pull_request_read`） | PRならdiff statとchecks |
| 探す（コード・Issue・リポジトリ） | 検索（`gh search ...` / コネクター `search_*`）。除外クエリは `--` 区切り | 上位1〜2件を深読み |
| エコシステム調査 | リポジトリ検索をスター順→候補のライセンス・更新日・規模を表にする | 採用判定（下記） |

## 外部スキルの採用判定（2026-12-25調査）

経験則だけでなく既存実装を調べ、型だけ採用した。コード・文章の転載はしていない。

| 候補 | ライセンス | 判定 |
|---|---|---|
| github/github-mcp-server（公式、★35k） | MIT | 採用済み経路そのもの。コネクターの47ツールはこのカタログ。作成系の403はApp権限側の天井で、MCP自体の欠落ではない |
| doug-skinner/github-cli-claude-skill | 無し（転載不可） | 型のみ採用：対象明示・JSON出力・非対話フラグ・操作別ガイド分割 |
| aaddrick/gh-cli-search | MIT | 採用：検索除外クエリの `--` 区切り、検索構文の落とし穴集 |
| botingw/github-browser-skill | 無し（転載不可） | 型のみ採用：目的別意思決定ツリー、gh apiでのツリー/内容取得の定型 |
| JayTing511/claude-github-kb-skill | MIT | 部分採用：検索→深読みの2段構え。Copilot CLI連携は対象外 |
| SpillwaveSolutions/pr-reviewer-skill | 無し | 見送り：PRレビュー特化で本スキルの範囲外。diff stat＋checksを事前に見る点だけ取り込んだ |
| comsky/remy-skill-recipes（gh-ship-pr等） | MIT | 参考：PR出荷手順の粒度。本スキルは経路選択に絞り、出荷手順は各プロジェクト側に置く |

## 実測記録

- privateリポジトリ作成でコネクター403→ブラウザ作成後にAppが新privateリポジトリを読めることを確認（インストールが全リポジトリ対象の場合）。
- Publicパッケージ公開を複数回実施。Topics追加は初回push後にブラウザ、が定型。
- Publicパッケージ公開の実タスクで本スキル化。gh CLI未ログイン環境、SSH鍵未登録環境でも、
  ブラウザ作成＋コネクターpush＋Publicの `git ls-remote`（認証なし）で完走できることを実測。
