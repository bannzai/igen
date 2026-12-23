「偉言（igen）」という、悩みや今日のできごとを書くと、それに適した偉人が現れて出典付きの格言・ことわざで励ましてくれる iOS アプリを開発しています。チャットではなく「人生相談への返書」フォーマット。カウンセリング・セラピーは名乗らず、UI 文言にも医療を想起させる語（セラピー、カウンセリング、診断、処方など）を使いません。

要件・競合調査・マネタイズ・リスクは `documents/PROJECT.md` を参照してください。インフラ構成の決定は `documents/adr/0001-ios-swiftui-firebase-functions-firestore.md` にまとまっています。

## 設計の参照先と境界

- LLM 呼び出しと Firestore への書き込みは Functions を経由する。スキーマは `documents/design/db-schema.md`、アクセス方針は `.claude/rules/firestore-rules.md` を参照する
- UI 実装は `design_handoff_igen/README.md` をデザインの SSOT として再現する

## コードフォーマッター

- Swift: **swift-format**（Apple 公式）。indent は 2 スペース。Swift ファイルを新規作成・編集した場合、コミット前に `swift-format -i <対象ファイル>` を実行すること
- TypeScript (backend): **Biome**。lint と format を 1 ツールで完結させる

## 注意書き

- **main への push は禁止**
- **Maestro の成果物（`takeScreenshot` で生成される `.png` ファイル）はコミットしない**
- 名言・格言のデータに出典のないもの・LLM が生成したものを混入させない（`documents/PROJECT.md` のリスク 1「偽名言」参照）

## ビルド・テスト・UI検証・検証方法

ビルド・テスト・Simulator をどのマシンで動かすかは、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」、ios-simulator skill `~/.claude/skills/ios-simulator/SKILL.md` の Phase 1) に従う。下は、このリポジトリに固有の入口だけを書く。

### iOS

コンパイルチェック:

```bash
xcodebuild build \
  -project ios/Igen.xcodeproj \
  -scheme Igen \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro'
```

単体テストの実行:

```bash
xcodebuild test \
  -project ios/Igen.xcodeproj \
  -scheme Igen \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' \
  -only-testing:IgenTests
```

ビルド・テストのログは全文を `./tmp/` に保存し、warning / error を grep で検査して判定する。

### バックエンド

```bash
cd backend/functions
npm run lint    # Biome
npm run build   # tsc
npm test        # firebase emulators:exec --only firestore 配下で実行（Firestore はモックしない）
```

LLM 呼び出しは依存注入でモックする。ローカル開発は Firebase Emulator Suite（プロジェクト ID `demo-igen`）を使い、実プロジェクトなしで完結させる。

### 実装したUIの検証

simtunnel（GitHub Actions の macOS runner 上のリモート iOS Simulator。caller workflow は `.github/workflows/simulator-session.yml`）は、push したブランチを runner でビルドするため、public なこのリポジトリへ push できない秘匿情報を含む変更は確かめられない。Maestro E2E・XCUITest も runner 上では実行できない。

simtunnel を使う時の手順（このリポジトリの作業ディレクトリで実行する。session 名は小文字英数字とハイフンのみで、worktree ごとに一意にする。例: `igen-41`）:

1. 変更をコミットしてブランチを push する（通常は PR も作成する）。動作確認のために commit / PR を作ってよい
2. `SIMTUNNEL_WAIT_MINUTES=50 ~/ghq/github.com/bannzai/simtunnel/local/simtunnel up <session> --ref <ブランチ名> --wait` でセッションを起動する。build job がそのブランチを Release でビルドして runner の Simulator に install する（Release は本番 igen-prod に向くため、相談の送信は実 LLM 費用が発生する。Debug は Firebase Emulator に向くため runner 上では通信できない）
   - `SIMTUNNEL_WAIT_MINUTES` は、simtunnel の既定（ビルド済みアプリ向けの 20 分）に `.github/workflows/simulator-session.yml` の build job の `timeout-minutes` を足した値にする。既定のままでは build job のぶん待ち切れず exit 1 になる
3. `~/ghq/github.com/bannzai/simtunnel/local/simtunnel mcp-config <session> <worktree の絶対パス> --name mobile` で `.mcp.json` を書き、`/verify-ui-mobile-mcp` で確認する
4. App Check の検証を通したい場合（enforce 時や `app check verified` ログの確認）: runner のシミュレータは Debug provider になり、登録済みデバッグトークンが必要。セッション確立後にアプリを terminate し、WDA の `POST /session/{sid}/wda/apps/launch` の `environment` に `FIRAAppCheckDebugToken=<トークン>` を載せて relaunch してから確認する（トークンは `~/.config/igen/appcheck-debug-token-simtunnel.secret`。argv・ログ・リポジトリに値を書かない）。monitor モードならトークン無しでもリクエストは処理される（検証失敗として `app check verification failed` がログに残るだけで、検証を通過するわけではない）
5. 確認が終わったら `~/ghq/github.com/bannzai/simtunnel/local/simtunnel down <session>` で runner を解放する（放置しても `duration_minutes` で自動終了する）

| 目的 | スキル |
|---|---|
| シミュレータの用意（UI確認の起点。simtunnel とローカルの使い分け） | `/ios-simulator` |
| シミュレータ上での動作確認（中心） | `/verify-ui-mobile-mcp` |
| E2Eテストフローの作成 | `/maestro-flow-writer` |

### 実装後のテスト必須ルール

実装後は手動テスト前に必ず、以下のテストを実行する。該当するものがなければテストを新規作成する。作成・実行が難しい場合はユーザーに報告する。

- **ユニットテスト**: 該当する既存テストの実行、または新規テストの作成・実行
- **シミュレータでのUI確認**: UI変更がある場合、上記「ビルド・テスト・UI検証・検証方法」に従ってシミュレータを用意し、実行中のアプリを目視確認する

### PR作成時の動作確認の軌跡

- PRを作成する際は、動作確認のスクリーンショットを `gh-r2-image` でアップロードし、PR本文に埋め込んで軌跡を残すこと

<!-- qa-config begin -->
## QA

本リポジトリは QA.md 体系で手動 QA を管理する (整備: setup-qa skill、実施・記録: run-qa skill)。ルートの `QA.md` が起点で、feature ごとの QA.md がテスト項目と最終実行記録を持つ。

- 機能実装・UI 変更を含む PR は、作成前に該当 feature の QA を実施し、結果 (チェック・エビデンス・`last_verified_commit` / `last_verified_at`) を QA.md に記録する。未検証の項目は未検証である旨を QA.md に明記する (検証したことにしない)
- QA 対象 feature・対象外 feature・横断確認項目はルート `QA.md` を参照する
- QA.md のフォーマットは setup-qa skill の `references/qa-md-format.md` を SSOT とする (skill が無い環境では本リポジトリの既存 QA.md の形式に合わせる)
- 新規 feature の追加時は setup-qa skill の雛形で対応する QA.md を新設する
<!-- qa-config end -->
