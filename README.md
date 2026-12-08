# HAPPY CHIKITAM DAY

チキタムさんの誕生日メッセージを集める寄せ書きページです。

公開URL: https://chikitamura.github.io/happy-chikitam-day/

## ページについて

- メッセージを書いて、かたちと色を選ぶと、オーナメントになって3Dのツリーに飾られます。
- みんなのメッセージが同じ一本のツリーに並びます。ドラッグでツリーを回し、飾りをタップするとメッセージを読めます。
- ひとり20個まで飾れます。名前は16文字、メッセージは80文字まで。
- 自分が飾ったものは、飾りをタップして「この飾りを外す」で外せます。
- 3D表示には three.js r128（cdnjs から読み込み）を使っています。
- ファイルは `index.html` 1つだけで、GitHub Pages（main ブランチのルート）から配信しています。

## Firebase の構成

メッセージの保存には Firebase を使っています。

| 項目 | 内容 |
| --- | --- |
| プロジェクトID | `happy-chikitam-day`（Spark 無料プラン） |
| SDK | Firebase JS SDK 10.12.2（compat 版、gstatic から読み込み） |
| Authentication | 匿名ログイン。ページを開くと自動でログインします |
| Firestore | `(default)` データベース、ロケーション `asia-northeast1`、本番モード |
| コレクション | `ornaments`。ドキュメントIDは匿名ログインのユーザーID |

1つのドキュメントに、その人の名前と飾り（最大20個）がまとめて入っています。

```
ornaments/{uid}
  name:      string（16文字まで）
  items:     list（20個まで）
               { id, text, shape, color, at }
  updatedAt: number（ミリ秒）
```

接続情報は `index.html` の `FIREBASE_CONFIG` に書いてあります。この apiKey はウェブアプリ用の公開前提の値で、書き込みの制限はセキュリティルールで行っています。

### セキュリティルール

`firestore.rules` は、Firebase コンソールで公開しているルールの控えです。

- 誰でも読める
- 書き込み・削除は、ログインしている本人のドキュメント（`ornaments/{自分のuid}`）だけ
- 保存できるのは `name`・`items`・`updatedAt` の3項目だけで、名前は16文字まで、飾りは20個まで

ルールを変えるときは、Firebase コンソール → Firestore Database → ルール で編集して公開してください（このファイルを書き換えるだけでは反映されません）。

## いたずら書きの消し方

ページからは、他の人の飾りは消せません。管理者が Firebase コンソールから消します。

1. [Firebase コンソール](https://console.firebase.google.com/) で `happy-chikitam-day` プロジェクトを開く
2. 左メニューの **Firestore Database** →「データ」タブ
3. `ornaments` コレクションを開き、該当するドキュメントを探す（`name` と `items` の中身で見分けます）
4. ドキュメントの「︙」メニューから **ドキュメントを削除**

ドキュメントを削除すると、その人が飾ったものがすべて消えます。一部の飾りだけを消したいときは、`items` の中から該当する要素だけを削除してください。ページを開いている人の画面にも、すぐに反映されます。
