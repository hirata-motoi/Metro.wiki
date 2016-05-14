# About PECO

## 管理画面の操作

### 記事詳細

| 項目 | 詳細 |
|:--|:--|
| 公開日 | 公開日を変更するとユーザ向け記事ページに反映される。 |
| 露出・特集 | 露出箇所を特集（features）という概念で管理する。チェックボックスをON/OFFすることでその露出箇所への表示を切り替える。 |
| 記事補足情報 | いわゆるメモ的なものを保存する。 |
| トピックの操作 | トピックはいわゆるタグ。紐付けることで個別トピックページ(例 /topic/3)に記事が表示される。 |

### 予約一覧・予約詳細

記事に関する情報変更を予約することができる。オペで予約を行ない、毎分実行されるcronで実行される。  
変更できる項目は以下。

* 記事ステータス
* 公開日時
* HOT
* feed

予約を管理するテーブル schedulesは以下。  

|カラム|型|詳細|
|:--|:--|:--|
|id|int|連番のID|
|execute_time|datetime|yyyy-mm-dd H:M:S 実行時刻を保持(unix timestampでないのはcakephpの仕様に合わせている)|
|type|varchar(64)|typeに従って実行する処理を分ける。現状articleのみが入る。ファイルにtypeと実行するfunctionのmappingを持つ|
|target_id|int|予約対象となるレコードのid。現状ではarticles.idがはいる。予約を検索するときに必要なのでカラムを作った|
|params|text|json形式で更新処理に必要なパラメータを保持。queueデータとソースの依存を切り離したいので、updateする対象key(文字列)とvalueだけを保持する。Model名とかmethod名などを含めるとソース変更時の影響が大きくなるため。|
|status|varchar(64)|ready:実行待ち  completed:完了  failed:失敗(たまたまDBの接続でエラーになった、というようなケースもあるので一定回数はリトライする。)|
|fail_count|int|defaultは0。実行に失敗したらincrementする。一定回数以上失敗した場合はリトライしないように制御するため。現状リトライ回数は3回|
|created_by|int|予約作成者のID(accounts.id)|
|disabled|tinyint(3)||
|created|datetime||
|modified|datetime||

#### 関連するファイル

|ファイル名|詳細|
|:--|:--|
|Controller/Ope/SchedulesController.php|予約管理画面|
|Model/Schedule.php|予約関連のビジネスロジック|
|Console/Command/ScheduleShell.php|予約実行ファイル。cronで実行する。|

### 広告主追加・編集

広告主名はユーザに表示される社名。提供社名は内部で管理するためのクライアント名。  
1つのクライアントでユーザに表示する社名を変えたいケースがあるかもしれないため。

### 参照禁止URLパターン

引用してはいけないサイトのURLパターンを正規表現で入力する。
ここで設定すると以下に反映される。

* 記事内画像パーツの画像URL
* 記事内引用パーツの引用の出典元URL
* 記事サムネイル画像URL

### 特集一覧・編集

特集の追加、編集ができる。特集グループで特集の種類を設定する。

* シンプルな記事露出箇所 
 * ランキングやオススメ、HOT
 * 記事をグルーピングするためのもので、追加後露出位置を実装する必要がある。
* カテゴリ
 * SP版でメインカテゴリを表現するためのもの。「カテゴリ」をONにすると、タブが追加される。順番は「優先度」順

### リダイレクタ管理

サイト外への遷移を厳密に記録するための機能。遷移先URLを登録するとIDが採番される。  
クリックURLをサイト内に導線として仕込んでおく。  
クリック時にログを残して遷移先にリダイレクトする。  
ログの回収はバッチで日時処理として行なうが、レポート機能はまだ組み込まれていない。（PECOでは実装済みなので後から機能追加予定）

## features周りの設計

featuresは記事の露出箇所を管理するための概念。  
|カラム|定義|備考|
|:--|:--|:--|
| id                  | int(10) unsigned    |連番|
| title               | varchar(1024)       |特集タイトル|
| short_title         | varchar(1024)       |特集副題(お役立ちタブ内の特集だけで使われている)|
| summary             | text                |内部向けの説明文|
| description         | text                |ユーザに表示されるリード文。特集ページ(ex /feature/1)で使われる|
| thumbnail           | int(10) unsigned    |サムネイルの画像ID。images.id|
| feature_group_flags | int(10) unsigned    |feature_group_flags.idの和。featuresのレコードをグルーピングするためのカラム|
| feature_group       | varchar(32)         |過去に使っていたカラムなのでdropする予定|
| priority            | int(10) unsigned    |表示時の優先度|
| status              | varchar(24)         |enabled/disabled|
| disabled            | tinyint(3) unsigned |論理削除フラグ|
| modified            | datetime            ||
| created             | datetime            ||

feature_articlesでfeatureとarticleのマッピングを表現する。

|カラム|定義|備考|
|:--|:--|:--|
| id         | bigint(20) unsigned |連番|
| feature_id | int(10) unsigned    |features.id|
| article_id | int(10) unsigned    |articles.id|
| priority   | int(10) unsigned    |表示時の優先度|
| score      | int(10) unsigned    |表示時の優先度(※ priorityとscoreで2段階の優先度設定を行う。priorityが同じだった場合にscoreで比較する)|
| disabled   | tinyint(3) unsigned |論理削除フラグ|
| modified   | datetime            ||
| created    | datetime            ||


### feature_group_flags

featuresをグルーピングするためのテーブル。  
feature_group_flags.idはbit値をとる。  
features.feature_group_flagsには、feature_group_flags.id の合計値が入る。  
初期値としては1(シンプルな露出箇所)、2(カテゴリ)の2種類だけ用意している。追加する際にはDBに直接レコード(次はid : 4)を追加する。

| id | 意味 |
|:--|:--|
| 1 | シンプルな露出箇所 |
| 2 | カテゴリ |

### feature_pickups

PC版トップページ、SP版トップページの上部に露出される記事を管理する。
feature_articlesにてarticleとfeatureのひも付けをしている。
feature_id 1に紐付いたarticleはPC版トップページ、SP版トップページに露出されるが、その中でもfeature_pickups.pickup_flags = 1のレコードはページ上部の枠に表示されるというロジック。

## topics周りの設計

いわゆるタグ機能。  一つの記事に複数のトピックをつけることができる。  
トピックは階層構造を持つことができる（経路列挙モデル）  
「名前」はユーザに表示されるトピック名、「識別子」は内部でトピックを一意に識別する文字列。  
ユーザに表示される名前は同じだが実体は違う（ex 識別子が「犬のしつけ」「猫のしつけ」で名前がどちらも「しつけ」とするケースに対応）

|カラム|定義|備考|
|:--|:--|:--|
| id              | int(10) unsigned    |連番|
| name            | varchar(128)        |ユーザに表示されるトピック名|
| identifier      | varchar(128)        |一意に識別するための文字列|
| detail          | text                |トピックリード文|
| path            | text                |経路列挙モデルのpath(ex .1.2.3. 3の親が2、2の親が1)|
| priority        | int(10) unsigned    |優先度|
| thumbnail       | int(10) unsigned    |表示時の優先度(※ priorityとscoreで2段階の優先度設定を行う。priorityが同じだった場合にscoreで比較する)|
| display_flags   | int(10) unsigned    |topic_display_flags.idの和。1:人気のトピックに露出する|
| created_by      | int(10) unsigned    |トピックを作成したユーザのusers.id。ユーザが自由にトピックを作ることができるようにする想定でカラムを用意している|
| disabled        | tinyint(3) unsigned |論理削除フラグ|
| modified        | datetime            ||
| created         | datetime            ||

### topic_display_flags

topic_display_flags.idにはbit値が入る。topics.display_flagsにはtopic_display_flags.idの合計がはいる。  
初期値は0と1のみ。レコード追加のインターフェイスは用意してないので、今後追加する時には手動でinsertする。

|id|意味|
|:--|:--|
|1|人気のトピックに表示|

### 階層構造

経路列挙モデルを使って階層構造を表現している。PECOではお役立ちカテゴリ内で階層構造になったトピックを表示している。  
階層構造の編集はエクセルでのアップロードで行う。階層構造を使う予定がない場合は関連する機能を削除する予定。


