# 0.2.0 の検証

2026-12-06、macOS arm64、Unity CLI 1.3.0。開発プロジェクトの隔離コピーを使用。

## 自動検証

- Unity 6000.6.12f1 / Test Framework 1.8.0 / Pipeline 1.0.1 で EditMode 16 件成功。実サービス解決、8 コマンドの登録と引数名、検索競合・期限、旧キャッシュ、失敗・中断を含む。
- 同じ Editor で Pipeline を除いた別プロジェクトでも 16 件成功。CLI 登録のテストは CLI アセンブリの不在確認に切り替わる。各構成で失敗・スキップ 0 件。
- MA-DIAG-001、MA-CACHE-001、MA-SEARCH-001〜003、MA-DL-001〜003、MA-IMPORT-001〜002、MA-CLI-001〜002 の対応は [仕様](../specs/my-assets.md) を参照。静的検査で 34 GUID、README 一致、リンク、開発用依存と lock の一致を確認。

## 実サービスと CLI

- 6000.6.6f1 通常起動、Hub ログイン済み。旧定義の引数が ----query と登録される不具合を再現。修正後に検索、ページサイズ指定、キャッシュ検索、未取得製品の取得、状態照会、製品 ID 指定の導入、完了後の abort=false を確認。取得は None → Pending → DownloadRequested → Completed、409989 bytes。
- 6000.6.12f1 の batchmode では内部 API 互換、未ログインで NOT_LOGGED_IN。既存キャッシュは Cached。ここから同一製品の ID 指定導入に成功。
- 両環境で unity assets inspect の全 131 エントリーについて展開先の存在と .meta の GUID 一致を確認。Console エラー 0。素材の旧 TextureImporter 形式などの警告あり。
- 6000.6.12f1 の GUI 初回起動は利用規約画面で終了。最新版のログイン時通信、実転送中の取消、他 OS は未検証。中断時のロジックは自動テストで検査。生ログ、アカウント情報、製品ファイルは配布対象外。

## ソース識別

パッケージ内の .cs / .asmdef / package.json 計 21 ファイル。リポジトリ相対パス順に UTF-8 パス、NUL、内容を連結した SHA-256 は `ba22021f12cf613d2eb23ffe696b9014b947d818a17dd736b1b4c4ea73cfd440`。
