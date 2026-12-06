---
name: unity-my-assets
description: Search owned Unity Asset Store products in My Assets, retrieve complete product packages, or monitor and cancel their downloads. Excludes individual media, UPM management, and standalone local imports.
---

# Unity My Assets

購入済み製品を丸ごと取得するときに使う。個別素材は Asset Library、UPM は Package Manager、手元のファイルの検査は `unity assets inspect` へ。製品取得の前に個別素材を検索する必要はない。

## 必要な環境だけ用意する

- 取得依頼では指定パスや既知の Asset Store-5.x キャッシュを先に確認する。製品・希望版が一致し、検査が通れば再取得を省く。購入履歴の照会にはオンライン検索を使う。
- 対象プロジェクトのルートで実行する。既存 Editor の PID とパスを記録する。取得だけなら既存の検証用プロジェクトを優先する。
- 接続済みなら `unity command --project-path . --query myassets` で登録を確認する。未接続時は manifest と埋め込みパッケージを調べる。CLI 操作に不足する依存だけ追加する。
  - Pipeline は `unity pipeline install --project-path . --version 1.0.1 --no-skill`。既存の互換版を維持する。
  - MyAssets は UPM の Git URL `https://github.com/kamahir0-lilja/MyAssets.git?path=/Packages/com.kamahir0.my-assets#v0.2.0` で導入する。既存の互換版やローカル依存は維持する。
- 必要時に Hub と通常の Editor を起動し（batchmode では未ログインの場合あり）、`unity status --project-path . --until-ready --timeout 180` で接続を待つ。同じ Editor で完了まで実行する。

## CLI 1.3 / Pipeline 1.0.1

以下の関数で対象と出力を固定する。引数は `--` の後に渡す。各段階で必要な行だけ実行する。

```sh
ma() { local op="$1"; shift; unity command --project-path . --format json "myassets_$op" "$@"; }
ma diagnose
ma cache_list -- --query "$name"
ma search -- --query "$name" --offset 0 --limit 25
ma search_status
ma download -- --id "$id"
ma status -- --id "$id"
ma abort -- --id "$id"
ma import -- --id "$id"
```

- `IsCompatible` が false なら MissingMembers を報告する。IsUserInfoReady を短時間待ち、IsUserLoggedIn が false ならキャッシュのみ利用し、必要なら Hub のログインを依頼する。
- search は State=in_progress の間だけ 2 秒間隔、最長 65 秒で照会する。SEARCH_BUSY では先行検索の結果を流用しない。IsSuccess、SearchText、StartIndex を確認し、Items から正の ProductId を特定する。曖昧なら選択を確認する。
- download 前に status で既存の処理を確認する。開始拒否・ErrorCode・中断・停止時は導入を止める。2〜5 秒間隔で最長 15 分、今回開始した取得のみ期限超過時に abort して状態を再確認する。
- 今回の取得成功には State=Completed、IsInProgress=false、IsPaused=false、エラーなし、IsCachedOnDisk=true、CachedPackagePath の実在と `unity assets inspect` 成功を要求する。Cached は既存ファイル。再読み込みで追跡が切れた場合は版と内容を再確認する。
- 導入も依頼された場合のみ、接続中なら import を使う。Success は要求の受付。展開先と `unity command console status` を確認する。閉じたプロジェクトでは `unity assets import "$path" --project-path .` が使える。
- 成否を問わず今回起動した Editor を通常終了し、専用プロセスと PID の終了を確認する。既存 Editor は維持する。
