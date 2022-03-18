>作者ページより解説

大まかに下記の流れで作成
全体設計する(今ここ)
herokuにデプロイ
Vuetifyでクライアントページを作る
Server Middlewareでsqliteサーバーをつくる
MiddlewareでvuexストアにDBの内容を読み込む

全体設計する
全体設計としては以下の４つをとりあえずやる。
やりたいことをまとめる
DBテーブル定義する
モジュール構成を決める
構成の枠だけつくる
やりたいことをまとめる
まずは最低限できるようにしたいことと、その実現方法をまとめる。

基本のモチベーションは「Excelの共有ファイルめんどい」「Excelファイルがいっぱいあってどこに何があるかわからん」「あとから見て決まったことが探せない」あたり。

もうちょっと具体的にできるようにしたいことと、実現方法をまとめると
すぐ新しい議事を追加できる -> top pageから議事を追加できる
議事のグループが設定できて、フィルタリングできる -> タグがつけられる
いつの議事かわかる -> 日付がつけられる
誰と議論したかわかる -> 参加者の名前が入れられる
誰が責任者かわかる -> 責任部門が入れられる
検索できる -> 一覧ページで検索できるようにする

DBテーブルを定義する
上で決めたやりたいことに基づいてテーブル設計する。

議事項目のテーブル
一件一葉で参加者の名前とタグは複数指定できる。
id	type	department	names	tags	content	created	updated
0	A.I.	Dev.	Haskell Curry	API	XXXXX	20201214	20201214
1	A.I.	Q.A.	Brendan Eich, Haskell Curry	API, GUI	YYYYY	20201214	20201214

議事のタイプ、部門、名前、タグは「属性」としてそれぞれのマスタテーブルから選ぶようにする。

名前マスタのテーブル
id	name
0	Haskell Curry
1	Brendan Eich

議事タイプマスタのテーブル
id	type
0	Decision
1	A.I.

部門マスタのテーブル
id	department
0	Dev.
1	Q.A.

タグマスタのテーブル
id	tag
0	GUI
1	API
2	Docker

決めておくこととして
議事のテーブルには「属性」はidではなくJSON形式で保存する
とする。idで管理するとタグなどがマスタから消されたり、番号が入れ替わったりしたときに昔に議事のタグも変わっちゃうのはなんか違うな...とおもったから


モジュール構成
全体のモジュール構成は
sqliteサーバーをたてる
sqliteサーバーはNuxt.jsのServer  Middleware機能を使う
クライアントページはVuexストアにあるデータの内容を表示する
DBの内容はページ遷移時にMidleware機能を使ってvuexストアにロードする
といった感じ。図にすると




ここでちょっと紛らわしいのはNuxt.jsのSeverMiddlewareとMiddleware。
名前は似てるけどぜんぜん違う機能。

ServerMiddlewareは自分自身がサーバーになるための仕組み。
Node.jsが動くサーバーを作れる。
今回はsqliteが動かせるDBサーバーのために使う。

Middlewareはいろんなページで共通で行いたい機能のための仕組み。
サーバー側でもクライアント側でも動く。ページに遷移したときに共通して行いたい動作を記述できる。
今回は「sqliteからVuexにデータを読み込む」ことを各ページのロード前に共通で行うために使う。

構成の枠だけつくる
構成が出来たので、枠組みだけ作る。

Nuxt.jsプロジェクト作成
sqliteインストール
ServerMiddlewareをexpress作成
という流れで作る。

Nuxt.jsプロジェクト作成

npx create-nuxt-app simple-minutes


axiosとvuetifyを選ぶ


sqliteインストール

npm install sqlite3 --save


ServerMiddleware作成

Nuxt.jsのサーバミドルウェア機能を使うとクライントページと同じURLでNode.jsバックエンドサーバーを建てられる。

/api/ディレクトリ以下にindex.jsをおいて、nuxt.config.jsonのserverMiddlewareプロパティに追加してあげると利用できる。

まず/apiディレクトリを作成してNode.jsサーバーとして動かしたい内容をindex.jsに書く
今回はexpressを使って実装する。
とりあえず{test: "testData"}というオブジェクトが取得できるAPIを作成する。

/api/index.js
const express = require('express')
const app = express()

app.use(express.json())
app.use(express.urlencoded({extended: true}))

app.get('/api/get', (req, res) => {
    res.send({test: "testData"})
})

export default app


app.get('/api/get',
expressでxxx/api/getのアドレスでAPIを作成する
xxxの部分はサーバーのURLになる。
PS > npm run dev
で動かしていれば多分 http://localhost:3000/api/get になる。
下記のnuxt.config.jsonを設定してブラウザでこのURLを開けば
{"test":"testData"}
が取得できる様になる。


nuxt.config.jsonファイルを編集してサーバーミドルウェアを登録する。

nuxt.config.json
 serverMiddleware:['~~/api' ],
~~ はルートディレクトリを表す
index.jsにサーバー処理が記述してあることは省略可能だけど、しっかり書くなら配列の中身をオブジェクトにして下記のようにpathプロパティとhandlerプロパティを書く
{ path: '~~/api', handler: '~~/api/index.js' },

これでnpm run devしてhttp://localhost:3000/api/getにアクセスすればダミーのデータが取得できるはず。

クライアントサイドはnpx create-nuxt-appした時点でできているので、クライアントとサーバーのとりあえずの枠組みはできた。

次回はこれをherokuにデプロイする。
