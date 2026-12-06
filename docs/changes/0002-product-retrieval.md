# 製品取得と CLI 更新
Status: Adopted
Approval mode: Agent-autonomous within user-requested implementation

購入済み製品を検索し、未取得時に取得する。既存ファイルがある更新では開始直後の myassets_status を成功と扱わない。中断と失敗では旧版を自動導入しない。
仕様レビューでは共有イベントの競合、終了後に操作が消える場合、タイムアウト後の購読解除を確認対象とした。CLI の単一検索枠を維持し、進行中の上書きを拒否する。
[契約と受け入れ条件](../specs/my-assets.md) MA-SEARCH-003 / MA-DL-003。
