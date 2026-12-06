# Lilja My Assets

Unity Editor 内部の Asset Store 管理機能（My Assets）を C# および Unity CLI（`com.unity.pipeline`）から扱うためのエディター拡張パッケージです。
購入済みアセットの検索、ローカルキャッシュ（`.unitypackage`）の走査、ダウンロード開始・進捗確認・中断、プロジェクトへの非対話インポートを提供します。

## 特徴とアセンブリ構成

`com.unity.pipeline` が無いプロジェクトでも C# API としてそのまま利用できるよう、パッケージ内部を以下のアセンブリに分離しています。

- **`Lilja.MyAssets.Editor`（Core 層・`com.unity.pipeline` 非依存）**
  - 標準の `UnityEditor` モジュールのみに依存。
  - `ServicesContainer` 上の内部 Asset Store サービス（`IAssetStoreClient`, `IAssetStoreDownloadManager`, `IAssetStorePackageInstaller`, `IAssetStoreCache`, `IUnityConnectProxy` 等）をリフレクションプローブ経由で安全に解決。
  - C# API（`MyAssetsClient`）および確認用メニュー（`Lilja/MyAssets/...`）を提供。
- **`Lilja.MyAssets.Pipeline.Editor`（Pipeline CLI 層・任意連携）**
  - `versionDefines` により、プロジェクトに `com.unity.pipeline` が導入されている場合のみ有効化（`LILJA_DEPENDENCY_PIPELINE_PRESENT`）。
  - `[CliCommand]` 属性で `unity command` から呼び出せるカスタムコマンド群を自動登録。
- **`Lilja.MyAssets.Setup.Editor`（Setup 層）**
  - `com.unity.pipeline` 未導入時に `Lilja/Dependencies/MyAssets/Install Unity Pipeline` メニューを提供。

## 導入

Unity 6000.0 以上を対象とします。Package Manager の **Add package from disk** から `Packages/com.kamahir0.my-assets/package.json` を選択するか、Git URL で導入します。

```text
https://github.com/kamahir0-lilja/MyAssets.git?path=/Packages/com.kamahir0.my-assets#v0.2.0
```

Unity CLI からカスタムコマンド（`unity command myassets_*`）を利用する場合は、対象プロジェクトに `com.unity.pipeline` を導入してください。

```sh
unity pipeline install --project-path /path/to/MyProject --version 1.0.1 --no-skill
```

## C# からの使用例（Core 層）

```csharp
using System.Threading;
using System.Threading.Tasks;
using Lilja.MyAssets.Editor;
using UnityEngine;

public static class MyAssetsExample
{
    public static async Task InspectAndImportAsync(CancellationToken ct)
    {
        // 1. 内部 API 解決状況とログイン状態・キャッシュパスの診断
        var diag = MyAssetsClient.Diagnose();
        Debug.Log($"Compatible={diag.IsCompatible}, LoggedIn={diag.IsUserLoggedIn}, Cache={diag.CacheDirectory}");

        // 2. オフラインでも動作するローカルキャッシュ済み .unitypackage の検索
        var cached = MyAssetsClient.ListCachedPackages("fantasy");
        foreach (var item in cached)
        {
            Debug.Log($"{item.ProductId}: {item.Title} ({item.PackagePath})");
        }

        // 3. 購入済み My Assets の検索（要ログイン）
        var searchResult = await MyAssetsClient.SearchPurchasesAsync(
            new MyAssetsQuery(searchText: "fantasy", startIndex: 0, limit: 20), ct);
        if (searchResult.IsSuccess)
        {
            foreach (var asset in searchResult.Items)
            {
                Debug.Log($"{asset.ProductId}: {asset.DisplayName} (Downloaded={asset.IsDownloaded})");
            }
        }

        // 4. 検索結果を確認し、選んだ製品だけを取得する
        if (!searchResult.IsSuccess || searchResult.Items.Count != 1) return;
        var product = searchResult.Items[0];
        if (product.IsDownloaded) return;
        var status = MyAssetsClient.StartDownload(product.ProductId);
        var deadline = System.DateTime.UtcNow.AddMinutes(15);
        while (status.IsInProgress && System.DateTime.UtcNow < deadline)
        {
            await Task.Delay(2000, ct);
            status = MyAssetsClient.GetDownloadStatus(product.ProductId);
        }
        Debug.Log($"{status.State}: {status.ErrorMessage}");
    }
}
```

## Unity CLI 1.3 / Pipeline 1.0.1

同じ Editor に接続し、対象プロジェクトのルートで実行します。以下は各操作の例です。製品 ID は検索結果から選び、進捗確認と中断は必要な場合だけ実行します。

```sh
unity command --project-path . --query myassets
unity command --project-path . --json myassets_diagnose
unity command --project-path . --json myassets_cache_list -- --query "fantasy"
unity command --project-path . --json myassets_search -- --query "fantasy" --offset 0 --limit 25
unity command --project-path . --json myassets_search_status
unity command --project-path . --json myassets_download -- --id 123456
unity command --project-path . --json myassets_status -- --id 123456
unity command --project-path . --json myassets_abort -- --id 123456
unity command --project-path . --json myassets_import -- --id 123456
unity command --project-path . --json myassets_import -- --path "/path/to/package.unitypackage"
```

- Hub にログインして Editor を起動し、IsCompatible と IsUserLoggedIn を確認します。未ログイン時もキャッシュを照会できます。
- 検索中は State=in_progress。約2秒ごとに status を照会し、IsSuccess と Items を確認します。CLI の検索期限は60秒、重複要求は SEARCH_BUSY です。
- Cached は既存ファイル、Pending は取得の確定待ちです。今回の成功は Completed、IsCachedOnDisk、実ファイル、エラーなし、進行・一時停止なしを確認してください。ドメインリロードで履歴は消えます。更新前の版が残る場合があります。
- 取得の監視は最長15分を目安にし、期限切れ時は自分で開始した操作だけを中断します。C# の監視をキャンセルするだけでは転送は止まりません。
- `unity assets inspect` で内容を確認します。import の Success は呼び出し受付を表します。展開先と Console も確認してください。閉じたプロジェクトへの単独導入は `unity assets import file.unitypackage --project-path .` を使えます。

## AI Agent 用 Skill

別の PC では Git を用意し、次のコマンドでパッケージと同じ版のスキルを取得します。

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/kamahir0-lilja/MyAssets.git
```

[skills/unity-my-assets](skills/unity-my-assets/SKILL.md) フォルダーを使用するエージェントのスキルディレクトリにコピーします。Codex では `~/.codex/skills/unity-my-assets/SKILL.md`、Gemini では `~/.gemini/config/skills/unity-my-assets/SKILL.md` となる配置です。エージェントを再起動し、対象 PC の Unity Hub に購入時のアカウントでログインしてください。

## 開発と検証

リポジトリ自体が開発用 Unity プロジェクトです。配布物は `Packages/com.kamahir0.my-assets/`。

```sh
python3 scripts/validate.py
mkdir -p artifacts
# macOS。別の環境では UNITY_EDITOR に該当バージョンの実行ファイルを指定
UNITY_EDITOR="/Applications/Unity/Hub/Editor/6000.6.12f1/Unity.app/Contents/MacOS/Unity"
python3 scripts/run_unity.py --timeout 480 -- "$UNITY_EDITOR" -batchmode -nographics \
  -projectPath "$PWD" -runTests -testPlatform EditMode \
  -testResults "$PWD/artifacts/editmode.xml" -logFile "$PWD/artifacts/editmode-editor.log"
python3 scripts/check_results.py artifacts/editmode.xml
```

## ライセンス

[MIT](LICENSE)
