# UsageBar

Codex CLIとClaude Codeの5時間・週間の使用量をmacOSメニューバーに表示するTauri v2アプリです。
APIキーは使わず、それぞれのCLIに保存された既存のサブスクリプションログインを利用します。
Dockには表示されない常駐型（メニューバー）アプリです。

## 機能

- メニューバーに残量を表示。サービスの示し方（`Codex` / `Claude` のテキスト、または `CX` / `CC` の頭文字アイコン）と、残量の示し方（`94%` の数字、または `◔` の円形ゲージ）を組み合わせて切替可能（例: `Codex 94% · Claude 96%`、`[CX] ◔ · [CC] ◕`）。表示するのは**いちばん短い枠**（通常は5時間枠。Codexが週間枠しか返さないときは週間枠）
- 頭文字アイコンは自作のもので、OpenAI・Anthropicの公式ロゴは使っていません（どちらの商標ガイドラインもロゴの使用に事前の許諾を求めているため）
- クリックで各枠の残量、リセット時刻、プラン、取得状態を確認。枠の名前（`5時間` / `週間`）はCodexが返す枠の長さから決まる
- 残量がしきい値以下になったときのmacOS通知（Codex・Claudeごとに個別設定）と、Claudeの枠がリセットされたときの通知。それぞれON/OFF可能
- 自動更新間隔の設定（5分・10分・15分・20分・30分）
- 手動更新
- GitHub Releasesからの署名検証付き自動更新

## インストール

[Releases](https://github.com/OsakanaForge/usage-bar/releases) の `.dmg` を開き、`UsageBar.app` を Applications にドラッグします（Apple Silicon向け）。

署名・公証はしていないため、初回起動時はAppを右クリック →「開く」で実行してください。

### 「"UsageBar.app" は壊れているため開けません」と表示される場合

署名・公証していないアプリには、ダウンロード時にmacOSの隔離属性（quarantine）が付与され、Gatekeeperが「壊れている」と誤表示してブロックすることがあります（実際にファイルが壊れているわけではありません）。この場合は、Appを Applications にコピーしたうえで、ターミナルで隔離属性を外してください。

```bash
xattr -dr com.apple.quarantine /Applications/UsageBar.app
```

実行後、改めて `UsageBar.app` を起動できます。

## 設定

トレイメニューの「設定…」から、メニューバーの表示形式・自動更新間隔・通知のON/OFF・通知しきい値を変更できます。変更は操作ごとに自動保存されます。
設定画面の下部には、直近の使用量の取得状態（正常に取得できているか、取得できなかったサービスとその理由）が表示されます。
設定は `~/Library/Application Support/UsageBar/settings.json` に保存されます。
直近の取得結果は `~/Library/Application Support/UsageBar/status.json` にキャッシュされます。

## 取得方法

アプリはローカルの `codex app-server` を起動し、JSON-RPCの
`account/rateLimits/read` を呼び出します。認証ファイルやアクセストークンは読みません。

Codex CLIが未ログインの場合は、先に次を実行してください。

```bash
codex login
```

Claude Codeは擬似端末内で `/usage` を開き、その表示から使用率とリセット時刻を取得します。
通常の取得ではKeychainのOAuth資格情報や `~/.claude/settings.json` を直接読み書きしません。
v0.1.5以前から更新した場合に限り、旧版のUsageBar自身が登録した `statusLine` 設定を
初回起動時に解除します。他のStatusLine設定は変更しません。
Claude Codeが未導入・未ログインの場合は、先に次を実行してください。

```bash
npm install -g @anthropic-ai/claude-code
claude auth login
```

## 開発

```bash
npm install
npm run tauri dev                                  # 開発起動
cargo test --manifest-path src-tauri/Cargo.toml    # テスト
npm run tauri build                                # .app と .dmg をビルド
src-tauri/target/debug/usage-bar --probe           # 取得結果をJSONで確認（診断用）
```

ビルド成果物:

```text
src-tauri/target/release/bundle/macos/UsageBar.app
src-tauri/target/release/bundle/dmg/UsageBar_<version>_aarch64.dmg
```

## リリース

`main` にマージ済みのコミットへ保護された `v*` タグをpushすると、承認後にGitHub Actionsが自動更新の成果物をReleasesへ公開します。
リリース前に、Tauri updaterの秘密鍵とパスワードをGitHubの `release` EnvironmentのSecretsへ登録してください。

- `TAURI_SIGNING_PRIVATE_KEY`: `.tauri/usage-bar.key` の内容
- `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`: 鍵生成時に設定したパスワード（今回生成した鍵では不要）

秘密鍵を紛失すると既存ユーザーへ更新を配信できなくなるため、安全な場所にもバックアップしてください。公開鍵のみ `tauri.conf.json` に含まれます。
