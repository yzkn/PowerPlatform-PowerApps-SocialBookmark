# PowerPlatform-PowerApps-SocialBookmark

Power Apps で実装したソーシャルブックマークアプリ

Web ページの URL にコメントとタグを付けて登録し、サムネイル付きの一覧から探すアプリです。ソリューション名は `Nishijima` です。

| 一覧 | 詳細 | 登録 |
| --- | --- | --- |
| ![サムネイルとタグを表示する一覧](Images/list.png) | ![ブックマークの詳細](Images/detail.png) | ![URL の検査](Images/edit.png) |

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Nishijima_1_1_0_0.zip](Solutions/Nishijima_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Solutions/Nishijima_1_0_0_0.zip](Solutions/Nishijima_1_0_0_0.zip) | 以前のバージョン |

ソリューションには、次のものが含まれます。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| アプリ | `Bookmark` | ブックマークの一覧表示、検索、登録、編集、削除 |
| アプリ | `Tag` | タグの登録、編集、削除 |
| テーブル | `Bookmark` | URL (`URI`)、コメント (`Comment`)、サムネイル (`Thumbnail`) |
| テーブル | `Tag` | タグの名前 (`Name`) と、タグを付けるブックマーク (`Bookmark`) |
| クラウドフロー | `GetThumbnail` | ブックマークの URL からサムネイルを作成する |
| 接続参照 | `Nishijima Dataverse` | フローが使用する Microsoft Dataverse の接続 |

`Tag` の 1 行は、1 つのブックマークに付けた 1 つのタグを表します。ブックマークに複数のタグを付けるには、タグの数だけ行を登録します。

## 導入

フロー `GetThumbnail` は HTTP コネクタを使用するため、Power Automate の Premium ライセンスが必要です。

1. [Solutions/Nishijima_1_1_0_0.zip](Solutions/Nishijima_1_1_0_0.zip) をインポートし、Microsoft Dataverse の接続を選択します。
2. すべてのカスタマイズを公開します。
3. フロー `GetThumbnail` がオンになっていることを確認します。
4. アプリの利用者に、アプリ `Bookmark` と `Tag` を共有し、テーブル `Bookmark` と `Tag` の行を参照、作成、更新、削除できるセキュリティロールを割り当てます。

以前のバージョンから更新する場合も、同じ手順でインポートします。登録済みのデータは残ります。

## 外部サービスへの送信

サムネイルの作成には、外部のサービス [image.thum.io](https://www.thum.io/) を使用します。ブックマークを登録したときと URL を変更したときに、フローがその URL を送信します。**社内のサイトや、共有用の鍵を含む URL など、非公開の URL は登録しないでください。** 送信したくない場合は、フロー `GetThumbnail` をオフにします。アプリは、サムネイルなしで使用できます。

## 仕様

### アプリ Bookmark

- 一覧の並べ替えの項目は、作成日、コメント、URL から選択します。最初は、作成日の新しい順に表示します。
- コメントと URL を検索できます。タグでも絞り込めます。タグで絞り込む対象は、そのタグの行のうち 2,000 行までです。
- `Tag` で追加したタグは、[更新] を選択すると絞り込みの選択肢に表示されます。
- URL は、`http://` または `https://` で始まる 100 文字までの文字列です。登録済みの URL を入力した場合は、保存する前に確認します。
- 新しく登録したときと URL を変更したときは、保存の後に詳細画面を表示し、サムネイルが届くまで最大 30 秒ほど自動で更新します。

### アプリ Tag

- 同じブックマークに同じ名前のタグがある場合は、保存する前に確認します。

どちらのアプリでも、削除する前に確認のメッセージを表示します。ブックマークを削除しても、そのブックマークに付けたタグの行は残り、`Bookmark` の列が空になります。

### フロー GetThumbnail

- `Bookmark` の行が追加されたとき、または `URI` が変更されたときに起動します。
- サムネイルを取得できない場合は、`Thumbnail` を空にします。
- ページが存在しない場合やサインインが必要な場合は、そのときに表示された画面がサムネイルになります。

---

Copyright (c) 2021 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
