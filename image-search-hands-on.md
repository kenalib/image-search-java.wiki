# Image Search ハンズオンセミナー (プラン)

## Step 1. インスタンス作成

* お使いのアカウントについて Image Search 利用の認証を取得します。
* 検索モードを決定します。ここでは以下「商品検索モード」を使用します。
  - 商品検索モード: 典型的な利用例はE-Commerce、入力した写真と同じ商品の画像を検索できます。
  - 一般検索モード: 典型的な利用例は写真共有サイト、入力した写真の題材と似た写真を検索できます。
* Image Search 管理画面に入ります https://imagesearch.console.aliyun.com/outline
* 左メニューから商品検索モードを選択して、「Create Instance」ボタンを押します。
* Region が Singapore であることを確認、インスタンス名を入力して、購入します。

## Step 2. データ準備

* OSS管理画面に入ります https://oss.console.aliyun.com/
* Image Search のインスタンスと同じリージョンに OSS Bucket を `公開読み取り` で作成
* 基本設定の静的ページの `編集` を押し、 `デフォルトのホームページ` に `index.html` を設定
* 以下の作業は管理画面からも可能ですが、OSS Browser の利用をお勧めします。
  - https://github.com/aliyun/oss-browser
* 適宜フォルダを作成し、検索対象の画像をアップロードします。
* 以下、Bucket名: `image-search-demo2` フォルダ名: `image_search_pictures` とします。
* この時点で、ブラウザから以下のアドレス(例)で画像が表示される点を確認。
  - http://image-search-demo2.oss-ap-southeast-1.aliyuncs.com/image_search_pictures/shoes01.jpg
* `increment.meta` というJSON形式のメタデータファイルを作成し、同じフォルダにアップロードします。
  - operator: 追加時は `ADD` または、削除時は `DELETE`
  - item_id: 商品IDなど一意の値
  - cat_id: 下記の票を参照、一般検索モードの場合は `88888888`
  - cust_content: 検索結果と同時に返すカスタム情報 (商品検索であれば商品説明文など)
  - pic_list: インポートする画像のファイル名のリスト
* その具体例は下記を参照してください。
  - https://github.com/kenalib/image-search-java/tree/master/src/main/resources/image_search_pictures
  - 1: Dresses, 3: Bags, 4: Shoes 各５枚の例です。
* カテゴリーID 一覧

| Category ID | Description |
| ----- | ----- |
| 0 | Tops |
| 1 | Dresses |
| 2 | Bottoms |
| 3 | Bags |
| 4 | Shoes |
| 5 | Accessories |
| 6 | Snacks |
| 7 | Makeup |
| 8 | Bottle drinks |
| 9 | Furniture |
| 20 | Toys |
| 21 | Underwears |
| 22 | Digital devices |
| 88888888 | Others |

## Step 3. RAM ロールの設定

### 1. Policy 作成

* RAM コンソールにログイン https://ram.console.aliyun.com/
* 左メニューから `Policies` を選択、`Create Authorization Policy` をクリック
* `Blank Template` を選択
* Authorization Policy Name: `ImageSearchAccessOSSReadBucketOnly` を入力
* Policy Content に以下の要領で入力
  - Bucket名: `image-search-demo2` フォルダ名: `image_search_pictures` の場合の例

```
{
  "Version": "1",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "oss:GetObject"
      ],
      "Resource": [
        "acs:oss:*:*:image-search-demo2/image_search_pictures/*"
      ]
    }
  ]
}
```

### 2. Role 作成

* 左メニューから `Roles` を選択、`Create Role` をクリック
* `Service Role` `ImageSearch Service` を順に選択
* Role Name: `ImageSearchOSSAccessRole` を入力し作成
* ロール作成後、一覧画面からロール名をクリックして詳細画面へ
* 後に利用するので、表示された Arn をコピーしておく
  - 例: `acs:ram::1234567890123456:role/imagesearchossaccessrole`
* 左メニューから `Authorization Policy` を選択
* `Edit Authorization Policy` をクリック
* 上で作成した `ImageSearchAccessOSSReadBucketOnly` を選択


## Step 4. 画像データのインポート

* Image Search 管理画面に入ります https://imagesearch.console.aliyun.com/outline
* 左メニューから商品検索モードをクリック、`More` `OSS Import` を選択
  - ARN: 上でコピーしたデータをペースト
  - Bucket Name: `image-search-demo2`
  - Path: `/image_search_pictures`
* `Import` をクリック、上の具体例では15ファイルと少ないので、1分以内に完了します。

## Step 5. デモアプリの実行

* Ubuntu 16.04 64bit の仮想マシンでの例として、以下のコマンドを実行します。

### 1. 必要なコマンドのインストール

* git, mvn, npm, go, ossutil をインストール

```
apt-get update
apt install -y git
apt install -y default-jdk
apt install -y maven
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
apt-get install -y nodejs
npm install -g npm
apt install golang-go
export GOPATH=~/go
export PATH=$PATH:~/go/bin
go get github.com/aliyun/ossutil
```

### 2. Java Web API の起動

```
export REGION_ID=ap-southeast-1
export ACCESS_KEY_ID=XXXXXXXXXXXXXXXX
export ACCESS_KEY_SECRET=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
export INSTANCE_NAME=your_instance_name
export CORS_URL=http://image-search-demo2.oss-ap-southeast-1.aliyuncs.com

git clone https://github.com/kenalib/image-search-java.git
cd image-search-java
mvn package
mvn tomcat7:run -Dmaven.tomcat.port=80
```

* `INFO: Starting ProtocolHandler ["http-bio-80"]` と表示されたら起動成功です。
* ブラウザから `http://IP_ADDRESS/image-search-webapp/check.html` を開きます。
* フォームから任意の画像ファイルをアップロードすると、JSON が返されることを確認します。

### 2. クライアントの OSS への設置

* JavaScript (React) の UI コードを OSS へコピーします

```
git clone https://github.com/kenalib/image-search-react.git
cd image-search-react
```

* `src/Constants.js` の `api_url` のIPアドレスを修正します。
  - (例) `sed -i 's/47.74.213.82/IP_ADDRESS/g' src/Constants.js`

```
npm install
npm run build
ossutil config
Please enter language: (何も入力せずに改行)
Please enter endpoint: oss-ap-northeast-1.aliyuncs.com
Please enter accessKeyID: XXXXXXXXXXXXXXXX
Please enter accessKeySecret: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Please enter stsToken: (何も入力せずに改行)
ossutil ls oss://image-search-demo2
ossutil cp build oss://image-search-demo2 -r
```

* http://image-search-demo2.oss-ap-southeast-1.aliyuncs.com/ で見れるようになります。

## 参照

* インスタンス作成 https://www.alibabacloud.com/help/doc-detail/66569.htm
* OSS データインポート https://www.alibabacloud.com/help/doc-detail/66580.htm
* OSS Bucket 作成 https://jp.alibabacloud.com/help/doc-detail/31885.htm
* Category ID 一覧 https://www.alibabacloud.com/help/doc-detail/66623.htm
* Java Web API https://github.com/kenalib/image-search-java
* React client https://github.com/kenalib/image-search-react
