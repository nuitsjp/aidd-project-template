# AIDD Project Template

**最初に、今回の対象全体を静的 HTML で見られるようにします。** 画面をたどってイメージを固めてから、利用者の目的をユースケースに、操作と結果をシナリオに落とします。各工程の終わりに一律で承認を求めず、判断や許可が必要な箇所だけを確認します。

```mermaid
flowchart TD
    scope["目的・範囲"] --> ui{"画面あり？"}
    ui -->|はい| preview["対象全体の静的 HTML"]
    preview --> check["全画面・状態・導線を確認"]
    check -->|修正| preview
    check -->|具体化できた| uc["目的別のユースケース一覧"]
    ui -->|いいえ| io["入出力・起動契機"] --> uc
    uc --> scenario["対象系列の手順と受け入れ条件"]
    scenario --> dev["実装と実処理の検証"]
    scenario -. 必要時のみ .-> mock["動作モック・テーブル設計"]
    mock --> dev
```

[画面案の雛形](template/.agents/skills/usecase-docs/assets/ui-preview.html) は、保存してブラウザーで開くとオフラインで操作できます。[画面案を仕様に落とす例](docs/usecase-examples.md) も参照してください。静的 HTML は技術に依存しない検討用で、WPF を Web アプリに変えたり、製品用の UI を二重に実装したりしません。

## 1. 配布物と役割

| ファイル | 役割 |
| --- | --- |
| [README.md](template/README.md) | プロジェクトの概要と実行手順への案内 |
| [AGENTS.md](template/AGENTS.md) | AIエージェントの行動規範（現在地、停止点、文書管理、完了報告） |
| [docs/document-policy.md](template/docs/document-policy.md) | 適用する標準、モック適用範囲、正本の配置、仕様変更の対象 |
| [docs/project.md](template/docs/project.md) | 目的・制約、ユースケース一覧、確認した事実、実行・検証手順 |
| [.agents/skills/usecase-docs/](template/.agents/skills/usecase-docs/SKILL.md) | 画面案とユースケース・シナリオの作成手順と雛形。実仕様は `docs/usecases/<名称>/README.md` とその `scenarios/<名称>.md` に作成 |
| [docs/architecture.md](template/docs/architecture.md) | システム構成、共通方針、実現パターン一覧、設計上の制約 |
| [docs/design/UCP-1.md](template/docs/design/UCP-1.md) | 実現パターンごとの具体的な処理・役割・境界 |
| [docs/design/data.md](template/docs/design/data.md) | 保存形式と型の対応（テーブル設計は DB 使用時に `docs/design/data.dbml` へ DBML で記載） |
| [docs/standards/design-and-documentation.md](template/docs/standards/design-and-documentation.md) | 設計と文書化の基準、先行成果物の範囲、完了基準、変更手続き |
| [docs/standards/mock-driven-development.md](template/docs/standards/mock-driven-development.md) | 画面案、仕様化、確認条件、系列ごとの進め方と動作モックの境界 |
| [docs/standards/testing.md](template/docs/standards/testing.md) | テストの根拠と検証レベル、シナリオテスト、公開境界・部品のテスト、テストの分離 |
| [scripts/doc_check.py](template/scripts/doc_check.py) | 文書整合の判定6件（リンク、絶対パス、禁止記録・重複本文、ユースケース・シナリオ構造、標準ハッシュ、証跡・行数報告）。Python 3 標準ライブラリのみ |

正本の役割は [文書方針](template/docs/document-policy.md#sources) で定め、他の箇所には参照を置きます。現在の仕様・制約・手順のみを維持し、決定経緯・承認履歴・検証実績は配布文書へ保存しません。`docs/standards/` は配布元からの輸入物として編集せず、固有差分は `docs/document-policy.md` 第1節に記載します。

`scripts/doc_check.py` の実行には Python 3 が必要です（Python を使わない構成では導入を見送り、その旨を `docs/document-policy.md` 第1節の差分欄に記録します）。本テンプレートは [MIT ライセンス](LICENSE) で配布しているため、コピー時も著作権表示と許諾文を保持してください。

## 2. 新規プロジェクトへの導入

本リポジトリを取得し、`template/` の内容と `LICENSE` を新プロジェクトのルートへコピーします。正式に採用する際は、変更のない固定コミットのチェックアウトを使い、配布元で `git rev-parse HEAD` が返す40桁のSHAを `docs/document-policy.md` の採用元固定コミット欄に記録します。未コミットの保守変更からの生成は検証用とし、公開済みの採用コミットと混同しません。

技術固有の新規プロジェクトは、該当する `init:*` を必ず配布元ルートから新しい空のディレクトリへ実行して作成します。既存リポジトリへ導入する場合も、まず空の一時ディレクトリへ同じコマンドを実行し、生成結果を確認してから、生成された製品ルートの必要な全構成を既存の製品ルートへ移します。`reference/` だけをコピーして製品コードを新規実装する手順は使いません。生成後は、製品ルートに共通文書・検査資材・`LICENSE` と対象技術の製品コード・設定・ソリューション・テストがそろい、`reference/` に参照実装の元の名前と内容が残っていること、製品側の名前置換と生成物の除外が行われていることを確認します。既存出力先が拒否されることも確認し、各節に記載した生成先の検証を実行してから開発を開始します。

PowerShell での実行例（`my-project` は任意のプロジェクト名）:

```powershell
$templateSource = (Resolve-Path -LiteralPath './template').Path
$projectTarget = Join-Path (Split-Path -Parent (Get-Location).Path) 'my-project'
if (Test-Path -LiteralPath $projectTarget) {
    throw 'コピー先が存在します。新しい名前を指定するか、第4節の既存プロジェクト向け手順を使ってください。'
}
New-Item -ItemType Directory -Path $projectTarget | Out-Null
Get-ChildItem -LiteralPath $templateSource -Force | Copy-Item -Destination $projectTarget -Recurse
Copy-Item -LiteralPath './LICENSE' -Destination $projectTarget
Set-Location -LiteralPath $projectTarget
```

bash での実行例（コピー先が既に存在する場合は `mkdir` が失敗して停止します）:

```bash
mkdir ../my-project && cp -r template/. ../my-project && cp LICENSE ../my-project && cd ../my-project
```

コピー後に `python scripts/doc_check.py` を実行し、リンクと文書構造の整合性を確認します。隠しディレクトリ `.agents/skills/usecase-docs/` もコピー対象です。製品の画面案・ユースケース・シナリオはまだありません。同梱の雛形は実仕様の検査対象外です。採用時の記入は第3節から始めます。共通版と各拡張の README にも、この開始手順への案内を残しています。

AIエージェントを利用する場合は、プロジェクト側の `AGENTS.md` が読み込まれるよう設定します。ツール固有の設定が必要な場合も規則を複製せず参照にとどめます。例えば Claude Code では、ルートに `@AGENTS.md` と記載した `CLAUDE.md` を配置します（詳細は [公式ドキュメント](https://code.claude.com/docs/en/memory) を参照）。

```markdown
@AGENTS.md
```

### Wailsアプリの初期状態を生成する

Windows向けのGo・React参照実装は [wails-template/reference/](wails-template/reference/README.md) にまとめています。miseを用意し、本リポジトリのルートで実行します。設定の信頼確認を求められた場合は、`mise.toml` の内容を確認して `mise trust` を実行してください。生成に使うNode.jsの版はルートの`mise.toml`で指定しています。

```powershell
mise run init:wails ../my-wails-app --name Company.Product
cd ../my-wails-app
mise trust
mise run setup
mise run setup:browser
mise run verify
```

生成は `template/` → `wails-template/` の順にコピーし、ルートの `LICENSE` を配置したうえで、参照アプリの `docs/` と `README.md` を除く一式を製品ルートへコピーします。製品側では `build/app.json` のアプリ ID と表示名を `--name` の値に、実行ファイル名・Go モジュール名・npm パッケージ名を小文字とハイフンにした値（例: `company-product`）に合わせます。アプリ ID は保存先と多重起動の判定に使うため、製品と参照アプリを同じ端末で実行してもデータを共有しません。サンプルは生成先の `reference/` に元の内容で残します。ルートの `docs/` は製品の現行仕様を記述する場所で、`template/` の共通版から始まります。参照実装のユースケース・シナリオは `reference/docs/` にあります。出力先の親ディレクトリは事前に用意し、既存の出力先は指定しないでください。生成タスクは依存取得やビルドを行いません。`wails-template/` 単体をコピー・実行せず、生成先で開発してください。共通側の変更を取り込んだ初期状態は新しい出力先へ再生成して確認し、既存プロジェクトへの反映は第5節に従って差分を確認します。必要な環境と生成後のセットアップ・起動は [Wailsの実行手順](wails-template/reference/docs/project.md#commands) に従い、製品ルートと `reference/` のそれぞれで実行します。

### Reactアプリの初期状態を生成する

React・Node.js・SQLiteの参照実装は [react-template/reference/](react-template/reference/README.md) にまとめています。Wailsと同じ前提で、本リポジトリのルートから実行します。

```powershell
mise run init:react ../my-react-app
cd ../my-react-app
mise trust
npm run setup
npx playwright install --only-shell chromium
npm run verify
```

配置の規則はWailsと同様です。参照アプリを製品ルートへコピーし、サンプルを `reference/` に残します。生成タスクは依存取得やビルドを行わず、既存の出力先は拒否します。`react-template/` 単体をコピー・実行せず、生成先で開発してください。必要な環境と生成後のセットアップ・起動は [Reactの実行手順](react-template/reference/docs/project.md#commands) に従い、製品ルートと `reference/` のそれぞれで実行します。

### React・.NETの初期状態を生成する

React・ASP.NET Core・SQLiteの実行可能なサンプルは [react-dotnet-template/reference/](react-dotnet-template/reference/README.md) にまとめています。生成時にそのアプリ一式を製品ルートへコピーし、製品側の C# 名前空間、プロジェクト名、アセンブリ名と npm パッケージ名を指定した製品名に合わせます。サンプルは生成先の `reference/` に元の名前と内容で残します。ルートの `docs/` は製品の現行仕様を記述する場所で、メモのユースケース・シナリオは `reference/docs/` にあります。

```powershell
mise run init:react-dotnet ../my-react-dotnet-app --name Company.Product
cd ../my-react-dotnet-app
mise trust
mise run setup
mise run setup:browser
mise run verify
cd reference
mise trust
mise run setup
mise run setup:browser
mise run verify
```

`template/`、`react-dotnet-template/`、ルートの `LICENSE` を配置し、参照アプリから `backend/`、`frontend/`、`contracts/`、`tests/`、アプリの設定とスクリプトを製品ルートへコピーします。`--name` には `Company.Product` のような ASCII の C# 識別子をドットで区切って指定します。C# の予約語は使用できません。製品側には `<製品名>.slnx`、`backend/<製品名>.csproj`、`frontend/<製品名>.Frontend.esproj` と、`tests/dotnet-unit/<製品名>.UnitTests.csproj`、`tests/dotnet-integration/<製品名>.IntegrationTests.csproj` を配置します。生成先ルートと `reference/` にそれぞれ完全な `mise` アプリタスクがあり、`mise run dev` は Vite と .NET を起動し、`mise run build` と `mise run start` は UI を .NET に同梱します。Visual Studio では製品ルートの `<製品名>.slnx` を開き、`backend/<製品名>.csproj` をスタートアッププロジェクトにします。サンプルは `reference/App.slnx` から同様に起動できます。生成は依存取得やコード生成を行わず、既存の出力先は拒否します。

テンプレート開発時は `react-dotnet-template/` で製品文書、`react-dotnet-template/reference/` で参照アプリを検証します。source の文書検査は共通の `template/` と拡張側を一時生成先へ重ねます。製品側の実装・設定と依存ロックは生成後に採用先で管理します。生成・起動・検証の詳細は [参照実装の実行手順](react-dotnet-template/reference/docs/project.md#commands) に従います。

### WPFアプリの初期状態を生成する

Windows向けの純粋なWPF参照実装は [wpf-template/reference/](wpf-template/reference/README.md) にまとめています。.NET Framework 4.8.1を標準とし、KamishibaiでViewとViewModelを構成します。ビルド用の.NET SDKは10.0系列の安定版を `global.json` で指定し、C#の言語版は `latest` を指定します。開発端末には.NET Framework 4.8.1 Developer Packと、Visual Studioの「.NETデスクトップ開発」を用意します。生成コマンドにはmiseとNode.js 22.16以上が必要です。

参照実装のユースケースはノート一覧の表示、ノート詳細の表示、ノートの追加、ノートの更新、ノートの削除の5件です。文書とFriendlyのE2Eテストをユースケース・シナリオごとの同名ファイルで対応させています。

```powershell
mise run init:wpf ../my-wpf-app --name Company.Product
cd ../my-wpf-app
mise trust
mise run setup
mise run verify
```

`template/`、`wpf-template/`、ルートの `LICENSE` を配置し、参照アプリの `README.md` と `docs/` を除く一式を製品ルートへコピーします。`--name` は予約語を除くASCIIのC#識別子をドットで区切って指定します。製品側のC#名前空間、ソリューション名、プロジェクト名、アセンブリ名を製品名に合わせ、`<製品名>.slnx`、`app/<製品名>.csproj`、`tests/unit/<製品名>.UnitTests.csproj`、`tests/integration/<製品名>.IntegrationTests.csproj`、`tests/e2e/<製品名>.E2eTests.csproj` を配置します。参照アプリは `reference/` に元の名前と内容で残し、製品と参照アプリの保存領域・多重起動判定を分けます。ルートの `docs/` は共通版から始め、製品の現行仕様を記述します。生成は依存取得やビルドを行わず、既存の出力先を拒否し、`bin/`・`obj/`・試験結果・試験用データなどの生成物を配布しません。

製品ルートで `mise run dev` を実行すると、リポジトリで管理する開発用の初期データ `dev-data/notes.db` を使って実処理で起動します（初期状態へは `git restore dev-data/notes.db` で戻します）。`mise run dev:mock` では試験用固定データで対話を確認できます。`mise run package` は配布物を作成します。Visual StudioのF5は製品ルートの `<製品名>.slnx` を開き、`app/<製品名>.csproj` をスタートアッププロジェクトにします。参照アプリは `reference/App.slnx` と `reference/app/App.csproj` を使用し、`reference/` で同じセットアップ・起動・検証コマンドを実行します。必要な環境とネイティブUI検証・配布の手順は [WPFの実行手順](wpf-template/reference/docs/project.md#commands) に従います。

テンプレート開発時は `wpf-template/` でツール導入と製品文書検査、`wpf-template/reference/` で参照アプリのビルド・テストを行います。生成先ルートの `mise.toml` は参照実装から配置したアプリ用タスクです。共通の標準・検査器・文書スキルは拡張側へ複製せず、生成先で一組として検証します。製品側の実装・設定と依存ロックは生成後に採用先で管理します。

## 3. 初期セットアップと最初のユースケース

[共通の手順](template/docs/standards/mock-driven-development.md#workflow) は共通版・Wails・React・React＋.NET・WPF で同じです。生成済みのサンプルや `reference/` の仕様は製品の決定事項ではありません。

1. **目的と範囲を把握する。** `docs/document-policy.md` に採用元固定コミット・適用範囲・固有差分を記入し、確定したら「適用済み」とします。依頼から分かる目的・利用者・対象内外・制約を `README.md` と `docs/project.md` 第1・2節に記します。まだユースケース一覧や詳細設計は作りません。
2. **対象全体を描いて見直す。** UI があれば [作成用スキル](template/.agents/skills/usecase-docs/SKILL.md) の例を参考に、製品の `docs/ui-preview.html` を作ります。画面一覧から各画面と主要状態をたどり、ブラウザーで自分で確認してから開き方を利用者に示します。修正はまず HTML に反映します。画面のない処理は HTML を作らず、起動契機・入力・結果を整理します。
3. **仕様へ落とす。** [画面案の完了条件](template/docs/standards/mock-driven-development.md#preview) を満たしたら、`docs/project.md` 第3節で目的別に整理します。外部依存の確認結果は第4節、共通の構成と制約は `docs/architecture.md` に記入します。対象の主成功系列から親子の仕様を具体化し、拡張は着手時に1本ずつ加えます。
4. **1系列ずつ実処理へつなぐ。** 動かす必要がある系列だけ動作モックを使い、テーブル変更時は DBML を検証します。実装後は対象の受け入れ条件をテストで固定し、実環境と CI の結果を報告します。

[確認が必要になる条件](template/docs/standards/mock-driven-development.md#decisions) は全工程に共通です。例えば、表示順を既存画面に合わせられる場合はそのまま進め、保存済みデータを上書きするか履歴として残すかが決まっていない場合は、影響と推奨案を示して尋ねます。回答が必要な箇所と切り離せる同一範囲の作業は続けます。

## 4. 既存プロジェクトへの導入

既存の構成や要件に合わせて、必要な要素を段階的に取り込みます。

1. **正本の対応付け**: 既存文書の役割を確認し、テンプレートの各責務に対応付けます（既存文書がある場合、`docs/project.md` への転記は不要）。
2. **標準の差分管理**: 既存の規約と競合する場合は理由と影響を確認し、合意済みの差分のみを `docs/document-policy.md` 第1節に記録します（`docs/standards/` 本文は改変しない）。
3. **文書方針への記載**: `docs/document-policy.md` に採用元固定コミットと差分を記載します（テンプレート構成への全面的な統一は不要）。
4. **段階的な適用**: 今回の変更が及ぶ画面・状態と前後の導線だけを第3節の対象とします。既存機能の遡及的なユースケース化やモック化、不要なリファクタリングは行いません。

## 5. 配布元の更新取り込み

配布元の更新前後のコミット間の差分とコミットメッセージで、採用する変更と必要な書式移行を確認し、次の単位で更新します。規則の採用判断と、ファイルの機械的な差し替えは分けます。

| 対象 | 更新方法 |
| --- | --- |
| `AGENTS.md`、`docs/standards/` の3標準、`scripts/doc_check.py`、`.agents/skills/usecase-docs/` のスキルと雛形3件 | 配布元が管理する9ファイル。同じ固定コミットから一組で差し替える。固有規則は `docs/document-policy.md` の差分欄で管理する。 |
| `README.md`、`docs/project.md`、`docs/architecture.md`、`docs/document-policy.md`、`docs/ui-preview.html`・`docs/design/`・ユースケース／シナリオ本文・技術固有文書 | 初回生成後は採用先が管理する。雛形の全文は同期せず、コミット間の差分にある必須項目の移行だけを適用する。現在の仕様と検証手順を維持する。 |
| React/Wails/React・.NET/WPFの実装・設定・DB移行履歴 | 初回生成後は採用先が管理する。参照実装の差分は個別に評価する。現在、継続同期する共通コードパッケージは提供しない。 |
| 外部依存と生成コード | 各プロジェクトで依存定義とロックを更新し、既存の生成・検証コマンドを実行する。生成コードは手でマージしない。最低対応版と検証に使ったツール版は区別する。 |

共通9ファイルは、配布元リポジトリで次を実行して更新できます（Node.jsとGitが必要です）。`OLD_COMMIT_SHA` は文書方針の更新前コミット、`NEW_COMMIT_SHA` は採用する更新後コミットの40桁SHAに置き換え、両コミットを配布元のローカルGitで参照できる状態にします。

```sh
node scripts/update-common.mjs ../my-project OLD_COMMIT_SHA NEW_COMMIT_SHA
```

コマンドは既存資材が更新前の原本と一致することを確認してから差し替えます（LFとCRLFの差は許容）。更新前コミットに存在しない追加資材は、採用先にも同名ファイルがないことを確認して配置します。全9件を確認し、ローカル変更・既存資材の欠落・追加先の競合・不正なコミットがあれば書き込まず停止します。固有文書・コード・文書方針には触れません。採用元が不明な場合は履歴から特定し、原本との差分を確認してから利用します。変更済みファイルを強制上書きする機能はありません。

差し替え後は採用先で `python scripts/doc_check.py .` を実行し、必要な書式移行を完了してから `docs/document-policy.md` の採用元固定コミットを更新します。文書の見出し・表・記録欄が変更される場合は、その移行手順も必要です。競合しないことだけで仕様や合意の維持を保証したとは扱いません。

画面案の雛形を含まない版からは、上記コマンドで共通資材へ `.agents/skills/usecase-docs/assets/ui-preview.html` を追加します。採用先の開始案内と文書方針にある旧手順・管理件数を差分で更新し、次に画面を追加・変更するときに製品の `docs/ui-preview.html` と `docs/project.md` からの参照を整えます。既存のシナリオの `UI確認` 欄は引き続き動作モックの要否を表し、既存の本文や過去の画面案は上書きしません。

既存のADR・合意履歴にだけ残っている現行仕様は正本へ統合してから履歴を削除し、検証表・過去の実行結果・それらへの参照も削除します。

## 6. 導入後の確認事項

- `scripts/doc_check.py` の出力の NG を確認し、`docs/document-policy.md` 第1節に記録された合意済みの採用差分に該当するものを除いて解消していること。
- 画面のある仕様変更では、画面案で対象全体をたどってからユースケース・シナリオへ落とし、必要な確認だけを行ったこと。画面案の内容や確認の順序・合意は静的検査では判定できません。
- 情報ごとに正本が1箇所に定まり、他の箇所がリンクで参照していること。今回変更した事実について重複と古い説明を確認し、更新または削除していること。
- 不要な文書・階層・依存関係が増加していないこと。
- モック対象のユースケースにおいて、現在の系列・受け入れ条件・再現手順が整合していること。
- テーブル追加・変更時、依存する実装の前に `docs/design/data.dbml` の変更を検証し、利用者の判断を要する点が解消していること。
- 最新コードで必要なテストと実環境検証が合格していること。未実施の確認は会話で報告し、完了と扱わないこと。
- ADR・決定経緯・承認原文・検証表が残っていないこと。静的検査は既知の記録形式と完全一致する長い本文の重複を検出する。言い換えた重複・陳腐化・承認内容・実施順序・検証範囲はレビューで確認し、NG 0件だけで完了扱いにしないこと。

## 7. 配布元の検証

配布元の保守では、ルートで`mise trust`、`mise run setup`、`mise run verify`を実行します。配布元スクリプトのESLint、全workflowのactionlint、共通文書検査と生成・更新処理のテストを実行します。`mise run audit`は配布元のnpm依存にある既知脆弱性を検査します。

各拡張は生成先の製品ルートと`reference/`の双方で検証します。型情報を使うESLint、設定・運用スクリプトの検査、整形確認とworkflow検査を既存の検証コマンドに含め、WailsではGoの未処理エラー・検査除外・整形も検査します。脆弱性監査は別タスクで行います。詳細は各参照実装の実行手順を参照してください。

配布元の`Template checks`はPR、mainへのpush、手動実行でWindowsとLinuxの生成処理とReact系アプリ、WindowsのWailsを検証し、生成先の製品・参照アプリ双方の既存テストとE2E、依存関係の監査を実行します。毎週月曜09:00（日本時間）の定期実行では依存関係を監査します。各拡張に含むworkflowは生成後の採用先で実行するものです。
