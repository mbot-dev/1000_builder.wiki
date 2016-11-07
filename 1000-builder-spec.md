#### 特定非営利活動法人 日本医療ネットワーク協会 2016-10-23


## 千年ビルダー（仮称）仕様書


### 千年ビルダーとは

電子カルテなどの医療情報システムに簡単なAPIを提供し、千年カルテが必要とするMML4.0形式のデータを生成するAPIサーバー。  

### API を使用するメリット

 * MMLを直接サポートする場合に比べ、開発の時間を大幅に短縮できる。
 * 千年カルテに固有なデータ設定が隠蔽されているため、医療情報自体に集中できる。
 * MML/openEHR の理解に役立つ（APIはMMLのXMLスキーマから導出されたものである）。

### API の特長

 * 医療情報システムの種類（業務の種類やプログラムの実装言語）に依存しない。
 * 病院の規模を問わず、大病院からクリニックまでカバーできる。
 * 安全に運用できる。


### API の概要

 * APIのスタイルとしてはREST、データ形式としてはJSONを使用。
 * APIは情報の種類に応じて17種類が定義されている。
 * APIは保護されており、コールするにはアクセス・トークンの取得が必要である。


### コンテンツ

1. [API 使用ガイド](https://github.com/mbot-dev/1000_builder/wiki/usage-guide)
2. [API 一覧](https://github.com/mbot-dev/1000_builder/wiki/api-list)
3. [アクセス・トークン](https://github.com/mbot-dev/1000_builder/wiki/token)
4. [開発の手順](https://github.com/mbot-dev/1000_builder/wiki/development-guide)
5. サンプルコード
 - [共通操作（アクセス・トークン取得、コンポジションPOST）](https://github.com/mbot-dev/1000_builder/wiki/sample-00-common)
 - [患者情報](https://github.com/mbot-dev/1000_builder/wiki/sample-01-patientInfo)
 - [健康保険情報](https://github.com/mbot-dev/1000_builder/wiki/sample-02-healthinsurance)
 - [診断履歴](https://github.com/mbot-dev/1000_builder/wiki/sample-03-registeredDiagnosis)
 - [生活習慣](https://github.com/mbot-dev/1000_builder/wiki/sample-04-lifestyle)
 - [基礎的診療情報](https://github.com/mbot-dev/1000_builder/wiki/sample-05-baseClinic)
 - [初診時特有情報](https://github.com/mbot-dev/1000_builder/wiki/sample-06-firstClinic)
 - 経過記録
 - [手術記録](https://github.com/mbot-dev/1000_builder/wiki/sample-08-surgery)
 - [臨床サマリー](https://github.com/mbot-dev/1000_builder/wiki/sample-09-summary)
 - [検歴情報](https://github.com/mbot-dev/1000_builder/wiki/sample-10-test)
 - [報告書](https://github.com/mbot-dev/1000_builder/wiki/sample-11-report)
 - 紹介状
 - [バイタルサイン](https://github.com/mbot-dev/1000_builder/wiki/sample-13-vitalsign)
 - 体温表
 - [処方箋](https://github.com/mbot-dev/1000_builder/wiki/sample-15-prescription)
 - [注射記録](https://github.com/mbot-dev/1000_builder/wiki/sample-16-injection)
 - 透析記録
6. [データ形式一覧](https://github.com/mbot-dev/1000_builder/wiki/data-format)
7. [注意を要する属性設定](https://github.com/mbot-dev/1000_builder/wiki/attribute-setting)
8. [MML テーブル一覧](https://github.com/mbot-dev/1000_builder/wiki/mml-table)


### 1. API 使用ガイド

例として処方データを千年カルテに送信する場合を説明する。処方箋が発行される状況では次のような情報が存在する。

 * 対象患者、医師、処方箋、カルテ（確定日時）

このデータを次の手順で送信する。

 1. 対象患者や医師をJSON形式のデータで表す。（JSONの構造はAPIで定義されている）
 2. アクセス権を設定する。
 3. これらを後述のコンポジション（情報のコンテナ）にセットする。
 4. アクセス・トークンを取得する。（仕様は後述）
 5. コンポジションをAPIのエンドポイントにPOSTする。

以下、JavaScriptによるサンプルコードを示す。また氏名は[なんちゃって個人情報](http://kazina.com/dummy/)を使用している。

#### 1-1. 対象となる情報をJSONで表す
```JavaScript

// 対象患者
var simplePatient = {
    id: '0516',                                        // 患者ID（病院で発番されているID）
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // 病院のID（プロジェクトから指定される）
    kanjiName: '宮田 奈々',                             // 漢字の氏名
    kanaName: 'ミヤタ ナナ',                             // カナの氏名
    gender: 'female',                                  // 性別 (女:female 男:male その他:other 不明:unknown)
    dateOfBirth: '1994-11-26'                          // 生年月日 YYYY-MM-DD 形式
};

// 医師
var simpleCreator = {
    id: '201605',                                      // 医師のID（病院で発番されているID）
    kanjiName: '青山 慶二',                             // 漢字の医師名
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // 病院のID（プロジェクトから指定される）
    facilityName: 'シルク内科',                          // 病院名
    facilityZipCode: '231-0023',                       // 病院郵便番号
    facilityAddress: '横浜市中区山下町1番地 8-9-01',      // 病院住所
    facilityPhone: '045-571-6572'                      // 病院電話番号
};

// 処方箋
var simplePrescription = {
    medication: [{                                     // 処方の配列
        medicine: 'マーズレン S 顆粒',                   // 処方薬名称
        medicineCode: '612320261',                     // 処方薬のコード
        medicineCodeSystem: 'YJ',                      // コード体系
        dose: 1,                                       // １回あたりの用量
        doseUnit: 'g',                                 // 単位
        frequencyPerDay: 2,                            // 1日の内服回 数総量のみが記載される外用剤などの場合には省略可（オプション）
        startDate: '2016-11-01',                       // 服薬開始日 YYYY-MM-DD（オプション）
        duration: 'P30D',                              // 日数 P数値D で記述する（オプション）
        instruction: '内服2回 朝夜食後に'                 // 用法（オプション）
    }]                            
};
```

#### 1-2. アクセス権設定
 * アクセス権とは、千年カルテに送信されたデータの、参照、修正、削除、権限のことである。
 * 権限は、患者、診察した病院、診療歴のある病院（患者が受診したことのある病院）について設定する。

```JavaScript
var simpleRight = {
    patient: 'read',                                    // 患者は参照できる
    creator: 'all',                                     // 診察した病院は全ての権限を有する
    experience: 'read'                                  // 診療歴のある病院は参照できる
};
```

#### 1-3. コンポジションにセットする
 * コンポジションは情報のコンテナの役目を担うもので、MML/openEHRのトップ構造である。

```JavaScript
var simpleComposition = {                               // POSTする際のコンテナ
    context: {                                          // context: 処方箋が発行された時の文脈情報
        uuid: '570818C7-E921-469E-802C-3EE03DDD3EAB',   // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: '2016-11-01T13:33:50',             // カルテの確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simplePrescription]                       // content: 処方せんで臨床データを表す
};
```
* コンポジションは、文脈情報（context）と臨床データ（content）からなる。
* 文脈（context)には対象患者と責任医師をセットする。
* また次の情報が必要である。
 - コンポジションを一意に識別するための uuid
 - 対象患者のカルテが確定された日時 confirmDate
* 臨床データ（content)には処方箋をセットする。


#### 1-4. アクセス・トークンを取得する
 * APIは保護されており、有効なアクセス・トークンを持つリクエストのみが通過できる。
 * プロジェクトから支給された資格情報（Consumer KeyとSecret key）でHTTP Basic認証を受ける。
 * その時、ボディに grant_type=client_credentials をBase64でエンコードした値をセットしてリクエストする。
 * 認証に成功するとアクセス・トークンが発行される。
 * これを保存し、次のPOSTで使用する。


#### 1-5. POST
 * HTTPクライアントは非同期対応のものを使用する。
 * 取得したアクセス・トークンをHTTPヘッダーにセットする。
 * コンポジションをAPIが規定するエンドポイントにPOSTする。
 * アクセス・トークンは有効期間が設定されている。そのため、
  - 有効期間が切れるまでは同じトークンを使用できる。
  - トークンが失効した場合は再度取得してPOSTする。
  - トークンの失効は、POSTが失敗した時のHTTP Statusコードで判定する。


4と5のサンプルコード  
```JavaScript
// Access Tokenを保存しておくグローバル変数
var accessToken = null;


// Access Tokenが失効するとPOSTに失敗する。
// 再取得後にPOSTするためにコンポジヨンを保存しておくキュー（配列等）
var queue = [];


//------------------------------------------------------------------
// アクセス・トークンを取得する
// 取得後 グローバル変数accessTokenに保存する
// キューに残っているsimpleCompositionをPOSTする
//------------------------------------------------------------------
var getAccessToken = function () {

    // JavaScriptのHTTPアクセスオブジェクト
    var xhr = new XMLHttpRequest();

    // プロジェクトから支給された consumer key（デモ用）
    var consumerKey = '2a1ecdd5-a1ec-4226-aaac-e42b8d602c1e';

    // プロジェクトから支給された secret（デモ用）
    var secret = '5dbe45c15f68209ff401e1e218639c25e86067bb7d11438d9ca343681b1cc141';

    // 上記二つをコロンで連結し Base64 でエンコードする
    var base64 = btoa(consumerKey + ':'　+　secret);

    // ポスト先は /mml1/api/v1/oauth2/token
    xhr.open('POST', '/mml/api/v1/oauth2/token', true);

    // HTTP Basic認証用のHeaderをセットする
    // 'Basic' + 半角スペース + base64 で連結する
    xhr.setRequestHeader('Authorization', 'Basic ' + base64);

    // ポストデータ(下記)の Content type を application/x-www-form-urlencodedにする
    xhr.setRequestHeader('Content-type', 'application/x-www-form-urlencoded;charset=utf-8');

    // ポストするデータは grant_type=client_credentials で URL エンコードする
    var postString = encodeURI('grant_type=client_credentials');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {

        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status === 200 ) {
                // HTTP Status が 200 => 正常取得できた場合
                // 戻り値は下記のJSONテキスト（xhr.responseTextの内容）
                // {
                //    token_type: 'bearer',
                //    access_token: token, （発行されたAccess Token）
                //    expires_in: 有効期間秒
                //  };
                // レスポンステキストをパースしてJSONに変換する
                var parsed = JSON.parse(xhr.responseText);

                // token_type が 'bearer' であることを確認する
                if (parsed.token_type === 'bearer') {

                    // accessTokenへ保存する
                    accessToken = parsed.access_token;

                    // queueに残っているsimpleCompositionをPOSTする
                    while (queue.length > 0) {
                        var simple = queue.shift(); // 先頭から取り出す
                        post(simple);
                    }
                } else {
                    // アラートする
                    var e = new Error('Unexpected server response');
                    alert(e);
                }
            } else {
                // status !== 200、Access Tokenが取得できない原因
                // consumerKey または secretの誤り
                // Authorization ヘッダーの誤り
                // Content-typeの誤り
                // POSTデータとして grant_type=client_credentials がセットされていない
                // 戻り値 {error: invalid_request(400) | invalid_client(401)}
                var err = JSON.parse(xhr.responseText);
                alert(new Error(err.error + ' ' + xhr.status));
            }
        }
    }
    xhr.send(postString);
};

//--------------------------------------------------------------------------
// accessTokenをヘッダーにセットし、simpleCompositionをポストする
// accessTokenが失効していたらsimpleCompositionをキューへ保存し、トークンを再取得する
// url: APIのエンドポイント　例）処方の場合 /mml/api/v1/prescription
//--------------------------------------------------------------------------
var post = function (url, simpleComposition) {

    var xhr = new XMLHttpRequest();

    // ポスト先はAPI一覧を参照　
    xhr.open('POST', url, true);

    // Authorizationヘッダーに Access Token をセットする
    // 'Bearer' + 半角スペース + AccessToken で連結する
    xhr.setRequestHeader('Authorization', 'Bearer' + ' ' + accessToken);

    // contentTypeは application/json
    xhr.setRequestHeader('Content-type', 'application/json');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {

        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status > 199 && xhr.status < 300) {
                // response = 200
                // responseからJSONを生成する
                var parsed = JSON.parse(xhr.responseText);
                // paresed.mml が結果の MML4.0
                alert(parsed.mml);

            } else if (xhr.status > 399 && xhr.status < 500) {
                // status = 400 | 401 の原因
                // access tokenが失効しているか不正な場合
                // Authorization に Bearer token がセットされていない
                // ポストするsimpleCompositionを一旦 Queue に保存する
                queue.push(simpleComposition);

                // Tokenを再度取得する
                // 成功するとQueueに残っているsimpleCompositionがPOSTされる
                getAccessToken();
            } else {
                // simpleCompositionに誤りがある
                alert(new Error(xhr.status));
            }
        }
    }
    xhr.send(JSON.stringify(simpleComposition));
};
```

#### 重要事項
UUIDはデータの修正や削除の場合も必要になる。そのためAPIを使用するアプリケーション側で、データベースに保存する等の管理が必要である。  

#### まとめ
 * ここでは処方箋の例を示したが他の情報についても手順は同じである。
 * 医療機関（病院）IDはプロジェクトから指定される。
 * 患者IDや医師のIDは、対象としている病院が固有に発番しているものを使用する。
 * アクセス・トークンを取得するための資格情報はプロジェクトから支給される。
 * アクセス・トークンには有効期間が設定されている。失効した場合は再度取得する。
 * HTTPリクエストは非同期で行う。
 * コンポジションにはそれを一意に識別するためのUUIDが必要である。
 * 医療情報をコンテキスト（文脈）と臨床データに分けて記述するのは、MML/openEHRの基本モデリングである。


### 2. API一覧

| 情報の種類 | データ形式 | エンドポイント |
| -------- | --------- | ----------- |
| 患者情報 | simplePatient | /mml/api/v1/patientInfo |
| 健康保険情報 | simpleHealthInsurance | /mml/api/v1/healthInsurance |
| 診断履歴 | simpleRegisteredDiagnosis | /mml/api/v1/registeredDiagnosis |
| 生活習慣 | simpleLifestyle | /mml/api/v1/lifestyle |
| 基礎的診療情報 | simpleBaseClinic | /mml/api/v1/baseClinic |
| 初診時特有情報 | simpleFirstClinic | /mml/api/v1/firstClinic |
| 経過記録 | simpleProgressCourse | /mml/api/v1/progressCourse |
| 手術記録 | simpleSurgery | /mml/api/v1/surgery |
| 臨床サマリー | simpleSummary | /mml/api/v1/summary |
| 検歴情報 | simpleTest | /mml/api/v1/test |
| 報告書 | simpleReport | /mml/api/v1/report |
| 紹介状 | simpleReferral | /mml/api/v1/referral |
| バイタルサイン | simpleVitalSign | /mml/api/v1/vitalsign |
| 体温表 | simpleFlowSheet | /mml/api/v1/flowsheet |
| 処方箋 | simplePrescription | /mml/api/v1/prescription |
| 注射記録 | simpleInjection | /mml/api/v1/injection |
| 透析記録 | simpleHemodialysis | /mml/api/v1/hemodialysis |


上記以外の重要なデータ形式

| 情報の種類 | データ形式 |
| -------- | --------- |
| 記載者（責任医師等） | simpleCreator |
| 外部参照 | extRef |
| アクセス件 | simpleRight |
| 情報コンテナ | simpleComposition |  


HTTP メソッド

| 用途 | メソッド | 備考  |
| -------- | --------- | ----------- |
| 生成 | POST | 　|
| 修正 | POST | 8節参照　|
| 削除 | DELETE | 8節参照　|


### 3. アクセス・トークン

#### 3-1. 取得方法
| 項目 | 値 |
| -------- | --------- |
| 取得先URL | /mml/api/v1/oauth2/token |
| メソッド | POST |
| Authorization ヘッダー | base64(consumerKey:secret) |
| ボディ | base64(grant_type=client_credentials) |


#### 3-2. レスポンス  
| HTTP Status | 状況 | 戻り値・原因 |
| ----- | ----------- | ------------ |
| 200 | 成功 | 戻り値 {token_type: 'bearer', access_token: トークン値, expires_in: '有効期間秒'} |
| 400 | 失敗 | 原因 Authorizationヘッダーの誤り、 Content-typeの誤り、ボディにbase64(grant_type=client_credentials)がセットされていない |
| 401 | 失敗 | 原因 consumerKey または secretの誤り |


#### 3-3. トークンの諸元  
| 対象 | 仕様 | 備考 |
| ----- | ----------- | --------- |
| 認証とアクセス方法 | RFC6749 | Client Credentials Grant flow of the OAuth 2 specification |
| トークンのタイプ | RFC7516 | JWE (JSON Web Encryption ) 暗号化 AES/256/GCM モード direct |
| ペイロード | - | 発行日時、有効期間、アプリケーション情報 |


### 4. 開発の手順


#### 4-1. プロジェクトから支給されるもの
 * 開発用のAPIサーバー
 * バリデージョン チェック用のサーバー
 * 本稼働用のAPIサーバー
 * アクセス・トークンを取得するための資格情報（Consumer Key と Secret Key）
 * 対象となる病院の医療期間ID
 * 質問の受付場所（このリポジトリのissue）

##### 4-1.1 資格情報と医療期間ID
 * 資格情報 => ベンダー毎に付与、開発と本稼働で同じものを使用
 * 医療期間ID => 病院毎に付与


#### 4-2. 方針決定
 * API一覧を参考にし、電子カルテからどの情報を千年カルテに送信するかを決定する。


#### 4-3. アクセス権設定
 * 病院の方針に基づき、情報の種類（病名、処方、報告書...）毎にアクセス権を設定する。


#### 4-4. プログラミング (API使用ガイドを参照)
 * APIのJSONデータを生成できるようにする。
 * POST手順を組み込む。
 * コンポジジョン単位にUUIDを生成しデータベース等で管理する。（次項の修正と削除で必要）


#### 4-5. バリデーション チェック
 * 開発用のAPIサーバーからは生成したMMLが返却される。
 * これをバリデーションサーバーを使用して妥当性の検証を行う。

##### 検証が不合格になるケース
 * JSON構造が間違っている。
 * JSONの属性名が間違っている。
 * 必須データが入っていない。
 * セットする値が間違っている。
  - MMLテーブルの値を使用するケース
  - 日数や期間等の指定 PND 形式を使用していない
  - 日付と時刻の区切り文字 T が必要


#### 4-6. 送信した診療データ（コンポジション）が修正された場合  
 * 修正されたデータでコンポジションを再度送信する。
 * その際、コンテキストの UUID は修正前のものを使用する。
 * HTTPメソッドはPOSTとする。（PUTではない、またURLは同じ）


#### 4-7. 送信した診療データ（コンポジション）を削除する場合
 * コンポジションのコンテント属性は設定しない。（content属性に空白を含めて値をセットしない）
 * コンテキストの UUID に削除対象のものを使用する。
 * HTTPメソッドはDELETEとする。（URLは同じ）  


#### 4-8. 開発用のサーバーと本稼働用サーバーの違い

| 項目 | 開発用 | 本稼働用 |
| -------- | --------- | ----------- |
| 生成したMML | 返却する | 返却しない |
| 外部参照ファイル | 無視 | プロジェクトへ送信 |
| コンポジション修正 | 修正版MMLを返却 | 返却しない |
| コンポジション削除 | レスポンス: HTTP statusのみ | 同左 |


#### 5-0. サンプルプログラム 共通項目


#### 5-0.1 共通オブジェクト
```JavaScript

// UUID
// OSや実装言語に用意されている関数を利用して生成 下記は例
var uuid = '570818C7-E921-469E-802C-3EE03DDD3EAB';


// カルテ（記録）の確定日時
// カルテの保存日時等を YYYY-MM-DD'T'HH:mm:ss でフォーマット
var confirmDate = '2016-11-01T13:33:50';               // 日付と時間の間は T


// 患者
var simplePatient = {
    id: '0516',                                        // 患者ID（病院内で発番されているID）
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // 病院のID（プロジェクトから指定される）
    kanjiName: '宮田 奈々',                             // 漢字の氏名
    kanaName: 'ミヤタ ナナ',                             // カナの氏名
    gender: 'female',                                  // 性別 (女:female 男:male その他:other 不明:unknown)
    dateOfBirth: '1994-11-26'                          // 生年月日 YYYY-MM-DD 形式
};


// 医師、責任医師、主治医
var simpleCreator = {
    id: '201605',                                      // 医師のID（病院内で発番されているID）
    kanjiName: '青山 慶二',                             // 漢字の医師名
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // 病院のID（プロジェクトから指定される）
    facilityName: 'シルク内科',                          // 病院名
    facilityZipCode: '231-0023',                       // 病院郵便番号
    facilityAddress: '横浜市中区山下町1番地 8-9-01',      // 病院住所
    facilityPhone: '045-571-6572'                      // 病院電話番号
};


// アクセス権
var simpleRight = {
    patient: 'read',                                    // 患者は参照できる
    creator: 'all',                                     // 診察した病院は全ての権限を有する
    experience: 'read'                                  // 診療歴のある病院は参照できる
};


// ファイルの内容をBase64に変換
function fileAsBase64 (filename) {
    // パス
    var path = '/some directory/' + filename;
    // ファイルをバイナリーデータとしてで読み込む
    var binary = fs.readFileSync(path);

    // Base64でエンコードしてリターンする
    // URL セーフにしない
    // 76文字ごとの改行は入れない
    return new Buffer(binary).toString('base64');
};
```


#### 5-0.2 アクセス・トークン取得、simpleCompositionをPOST
```JavaScript
// Access Tokenを保存しておくグローバル変数
var accessToken = null;


// Access Tokenが失効するとPOSTに失敗する。
// 再取得後にPOSTするためにコンポジヨンを保存しておくキュー（配列等）
var queue = [];


//------------------------------------------------------------------
// アクセス・トークンを取得する
// 取得後 グローバル変数accessTokenに保存する
// キューに残っているsimpleCompositionをPOSTする
//------------------------------------------------------------------
var getAccessToken = function () {

    // JavaScriptのHTTPアクセスオブジェクト
    var xhr = new XMLHttpRequest();

    // プロジェクトから支給された consumer key（デモ用）
    var consumerKey = '2a1ecdd5-a1ec-4226-aaac-e42b8d602c1e';

    // プロジェクトから支給された secret（デモ用）
    var secret = '5dbe45c15f68209ff401e1e218639c25e86067bb7d11438d9ca343681b1cc141';

    // 上記二つをコロンで連結し Base64 でエンコードする
    var base64 = btoa(consumerKey + ':'　+　secret);

    // ポスト先は /mml1/api/v1/oauth2/token
    xhr.open('POST', '/mml/api/v1/oauth2/token', true);

    // HTTP Basic認証用のHeaderをセットする
    // 'Basic' + 半角スペース + base64 で連結する
    xhr.setRequestHeader('Authorization', 'Basic ' + base64);

    // ポストデータ(下記)の Content type を application/x-www-form-urlencodedにする
    xhr.setRequestHeader('Content-type', 'application/x-www-form-urlencoded;charset=utf-8');

    // ポストするデータは grant_type=client_credentials で URL エンコードする
    var postString = encodeURI('grant_type=client_credentials');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {

        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status === 200 ) {
                // HTTP Status が 200 => 正常取得できた場合
                // 戻り値は下記のJSONテキスト（xhr.responseTextの内容）
                // {
                //    token_type: 'bearer',
                //    access_token: token, （発行されたAccess Token）
                //    expires_in: 有効期間秒
                //  };
                // レスポンステキストをパースしてJSONに変換する
                var parsed = JSON.parse(xhr.responseText);

                // token_type が 'bearer' であることを確認する
                if (parsed.token_type === 'bearer') {

                    // accessTokenへ保存する
                    accessToken = parsed.access_token;

                    // queueに残っているsimpleCompositionをPOSTする
                    while (queue.length > 0) {
                        var simple = queue.shift(); // 先頭から取り出す
                        post(simple);
                    }
                } else {
                    // アラートする
                    var e = new Error('Unexpected server response');
                    alert(e);
                }
            } else {
                // status !== 200、Access Tokenが取得できない原因
                // consumerKey または secretの誤り
                // Authorization ヘッダーの誤り
                // Content-typeの誤り
                // POSTデータとして grant_type=client_credentials がセットされていない
                // 戻り値 {error: invalid_request(400) | invalid_client(401)}
                var err = JSON.parse(xhr.responseText);
                alert(new Error(err.error + ' ' + xhr.status));
            }
        }
    }
    xhr.send(postString);
};

//------------------------------------------------------------------------
// accessTokenをヘッダーにセットし、simpleCompositionをポストする
// accessTokenが失効していたらsimpleCompositionをキューへ保存し、トークンを再取得する
// url: APIのエンドポイント　例）処方の場合 /mml/api/v1/prescription
//------------------------------------------------------------------------
var post = function (url, simpleComposition) {

    var xhr = new XMLHttpRequest();

    // ポスト先はAPI一覧を参照　
    xhr.open('POST', url, true);

    // Authorizationヘッダーに Access Token をセットする
    // 'Bearer' + 半角スペース + AccessToken で連結する
    xhr.setRequestHeader('Authorization', 'Bearer' + ' ' + accessToken);

    // contentTypeは application/json
    xhr.setRequestHeader('Content-type', 'application/json');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {

        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status > 199 && xhr.status < 300) {
                // response = 200
                // responseからJSONを生成する
                var parsed = JSON.parse(xhr.responseText);
                // paresed.mml が結果の MML4.0
                alert(parsed.mml);

            } else if (xhr.status > 399 && xhr.status < 500) {
                // status = 400 | 401 の原因
                // access tokenが失効しているか不正な場合
                // Authorization に Bearer token がセットされていない
                // ポストするsimpleCompositionを一旦 Queue に保存する
                queue.push(simpleComposition);

                // Tokenを再度取得する
                // 成功するとQueueに残っているsimpleCompositionがPOSTされる
                getAccessToken();
            } else {
                // simpleCompositionに誤りがある
                alert(new Error(xhr.status));
            }
        }
    }
    xhr.send(JSON.stringify(simpleComposition));
};
```


#### 5-1. 患者情報

| データ形式 | エンドポイント |
| -------- | ------------ |
| simplePatientInfo | /mml/api/v1/patientInfo |


```JavaScript

// 患者情報
var simplePatient = {
    id: '0516',                                        // 施設(病院)内で発番されている患者Id
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // 医療連携等のために施設に振られているId
    kanjiName: '宮田 奈々',                             // 漢字の氏名
    kanaName: 'ミヤタ ナナ',                             // カナ
    gender: 'femail',                                  // MML0010(女:femail 男:male その他:other 不明:unknown)
    dateOfBirth: '1994-11-26',                         // 生年月日
    maritalStatus: 'single',                           // 婚姻状況 MML0011を使用 オプション
    nationality: 'JPN',                                // 国籍 オプション
    postalCode: '000-0000',                            // 郵便番号
    address: '横浜市中区日本大通り 1-23-4-567',            // 住所
    telephone: '054-078-7934',                         // 電話番号
    mobile: '090-2710-1564',                           // モバイル
    email: 'miyata_nana@example.com'                   // 電子メール オプション
};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simplePatient]                            // content: [simplePatient]
};

// POST
post('/mml/api/v1/patientInfo', simpleComposition);

```


#### 5-2. 健康保険

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleHealthInsurance | /mml/api/v1/healthInsurance |


```JavaScript

// 健康保険（主保険）
var simpleHealthInsurance = {
    countryType: 'JPN',                             // 国コード ?
    insuranceClass: '国７',                          // 保険種別 ?
    insuranceClassCode: '10',                       // 保険種別コード ?
    insuranceNumber: '8001',                        // 健康保険者番号
    clientGroup: '宮市みへし',                        // 被保険者記号
    clientNumber: '421',                            // 被保険者番号
    familyClass: 'false',                           // 本人家族区分．true：本人，false：家族
    startDate: '2016-02-20',                        // 開始日 (交付年月日) CCYY-MM-DD
    expiredDate: '2017-02-28',                      // 有効期限
    paymentInRatio: '0.3',                          // 入院時の負担率 ?
    paymentOutRatio: '0.3',                         // 外来時の負担率 ?
    publicInsurance: []                             // 公費負担医療情報 [publicInsuranceItem]  ?
};


// 公費
var publicItem = {
    priority: '1',                                   // 優先順位
    providerName: '公費',                             // 公費負担名称 ?
    provider: '15450034',                            // 負担者番号
    recipient: '0009043',                            // 受給者番号
    startDate: '1997-09-30',                         // 開始日
    expiredDate: '1999-09-30',                       // 有効期限
    paymentRatio: '10000',                           // ?
    ratioType: 'fix'                                 // MML0032
};

// 主保険に公費を追加
simpleHealthInsurance.publicInsurance.push(publicItem);


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleHealthInsurance]                    // content: [simpleHealthInsurance]
};

// POST
post('/mml/api/v1/healthInsurance', simpleComposition);

```


#### 5-3. 診断履歴

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleRegisteredDiagnosis | /mml/api/v1/registeredDiagnosis |

 * １病名１コンポジション

```JavaScript

// 疾患開始日
var dateOfOnset = '2016-07-01';


// 疾患終了日
var dateOfRemission = '2016-11-01';


// 診断履歴
var simpleDiagnosis = {
    diagnosis: 'colon carcinoid',                       // 疾患名
    code: 'C189-.006',                                  // 疾患コード
    system: 'ICD10',                                    // 疾患コード体系名
    category: 'mainDiagnosis',                          // 診断の分類　? MML0012からMML0015を使用
    dateOfOnset: dateOfOnset,                           // 疾患開始日 ? YYYY-MM-DD 形式
    dateOfRemission: dateOfRemission,                   // 疾患終了日 ? YYYY-MM-DD 形式
    outcome: 'fullyRecovered'                           // 転帰 ? MML0016を使用
};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleDiagnosis]                          // content: [simpleDiagnosis]
};

// POST
post('/mml/api/v1/registeredDiagnosis', simpleDiagnosis);

```


#### 5-4. 生活習慣

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleLifestyle | /mml/api/v1/lifestyle |


```JavaScript

// 生活習慣
var simpleLifestyle = {
    occupation: '会社員',                                // 職業 ?
    tobacco: '吸わない',                                 // タバコ ?
    alcohol: 'ビール 350ml/day',                         // アルコール ?
    other: 'ウォーキング'                                 // その他の生活習慣
};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleLifestyle]                          // content: [simpleLifestyle]
};

// POST
post('/mml/api/v1/lifestyle', simpleComposition);

```


#### 5-5. 基礎的診療情報

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleBaseClinic | /mml/api/v1/baseClinic |


```JavaScript

// 基礎的診療情報
var simpleBaseClinic = {                                 // 基礎的診療情報
    allergy: [],                                         // アレルギー情報 ? [allergyItem]
    bloodtype: {},                                       // 血液型 ?
    // infection: []                                     // 感染性情報 ? [infectionItem]
};


// アレルギー項目
var allergyItem = {
    factor: 'crab',                                      // アレルギー原因
    severity: 'mild',                                    // アレルギー反応程度 ? MML0017
    identifiedDate: 'since almost 20 years ago',         // アレルギー同定日 ?
    memo: 'no reaction to shrimp'                        // アレルギーメモ ?
};
simpleBaseClinic.allergy.push(allergyItem);              // 配列へ追加

// アレルギーに関して，特記事項がない場合
/*var allergyItem = {
    factor: 'nothing',
    memo: 'non-contributory'
};*/


// 血液型
simpleBaseClinic.bloodtype = {
    abo: 'a',                                           // ABO 式血液型 MML0018
    rh: 'rhD+'                                          // Rho(D) 式血液型 ? MML0019
};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleBaseClinic]                          // content: [simpleBaseClinic]
};

// POST
post('/mml/api/v1/baseClinic', simpleComposition);

```


#### 5-6. 初診時特有情報

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleFirstClinic | /mml/api/v1/firstClinic |


```JavaScript

// 初診時特有情報
var simpleFirstClinic = {
    familyHistory: [],                                      // 家族歴情報 ? [familyHistoryItem]
    childhood: {},                                          // 小児期情報 ?
    pastHistory: {},                                        // 既往歴情報 ?
    chiefComplaints: '',                                    // 主訴 ?
    presentIllnessNotes: ''                                 // 現病歴自由記載 ?
};


// 家族歴項目
var familyHistoryItem = {
    relation: 'motherInLaw',                                // 続柄コード MML0020
    simpleDiagnosis: {
        diagnosis: 'gastric cancer',                        // 疾患名
        code: 'C169-.007',                                  // 疾患コード
        system: 'ICD10',                                    // 疾患コード体系名
        dateOfRemission: '1989-08-25',                      // 疾患終了日 YYYY-MM-DD 形式（オプション）
        outcome: 'died'                                     // 転帰 MML0016を使用（オプション）
    },
    age: 'P40Y'                                             // 家族の疾患時年齢 ?
};
simpleFirstClinic.familyHistory.push(familyHistoryItem);    // 配列へ追加


// 小児期情報
simpleFirstClinic.childhood = {                             // 出生時情報
    birthInfo: {
        deliveryWeeks: 'P40W',                              // 分娩時週数 ? PnW
        deliveryMethod: 'cesarean section',                 // 分娩方法 ?
        bodyWeight: '3270',                                 // 出生時体重 ? g
        bodyHeight: '50'                                    // 出生時身長 ? cm
    },
    vaccination: []                                         // 予防接種情報 ? [vaccinationItem]
};


// 予防接種項目1
var vaccinationItem1 = {
    vaccine: 'polio',                                       // 接種ワクチン名
    injected: 'true',                                       // 実施状態．true：ワクチン接種，false：接種せず
    age: 'P6M',                                             // 接種時年齢 ? PnYnM 1歳6ヶ月=P1Y6M
    memo: 'first administration'                            // 実施時メモ ?
};
// 予防接種項目2
var vaccinationItem2 = {
    vaccine: 'polio',                                       // 接種ワクチン名
    injected: 'true',                                       // 実施状態．true：ワクチン接種，false：接種せず
    age: 'P1Y6M',                                           // 接種時年齢 ? PnYnM 1歳6ヶ月=P1Y6M
    memo: 'second administration'                           // 実施時メモ ?
};
simpleFirstClinic.childhood.vaccination.push(vaccinationItem1);     // 配列へ追加
simpleFirstClinic.childhood.vaccination.push(vaccinationItem2);     // 配列へ追加


// 既往歴 フリーノートか時間表現併用の選択
simpleFirstClinic.pastHistory = {                           // 既往歴情報
    // freeNotes: '',                                       // フリーノート choice
    pastHistoryItem: []                                     // 時間表現併用 choice
};

// 既往歴項目1
var pastHistoryItem1 = {
    timeExpression: '6 years old',                          // 時間表現
    eventExpression: 'appendectomy'                         // 時間表現に対応するイベント表現 ? [string]
};
// 既往歴項目2
var pastHistoryItem2 = {
    timeExpression: '5 years ago (1994)',                   // 時間表現
    eventExpression: 'hypertension'                         // 時間表現に対応するイベント表現 ? [string]
};
simpleFirstClinic.pastHistory.pastHistoryItem.push(pastHistoryItem1);       // 配列へ追加        
simpleFirstClinic.pastHistory.pastHistoryItem.push(pastHistoryItem2);       // 配列へ追加


// 主訴
simpleFirstClinic.chiefComplaints = '頭痛';


// 現病歴
simpleFirstClinic.presentIllnessNotes = '2週間前より一日に数回側頭部から頭頂部にかけてのずきずきする痛みがあり。';


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleFirstClinic]                        // content: [simpleFirstClinic]
};

// POST
post('/mml/api/v1/firstClinic', simpleComposition);

```


#### 5-7. 経過記録

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleProgressCourse | /mml/api/v1/progressCourse |


```JavaScript
// 経過記録
var simpleProgressCourse = {

};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleLifestyle]                          // content: [simpleProgressCourse]
};

// POST
post('/mml/api/v1/progressCourse', simpleProgressCourse);

```


#### 5-8. 手術記録

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleSurgery | /mml/api/v1/surgery |


```JavaScript

// 手術記録
var simpleSurgery = {
    surgeryItem: []                                     // [surgeryItem]
};


// 手術記録項目
var surgeryItem = {
    context: {                                          // 手術ヘッダー情報 -> surgicalInfo
        type: 'elective',                               // MML0021
        date: '2015-09-05',                             // 手術施行日 CCYY-MM-DD
        startTime: '09:18',                             // 手術開始時刻 ? hh:mm
        duration: 'P3H20M',                             // 手術時間 ? PTnHnM 5時間25分=PT5H25M
        surgicalDepartmentId: '16',                     // 手術実施診療科情報 ? [mmlDp:Department]
        surgicalDepartmentName: 'Cardiovasucular surgery',　// 手術実施診療科情報 ? [mmlDp:Department]
        patientDepartmentId: '01',
        patientDepartmentName: 'Internal medicine'　　　　// 手術時に患者の所属していた診療科 ? [mmlDp:Department]
    },
    surgicalDiagnosis: [],                              // 外科診断情報 simpleDiagnosis -> [mmlRd:RegisteredDiagnosisModule]
    surgicalProcedure: [],                              // 手術法情報 [procedureItem]
    surgicalStaffs: [],                                 // 麻酔を除く手術スタッフの情報 ? [staff]
    anesthesiaProcedure: [],                            // 麻酔法名情報 ? [titleItem]
    anesthesiologists: [],                              // 麻酔医情報 ? [staff]
    referenceInfo: {}                                   // 手術記録に用いる図や写真を外部参照 ? mmlCm:extRef
};
simpleSurgery.surgeryItem.push(surgeryItem);


// 傷病名
var diagnosis = {
    diagnosis: 'Lung cancer',                           // 疾患名
    code: 'C349-.007',                                  // 疾患コード
    system: 'ICD10',                                    // 疾患コード体系名
    category: 'mainDiagnosis'
};
// 配列へ追加
surgeryItem.surgicalDiagnosis.push(diagnosis);


// 手術法1
var procedureItem1 = {
    operation: 'coronary artery bypass grafting'       // 手術法
};
// 手術法2
var procedureItem2 = {
    operation: 'cardio-pulmonary bypass'               // 手術法
};
// 配列へ追加
surgeryItem.surgicalProcedure.push(procedureItem1);
surgeryItem.surgicalProcedure.push(procedureItem2);


// 手術スタッフ1
var staff = {
    staffInfo: simpleCreator                            // スタッフ 情報 simpleCreator -> [mmlPsi:PersonalizedInfo]
};
surgeryItem.surgicalStaffs.push(staff);


// 麻酔法1
var titleItem1 = {                                       // 分割された手術要素名
    title: 'general anesthesia'
};
// 麻酔法2
var titleItem2 = {                                       // 分割された手術要素名
    title: 'tracheal intubation'
};
// 麻酔法3
var titleItem3 = {                                       // 分割された手術要素名
    title: 'G+O+Ethrane'
};
// 配列へ追加
surgeryItem.anesthesiaProcedure.push(titleItem1);
surgeryItem.anesthesiaProcedure.push(titleItem2);
surgeryItem.anesthesiaProcedure.push(titleItem3);


// 麻酔医
var simpleAnesthesiologist = {
    id: '201607',                                      // 施設で付番されている医師のId
    kanjiName: '鈴木 涼介',                             // 医師名
    prefix: 'Professor',                               // 肩書き等 オプション
    degree: 'MD/PhD',                                  // 学位 オプション
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // プロジェクトから発番された医療機関Id
    facilityName: 'シルク内科',                          // 施設名
    facilityZipCode: '231-0023',                       // 施設郵便番号
    facilityAddress: '横浜市中区山下町1番地 8-9-01',       // 施設住所
    facilityPhone: '045-571-6572',                     // 施設電話番号
    license: 'doctor'                                  // 医療資格 MML0026から選ぶ
};
var staff2 = {
    staffInfo: simpleAnesthesiologist                  // スタッフ 情報 simpleCreator -> [mmlPsi:PersonalizedInfo]
};
surgeryItem.anesthesiologists.push(staff2);


// 外部参照
surgeryItem.referenceInfo = {
    contentType: 'image/jpeg',
    medicalRole: 'surgicalFigure',
    title: 'Skin incision',
    href: 'surgicalFigure001.jpg',
    base64: fileAsBase64('surgicalFigure001.jpg')
};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleSurgery]                            // content: [simpleSurgery]
};

// POST
post('/mml/api/v1/simpleSurgery', simpleComposition);

```


#### 5-9. 臨床サマリー

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleSummary | /mml/api/v1/summary |


```JavaScript

// 臨床サマリー
var simpleSummary = {
    context: {                                              // 期間情報
        start: '',                                          // サマリー対象期間の開始日
        end: '',                                            // サマリー対象期間の終了日
        inPatient: []                                       // 入院暦情報 ? [inPatientItem]
    },
    chiefComplaints: '',                                    // 主訴 ?
    patientProfile: '',                                     // 患者プロフィール ?
    history: '',                                            // 入院までの経過 ?
    physicalExam: {}                                        // 入院時理学所見 ?
    clinicalCourse: [],                                     // 経過および治療 ? [clinicalRecord]
    dischargeFindings: {},                                  // 退院時所見 ?
    medication: {},                                         // 退院時処方 ?
    testResults: [],                                        // 退院時検査結果 ? [testResult]
    plan: {}                                                // 退院後治療方針 ?
};

// サマリー対象期間の開始日
simpleSummary.context.start = '1999-08-25';

// サマリー対象期間の終了日
simpleSummary.context.end = '1999-08-31';


// 入院暦項目
var inPatientItem = {                                       // 個々の入院暦
    admission: {},                                          // 入院
    discharge: {}                                           // 退院
    // staffs: [],                                          // ? [staffInfo] このサンプルでは使用しない
};
// 入院情報
inPatientItem.admission = {                                 // 入院
    date: '2015-8-27',                                      // 入院 (転入) 日 CCYY-MM-DD
    admissionCondition: 'Emergency admission by ambulancetrue', // 入院時状態 ?
    emergency: 'true',                                      // 緊急入院．true：緊急入院，false：通常
    referFrom: simpleCreator                                // 紹介元情報 ?
};
// 退院情報
inPatientItem.discharge = {                                 // 退院
    date: '1999-08-31',                                     // 退院 (転出) 日 CCYY-MM-DD
    dischargeCondition: '4 P.O.D, the patient was transferred to the chronic hospital.', // 退院時状態 ?
    outcome: 'transferChronic',                             // 退院時転帰 MML0016
    referTo: simpleCreator                                  // 紹介先情報 ?
};
// 入院暦項目をcontextの配列へ追加
simpleSummary.context.inPatient.push(inPatientItem);


// 主訴
simpleSummary.chiefComplaints = 'Severe chest pain';


// 患者プロフィール
simpleSummary.patientProfile = 'The patient is a 40-year-old married forester.';


// 入院までの経過
simpleSummary.history = 'On a background of good health, the patient noted the onset of chest pain and dyspnea on Aug 25,1999. At 10 A.M., he was put into the ambulance on a stretcher and driven to our hospital. On arrival, the symptoms subsided and he went home without any medication. Two days ago (Aug 27), he felt intractable chest pain and was referred to the department of cardiovascular surgery under the diagnosis of unstable angina pectoris.';


// 入院時理学所見
simpleSummary.physicalExam = {
    value: 'Physical findings were essentially normal except for the blood pressure which was 160/100. Heart sounds were clear and rhythm was regular without audible murmurs or friction sounds.'
    // extRef: []       // 外部参照 必要なら追加
};


// 経過および治療項目
var clinicalRecord = {
    date: '1999-08-27',                                               // イベント発生日時
    recode: 'Emergency coronary angiography was carried out. Three vessels (LAD, #9, #12) were involved.'
    extRef: [                                                         // 外部参照 ?
        contentType: 'image/jpeg',
        medicalRole: 'angioGraphy',
        title: 'Preoperative coronary angiography',
        href: 'surgicalFigure003.jpg',
        base64: fileAsBase64('')
    ]                                                        
    // relatedDoc: []                                                 // 関連文書 ? このバージョンではサポートしていない
};
// 関連文書 Not supported
// clinicalRecord.relatedDoc.push({
    // uuid: '11D1AC5400A0C94A814796045F768ED5',                      // 関連文書のUUID
    // relation: 'detail'                                             // 関連文書との関係
// });
simpleSummary.clinicalCourse.push(clinicalRecord);


// 退院時所見
simpleSummary.dischargeFindings = {
    value: 'Symptoms free, no wound infection.'                      // mixed=true extRef *
    // extRef: []                                                    // 外部参照 ? 必要なら追加
};


// 退院時処方
var medicine = {
    medicine: 'プレドニゾロン錠 5mg',                  // 処方薬
    medicineCode: '61222033',                       // 処方薬のコード
    medicineCodeSystem: 'YJ',                       // コード体系
    dose: 4,                                        // 1回の量
    doseUnit: '錠',                                 // 単位
    frequencyPerDay: 1,                             // 1日の内服回数
    startDate: '2016-11-02',                        // 服薬開始日 YYYY-MM-DD
    duration: 'P14D',                               // 14日分 ToDo
    instruction: '内服 1回 朝食前'                    // 用法
};
simpleSummary.medication = {
    value: 'Prescription on discharge',             // mixed=true
    simplePrescription: {
        medication: [medicine]
    }
};


// 検査結果項目1
var testResult1 = {                                         // 個々の検査結果
    date: '1999-08-31',
    testResult: 'Labo findings on discharge',
    extRef: [{                                              // 外部参照 ?
        contentType: 'APPLICATION/HL72.3-HL7ER2.3',
        medicalRole: 'laboratoryTest',
        title: 'Blood chemistry data on discharge',
        href: 'prescription004.HL7',
        base64: fieAsBase64('prescription004.HL7')
    }]
};
// 検査結果項目2
var testResult2 = {                                          // 個々の検査結果
    date: '1999-08-31',
    testResult: 'ECG on discharge. No ST change and new Q wave was observed.',
    extRef: [{                                              // 外部参照 ?
        contentType: 'image/jpeg',
        medicalRole: 'ecg',
        title: 'ECG on discharge',
        href: 'exam004.jpg',
        base64: fieAsBase64('exam004.jpg')
    }]
};
// 配列へ追加
simpleSummary.testResults.push(testResult1);
simpleSummary.testResults.push(testResult2);


// 退院後治療方針
simpleSummary.plan = {
    value: 'Rehabilitation program and wound care will continue in the chronic hospital.'
    // extRef: []                                            // 外部参照 ? 必要なら追加
};


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleSummary]                            // content: [simpleSummary]
};

// POST
post('/mml/api/v1/summary', simpleComposition);

```


#### 5-10. 検歴情報

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleTest | /mml/api/v1/test |


```JavaScript

// 検歴情報
var simpleTest = {
    context: {
        issuedId: uuid,                                  // 検査依頼ID
        issuedTime: '2016-11-01T10:00:00',               // 受付日時 YYYY-MM-DDTHH:mm:ss 形式
        resultIssued: '2016-11-01T18:00:00',             // 報告日時 YYYY-MM-DDTHH:mm:ss 形式
        resultStatus: '最終報告',                         // 報告状態 最終報告または検査中
        resultStatusCode: 'final',                       // 報告状態コード  検査中:mid  最終報告:final
        codeSystem: 'YBS_2016',                          // 検査コード体系名
        facilityId: simpleCreator.facilityId,            // 検査依頼施設ID
        facilityIdType: 'facility',                      // 検査依頼施設ID体系
        facilityName: simpleCreator.facilityName,        // 検査依頼施設名称
        laboratory: {                                    // 検査実施施設の情報
            id: '303030',                                // 施設で発番している代表のID
            idType: 'facility',                          // 施設で付番されているIDであることを示す
            kanjiName: '石山 由美子',                      // 施設の代表（kanjiName、kanaName、romanNameのどれか一つは必須）代表とは?
            facilityId: '1.2.3.4.5.6.7890.1.2',          // 施設のID プロジェクトから指定
            facilityIdType: 'facility',                  // 施設ID体系
            facilityName: 'ベイサイド・ラボ',               // 施設の名称
            facilityZipCode: '231-0000',                 // 施設の郵便番号
            facilityAddress: '横浜市中区スタジアム付近 1-5', // 施設の住所
            facilityPhone: '045-000-0072',               // 施設の電話
            license: 'lab'                               // MML0026を使用（オプション）
        }
    },
    testResult: []                                       // 検査結果 [simpleItem]
};


// 検査結果を追加する
// CSVファイル等から結果を読み込み、simpleItemを生成してtestResult配列へ追加する
for (var i=0; i < numLines; i++) {
    var simpleItem = {
        spcCode: '',                                // 検体コード
        spcName: '',                                // 検体名称
        testCode: '',                               // テスト項目コード
        testName: '',                               // テスト項目名
        testResult: '',                             // 結果値
        unit: '',                                   // 単位 数値の場合は必須
        low: '',                                    // 下限値
        up: '',                                     // 上限値
        out: '',                                    // フラグ
        memoCode: '',                               // メモコード ?
        memo: ''                                    // メモ ?
    };
    // 配列へ追加
    simpleTest.testResult.push(simpleItem);
}


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleTest]                               // content: [simpleTest]
};

// POST
post('/mml/api/v1/test', simpleComposition);

```


#### 5-11. 報告書

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleReport | /mml/api/v1/report |


```JavaScript

// 報告書
var simpleReport = {
    context: {},                                        // 報告書文脈情報
    body: {}                                            // 報告書本文情報
};


// 報告書のコンテキスト
simpleReport.context = {
    performTime: '2008-08-23T00:00:00',                 // 検査実施日時 required
    reportTime: '2008-08-23T00:00:00',                  // 報告日時 required
    reportStatus: '最終報告',                            // 報告状態
    statusCode: 'final',                                // mid 検査中 final 最終報告 required
    testClass: 'CT スキャン',                            // 報告書種別 MML0033のDescription
    testClassCode: 'ctScan',                            // MML0033 required
    organ: '腹部',                                       // 臓器 ?
    consultFrom: {                                      // 依頼者情報 ?
        facility: '山下病院',                             // 依頼施設 ?                             
        facilityCode: '1.2.840.114319.5.1000.1.26.1',   // 依頼施設コード ?
        client: '高松 愛美',                              // 依頼者 ?
        clientCode: '12',                                // 依頼者コード ?
        clientCodeId: 'facility'                         // 依頼者コードを発番している体系 ? ユーザー指定
    },
    perform: {                                           // 実施者情報
        facility: '山下病院',                             // 実施施設
        facilityCode: '1.2.840.114319.5.1000.1.26.1',    // 実施施設コード required
        performer: '大谷 誠也',                           // 実施者
        performerCode: '51',                             // 実施者コード
        performerCodeId: 'facility'                      // 実施者コードを発番している体系 ? ユーザー指定 required
    }
};


// 報告書本体
simpleReport.body = {                                   // 報告書本文情報
    chiefComplaints: '',                                // 主訴 ?
    testPurpose: '',                                    // 検査目的 ?
    testDx: '',                                         // 検査診断 ?
    testNotes: {}                                       // 検査所見記載 ?
};


// 主訴
simpleReport.body.chiefComplaints = '特になし HCC';


// 検査目的
simpleReport.body.testPurpose = '（CT精査）治療後の評価をお願いします。平成14年3月28日にs5,s8にSMANCS注入を施行。4月8日、19日、6月22日、7月2日 RFA 施行。viableな病変の存在を確認。7月17日 CTガイド下PEIT施行。8月1日、8月16日 TACE 施行。';


// 検査診断
simpleReport.body.testDx = 'HCC, post TACE';


// 検査所見記載
simpleReport.body.testNotes = {
    value: '',
    extRef: []
};
simpleReport.testNotes.value = '肝前区域にTACE後のlipiodol集積を認めます。治療後のvaibilityの有無については治療後の変化に伴うabnormal enhance やlipiodol集積もあり評価困難ですが、一部結節状のソマリもあり残存ありそうです。follow評価下さい。明らかなnew lesionは指摘できません。腹水はありません。';


// 参考画像1  オプション
// jpegをBase64でエンコードして属性base64にセット
var extRef1 = {
    href: '0001.jpg',                                   // ファイル名
    contentType: 'imge/jpeg',                           // MIME type ?
    medicalRole: 'ctScan',                              // 医学的役割 ? MML0033 から
    title: 'plain',                                     // タイトル ?
    base64: fileAsBase64('0001.jpg')                    // Base64
};

// 参考画像2  オプション
// jpegをBase64でエンコードして属性base64にセット
var extRef2 = {
    href: '0002.jpg',                                   // ファイル名
    contentType: 'imge/jpeg',                           // MIME type ?
    medicalRole: 'ctScan',                              // 医学的役割 ? MML0033 から
    title: 'plain',                                     // タイトル ?
    base64: fileAsBase64('0002.jpg')                    // Base64
};
// 配列へ追加する
simpleReport.testNotes.extRef.push(extRef1);
simpleReport.testNotes.extRef.push(extRef2);


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleReport]                             // content: [simpleReport]
};

// POST
post('/mml/api/v1/report', simpleComposition);

```


#### 5-12. 紹介状

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleReferral | /mml/api/v1/referral |


```JavaScript
// 紹介状
var simpleReferral = {

};

// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleReferral]                           // content: [simpleReferral]
};

// POST
post('/mml/api/v1/referral', simpleComposition);

```


#### 5-13. バイタルサイン

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleVitalSign | /mml/api/v1/vitalsign |


```JavaScript

// バイタルサイン
var simpleVitalSign = {
    context: {                                              // バイタルサインが計測された時のコンテキスト（オプション）
        observer: '花田 綾子',                               // バイタルサインを計測した人（オプション）
    },
    item: [],                                               // 計測項目の配列
    observedTime: '2016-11-01:T14:16:30',                   // バイタルサインを観察した時間 YYYY-MM-DDTHH:mm:ss 形式
    protocol: {                                             // バイタルサインの測定方法を記載する親エレメント（オプション）
        position: 'sitting',                                // バイタルサインを測定した時の体位 mmlVs03を使用（オプション）
        device: 'Apple Watch',                              // バイタルサインの測定に使用した機材、デバイス。聴診器、水銀柱血圧計、機械式血圧計、動脈内プローベなど。（オプション）
        bodyLocation: '右腕'                                 // バイタルサインを測定した身体の部位。右上腕、左下腿など（オプション）
    }
};


// 収縮期血圧
simpleVitalSign.item.push({
    itemName: 'Systolic blood pressure',                    // バイタルサイン項目 mmlVs01を使用
    numValue: 135,                                          // 値
    unit: 'mmHg'                                            // 単位 mmlVs02を使用
});
// 拡張期血圧
simpleVitalSign.item.push({
    itemName: 'Diastolic blood pressure',                   // バイタルサイン項目 mmlVs01を使用
    numValue: 80,                                           // 値
    unit: 'mmHg'                                            // 単位 mmlVs02を使用
});


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleVitalSign]                          // content: [simpleVitalSign]
};

// POST
post('/mml/api/v1/vitalsign', simpleComposition);

```


#### 5-14. 体温表

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleFlowSheet | /mml/api/v1/flowsheet |


```JavaScript
// 体温表
var simpleFlowSheet = {

};

// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleFlowSheet]                          // content: [simpleFlowSheet]
};

// POST
post('/mml/api/v1/flowsheet', simpleComposition);

```


#### 5-5. 処方箋

| データ形式 | エンドポイント |
| -------- | ------------ |
| simplePrescription | /mml/api/v1/prescription |


```JavaScript

// 処方箋
var simplePrescription = {
    medication: []                                  // 処方の配列
};


// 服薬開始日
var startDate = '2016-11-01';


// 処方1
var med1 = {
    issuedTo: 'external',                           // 院外処方: external 院内処方: internal
    medicine: 'マーズレン S 顆粒',                    // 処方薬
    medicineCode: '612320261',                      // 処方薬のコード
    medicineCodeSystem: 'YJ',                       // コード体系
    dose: 1,                                        // 1回の量
    doseUnit: 'g',                                  // 単位
    frequencyPerDay: 2,                             // 1日の内服回数
    startDate: startDate,                           // 服薬開始日 YYYY-MM-DD
    duration: 'P30D',                                 // 7日分 ToDo
    instruction: '内服2回 朝夜食後に',                 // 用法
    PRN: false,                                     // 頓用=false
    brandSubstitutionPermitted: true,               // ジェネリック可
    longTerm: false                                 // 臨時処方
};

// 処方2
var med2 = {
    issuedTo: 'external',                           // 院外処方: external 院内処方: internal
    medicine: 'メトリジン錠 2 mg',                    // 処方薬
    medicineCode: '612160027',                      // 処方薬のコード
    medicineCodeSystem: 'YJ',                       // コード体系
    dose: 2,                                        // 1回の量
    doseUnit: '錠',                                 // 単位
    frequencyPerDay: 2,                             // 1日の内服回数
    startDate: startDate,                           // 服薬開始日
    duration: 'P30D',                                 // 14日分 ToDo
    instruction: '内服2回 朝夜食後に',                 // 用法
    PRN: false,                                     // 頓用=false
    brandSubstitutionPermitted: false,              // ジェネリック不可
    longTerm: true                                  // 長期処方
};
// 配列へ追加
simplePrescription.medication.push(med1);           // 配列へ追加
simplePrescription.medication.push(med2);           // 配列へ追加


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simplePrescription]                       // content: [simplePrescription]
};

// POST
post('/mml/api/v1/prescription', simpleComposition);

```


#### 5-16. 注射

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleInjection | /mml/api/v1/injection |


```JavaScript

// 注射
var simpleInjection = {
    medication: []                                  // 注射の配列
};


// 投与開始日時
var start = '2016-11-01T12:25:00';                  // 投与開始日時
var end = '2016-11-01T14:25:00';


// 注射薬1
var med1 = {
    medicine: 'ラクテック 500ml',                     // 薬剤名称
    medicineCode: '12304155',                       // 薬剤コード
    medicineCodeystem: 'YJ',                        // コード体系
    dose: '500',                                    // 用量
    doseUnit: 'ml',                                 // 単位
    startDateTime: start,                           // 投与開始日時 YYYY-MM-DDTHH:mm:ss（オプション）
    endDateTime: end,                               // 投与終了日時 YYYY-MM-DDTHH:mm:ss（オプション）
    instruction: '2時間で投与する',                    // 用法指示（オプション）
    route: '右前腕静脈ルート',                         // 投与経路 投与する注射ルートを記載する。例：右前腕留置ルート，右鎖骨下中心静脈ルート（オプション）
    site: '右前腕',                                  // 投与部位 注射した部位を記載する。例：右上腕三角，腹部（オプション）
    deliveryMethod: '点滴静注',                       // 注射方法 例：筋注，皮下注，静注，点滴静注，中心静脈注射（オプション）
    batchNo: '1'                                    // 処方番号 これにより用法が共通する薬剤をまとめて一つの処方単位とすることができる。（オプション）
};
// 注射薬2
var med2 = {
    medicine: 'ビタメジン静注用',                      // 薬剤名称
    medicineCode: '553300555',                      // 薬剤コード
    medicineCodeystem: 'YJ',                        // コード体系
    dose: '1',                                      // 用量
    doseUnit: 'V',                                  // 単位
    batchNo: '1'                                    // 処方番号（オプション）
};
// 配列へ追加
simpleInjection.medication.push(med1);
simpleInjection.medication.push(med2);


// 投与開始、終了日時
start = '2016-11-01T15:25:00';                      // 投与開始日時
end = '2016-11-01T16:25:00';


// 注射薬3
var med3 = {
    medicine: 'セファメジンα 2g キット',               // 薬剤名称
    medicineCode: '14433344',                       // 薬剤コード
    medicineCodeystem: 'YJ',                        // コード体系
    dose: '1',                                      // 用量
    doseUnit: 'V',                                  // 単位
    startDateTime: start,                           // 投与開始日時 YYYY-MM-DDTHH:mm:ss（オプション）
    endDateTime: end,                               // 投与終了日時 YYYY-MM-DDTHH:mm:ss（オプション）
    instruction: '1時間で投与する',                    // 用法指示（オプション）
    route: '右前腕静脈ルート',                         // 投与経路 投与する注射ルートを記載する。例：右前腕留置ルート，右鎖骨下中心静脈ルート（オプション）
    site: '右前腕',                                  // 投与部位 注射した部位を記載する。例：右上腕三角，腹部（オプション）
    deliveryMethod: '点滴静注',                       // 注射方法 例：筋注，皮下注，静注，点滴静注，中心静脈注射（オプション）
    batchNo: '1'                                    // 処方番号 これにより用法が共通する薬剤をまとめて一つの処方単位とすることができる。（オプション）
};
// 配列へ追加
simpleInjection.medication.push(med3);


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleInjection]                          // content: [simpleInjection]
};

// POST
post('/mml/api/v1/injection', simpleComposition);

```


#### 5-16. 透析記録

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleHemodialysis | /mml/api/v1/hemodialysis |


```JavaScript
// 透析記録
var simpleHemodialysis = {

};

// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleHemodialysis]                          // content: [simpleHemodialysis]
};

// POST
post('/mml/api/v1/hemodialysis', simpleComposition);

```


### 6. データ形式一覧

#### 記述方法
 * データ構造はJSONで示す。（javaScriptのリテラルで記載）
 * 属性説明の後の記号は下記を意味する。（XMLの出現パラメータに同じ）

| 記号 | 意味 |
| --- | ---- |
| 記号なし | 必須、必ず1回出現 |
| ？ | オプション、0回もしくは1回出現 |
| ＋ | 必須、一回以上出現 |
| ＊ | オプション、0回以上出現 |


#### 属性設定について
 * 患者氏名、診療科コード、医療機関コードの設定方法は9節を参照すること。
 * テーブルから選択する値については一覧を10節に示す。

　以下では医療機関を「施設」として表示する。

#### 患者情報
```javascript
var simplePatient = {
    id: '',                                     // 患者ID（施設で固有に付番されているID）
    facilityId: '',                             // 千年カルテプロジェクトから指定された施設ID
    kanjiName: '',                              // 漢字の人名表現
    kanaName: '',                               // カナの人名表現（名寄せのため必須）
    gender: '',                                 // 性別 MML0010を使用
    dateOfBirth: '',                            // 生年月日 YYYY-MM-DD 形式
    maritalStatus: '',                          // 婚姻状況 MML0011を使用 ?
    nationality: '',                            // 国籍 ?
    postalCode: '',                             // 郵便番号 ?
    address: '',                                // 住所 ?
    telephone: '',                              // 電話番号 ?
    mobile: '',                                 // モバイル ?
    email: ''                                   // 電子メール ?
};
```

#### 記載者情報
```javascript
var simpleCreator = {
    id: '',                                     // 医師ID（施設で付番されている医師のID）
    kanjiName: '',                              // 医師名（人名表記に同じ、ただしカナは不要）
    prefix: '',                                 // 肩書き等 ?
    degree: '',                                 // 学位 ?
    facilityId: '',                             // 千年カルテプロジェクトから指定された施設ID
    facilityName: '',                           // 施設名称
    facilityZipCode: '',                        // 施設郵便番号
    facilityAddress: '',                        // 施設住所
    facilityPhone: '',                          // 施設電話番号
    departmentId: '',                           // 診療科ID ? （施設で付番されている診療科のID）
    departmentName: '',                         // 診療科名称 ?
    license: ''                                 // 医療資格 MML0026を使用 ?
};
```

#### アクセス権
```javascript
var simpleAccessRight = {
    patient: '',                                // 患者に与えるアクセス権 read | none
    creator: '',                                // 記載者施設に与えるアクセス権 all | none
    experience: ''                              // 診療歴のある施設に与えるアクセス権 read | none
};
```

#### 健康保険情報
```javascript
var simpleHealthInsurance = {
    countryType: '',                            // 国コード ?
    insuranceClass: '',                         // 保険種別 ?
    insuranceClassCode: '',                     // 保険種別コード ?
    insuranceNumber: '',                        // 健康保険者番号
    clientGroup: '',                            // 被保険者記号
    clientNumber: '',                           // 被保険者番号
    familyClass: '',                            // 本人家族区分．true：本人，false：家族
    startDate: '',                              // 開始日 (交付年月日) CCYY-MM-DD
    expiredDate: '',                            // 有効期限
    paymentInRatio: '',                         // 入院時の負担率 ?
    paymentOutRatio: '',                        // 外来時の負担率 ?
    publicInsurance: []                         // 公費負担医療情報 [publicInsuranceItem]  ?
};

var publicInsuranceItem = {
    priority: '',                               // 優先順位
    providerName: '',                           // 公費負担名称 ?
    provider: '',                               // 負担者番号
    recipient: '',                              // 受給者番号
    startDate: '',                              // 開始日
    expiredDate: '',                            // 有効期限
    paymentRatio: '',                           // 負担率または負担金 ?
    ratioType: ''                               // paymentRatioのタイプ paymentRatioがある時は必須 MML0032
};
```

#### 診断履歴情報
```javascript
var simpleDiagnosis = {
    diagnosis: '',                              // 疾患名
    code: '',                                   // 疾患コード
    system: '',                                 // 疾患コード体系名
    category: '',                               // 診断の分類　MML0012からMML0015を使用 ?
    dateOfOnset: '',                            // 疾患開始日 YYYY-MM-DD 形式 ?
    dateOfRemission: '',                        // 疾患終了日 YYYY-MM-DD 形式 ?
    outcome: ''                                 // 転帰 MML0016を使用 ?
};
```

#### 生活習慣
```javascript
var simpleLifestyle = {
    occupation: '',                             // 職業
    tobacco: '',                                // タバコ
    alcohol: '',                                // アルコール
    other: ''                                   // その他の生活習慣 ?
};
```

#### 基礎的診療情報
```javascript
var simpleBaseClinic = {
    allergy: [],                                // アレルギー情報 ? [allergyItem]
    bloodtype: {},                              // 血液型情報 ?
    infection: []                               // 感染性情報 ? [infectionItem]
};

var allergyItem = {
    factor: '',                                 // アレルギー原因
    severity: '',                               // アレルギー反応程度 ? MML0017
    identifiedDate: '',                         // アレルギー同定日 ?
    memo: ''                                    // アレルギーメモ ?
};

var bloodtype = {
    abo: '',                                    // ABO 式血液型 MML0018
    rh: '',                                     // Rho(D) 式血液型 ? MML0019
    others: [],                                 // その他の血液型 ? [other]
    memo: ''                                    // メモ ?
};

var other = {
    typeName: '',                               // 血液型名称
    typeJudgement: '',                          // 血液型判定
    description: ''                             // 血液型注釈 ?
};

var infectionItem = {
    factor: '',                                 // 感染性要因名
    examValue: '',                              // 感染性要因検査値
    identifiedDate: '',                         // 感染性要因同定日 ?
    memo: ''                                    // 感染性要因メモ ?
};
```

#### 初診時特有情報
```javascript
var simpleFirstClinic = {
    familyHistory: [],                          // 家族歴情報 ? [familyHistoryItem]
    childhood: {},                              // 小児期情報 ?
    pastHistory: {},                            // 既往歴情報 ?
    chiefComplaints: '',                        // 主訴 ?
    presentIllnessNotes: ''                     // 現病歴自由記載 ?
};

var familyHistoryItem = {
    relation: '',                               // 続柄コード MML0020
    simpleDiagnosis: {},                        // 疾患名情報 データ形式はsimpleDiagnosis
    age: '',                                    // 家族の疾患時年齢 ?
    memo: ''                                    // メモ ?
};

var childhood = {
    birthInfo: {
        facilityId: '',                         // 分娩施設ID OID形式
        facilityName: '',                       // 分娩施設名称
        deliveryWeeks: '',                      // 分娩時週数 ? PnW
        deliveryMethod: '',                     // 分娩方法 ?
        bodyWeight: '',                         // 出生時体重 ?
        bodyHeight: '',                         // 出生時身長 ?
        chestCircumference: '',                 // 出生時胸囲 ?
        headCircumference: '',                  // 出生時頭囲 ?
        memo: ''                                // 出生時メモ ?
    },
    vaccination: []                             // 予防接種情報 ? [vaccinationItem]
};

var vaccinationItem = {
    vaccine: '',                                // 接種ワクチン名
    injected: '',                               // 実施状態．true：ワクチン接種，false：接種せず
    age: '',                                    // 接種時年齢 ? PnYnM 1歳6ヶ月=P1Y6M
    memo: ''                                    // 実施時メモ ?
};

var pastHistory = {
    freeNotes: '',                              // 自由文章表現 choice
    pastHistoryItem: []                         // 時間表現併用 choice
};

var pastHistoryItem = {
    timeExpression: '',                         // 時間表現
    eventExpression: []                         // 時間表現に対応するイベント表現 ? [string]
};
```

#### 経過記録
```javascript
var simpleProgressCource = {
    content: '',
    extRef: []
};
```

#### 手術記録
```javascript
var simpleSurgery = {
    surgeryItem: []                             // [surgeryItem]
};

var surgeryItem = {
    context: {                                  // 手術ヘッダー情報
        type: '',                               // 手術タイプ MML0021
        date: '',                               // 手術施行日 CCYY-MM-DD
        startTime: '',                          // 手術開始時刻 ? hh:mm
        duration: '',                           // 手術時間 ? PTnHnM 5時間25分=PT5H25M
        surgicalDepartmentId: '',               // 手術実施診療科ID ?
        surgicalDepartmentName: '',             // 手術実施診療科名称 ?
        patientDepartmentId: '',                // 手術時に患者の所属していた診療科ID ?
        patientDepartmentName: ''               // 手術時に患者の所属していた診療科名称 ?
    },
    surgicalDiagnosis: [],                      // 外科診断情報 データ形式は simpleDiagnosis
    surgicalProcedure: [],                      // 手術法情報 [procedureItem]
    surgicalStaffs: [],                         // 麻酔を除く手術スタッフの情報 ? [staff]
    anesthesiaProcedure: [],                    // 麻酔法名情報 ? [titleItem]
    anesthesiologists: [],                      // 麻酔医情報 ? [staff]
    anesthesiaDuration: '',                     // 麻酔時間 ? PTnHnM
    operativeNotes: '',                         // 手術記録の自由文章表現 ?
    referenceInfo: {},                          // 手術記録に用いる図や写真を外部参照 ? データ形式はextRef
    memo: ''                                    // 手術に関する追加事項 ?
};

var procedureItem = {
    operation: ''                               // 手術法 choice
    code: '',                                   // 手術法コード
    system: ''                                  // 手術法コード体系名
    // operationElement: [],                    // 手術法の要素分割表記 choice [operationElementItem] Not supported
    procedureMemo: ''                           // 手術法に関する追加事項 ?
};

// var operationElementItem = {
    // values: []                                  // 分割された手術要素名 [title]
// };

var titleItem = {                                       
    title: '',                                  // 分割された手術要素名
    code: '',                                   // 手術法コード 麻酔法名コード
    system: ''                                  // 手術法コード体系名 麻酔法名コード体系名
};

var staff = {
    superiority: '',                            // 序列
    staffClass: '',                             // 手術スタッフ区分 MML0022
    staffInfo: {}                               // スタッフ情報 データ形式 simpleCreator
};
```

#### 臨床サマリ
```javascript
var SummaryModule = {
    context: {                                  // 期間情報
        start: '',                              // サマリー対象期間の開始日 YYYY-MM-DD
        end: '',                                // サマリー対象期間の終了日 YYYY-MM-DD
        outPatient: [],                         // 外来受診歴情報 ? [outPatientItem]
        inPatient: []                           // 入院暦情報 ? [inPatientItem]
    },
    simpleDiagnosis: {},                        // サマリーにおける診断履歴情報 ? データ形式 simpleDiagnosis 解説は* []
    deathInfo: {                                // 死亡関連情報 ?
        info: '',
        date: '',                               // 死亡日時
        autopsy: ''                             // 剖検の有無．true：剖検あり，false：なし
    },
    simpleSurgery: [],                          // サマリーにおける手術記録情報 ? データ形式 simpleSurgery
    chiefComplaints: '',                        // 主訴 ?
    patientProfile: '',                         // 患者プロフィール ?
    history: '',                                // 入院までの経過 ?
    physicalExam: {                             // 入院時理学所見 ?
        value: ''                               // extRef *
    },
    clinicalCourse: [],                         // 経過および治療 ? mmlSm:clinicalRecord
    dischargeFindings: {                        // 退院時所見 ?
        value: ''                               // extRef * （XSD mixed=true）
    },
    medication: {                               // 退院時処方 ? medication
        value: '',                              // mixed=true
        PrescriptionModule: {},                 // PrescriptionModule ?
        extRef: []                              // extRef *
    },
    testResults: [],                            // 退院時検査結果 ? mmlSm:testResult
    plan: {                                     // 退院後治療方針 ? plan
        value: '',                              // extRef *
    },
    remarks: ''                                 // 患者に関する留意事項 ?
};

var outPatientItem = {
    date: '',                                   // 外来受診日 YYYYY-MM-DD
    outPatientCondition: '',                    // 外来受診状態 ?
    first: '',                                  // 初診．true：初診，false：再診
    emergency: '',                              // 救急受診．true：救急，false：通常
    staffs: []                                  // 患者担当スタッフ情報 ? [staffInfo]
};

var inPatientItem = {                           // 個々の入院暦
    admission: {},                              // 入院
    discharge: {},                              // 退院
    staffs: [],                                 // ? [staffInfo]
};

var staffInfo = {                               // 外来担当スタッフ
    PersonalizedInfo: {},                       // mmlPsi:PersonalizedInfo  ToDo PersonalizedInfo
    creatorLicense: []                          // 医療資格 [医療資格]
};

var admission = {                               // 入院
    date: '',                                   // 入院 (転入) 日 YYYY-MM-DD
    admissionCondition: '',                     // 入院時状態 ?
    emergency: '',                              // 緊急入院．true：緊急入院，false：通常
    referFrom: {}                               // 紹介元情報 ? mmlPsi:PersonalizedInfo
};

var discharge = {                               // 退院
    date: '',                                   // 退院 (転出) 日 YYYY-MM-DD
    dischargeCondition: '',                     // 退院時状態 ?
    outcome: '',                                // 退院時転帰 MML0016
    referTo: {}                                 // 紹介先情報 ? mmlPsi:PersonalizedInfo
};

// contains both text and other elements
var clinicalRecord = {
    date: '',                                   // イベント発生日時 YYYY-MM-DD
    recode: '',                                 // 説明
    relatedDoc: [],                             // 関連文書 ?
    extRef: []                                  // 外部参照 ?
};

// contains both text and other elements
var testResult = {                              // 個々の検査結果
    date: '',                                   // 検査実施日 YYYY-MM-DD
    testResult: '',                             // 検査結果
    extRef: [],                                 // 外部参照 ?
    relatedDoc: []                              // 関連文書 ?
};

var relatedDoc = {
    uuid: '',                                   // simpleCompositionのuuid
    relation: ''                                // 文書の関係 MML0008
};
```

#### 検歴情報
```javascript
var simpleTest = {
    context: {                                  // 検査を実施した時の文脈
        issuedId: '',                           // 検査依頼ID
        issuedTime: '',                         // 受付日時 YYYY-MM-DDTHH:mm:ss 形式
        resultIssued: '',                       // 報告日時 YYYY-MM-DDTHH:mm:ss 形式
        resultStatus: '',                       // 報告状態 最終報告または検査中
        resultStatusCode: '',                   // 報告状態コード  検査中:mid  最終報告:final
        codeSystem: '',                         // 検査コード体系名
        facilityId: '',                         // 検査依頼施設ID
        facilityName: '',                       // 検査依頼施設名称
        laboratory: {                           // 検査実施施設の情報
            id: '',                             // 検査実施施設で発番している代表のID
            kanjiName: '',                      // 検査施設の代表者氏名　 ToDo 代表とは
            license: ''                         // 代表者医療資格 ? MML0026を使用
            facilityId: '',                     // 検査施設のID プロジェクトから指定 OID
            facilityName: '',                   // 検査施設の名称
            facilityZipCode: '',                // 検査施設の郵便番号
            facilityAddress: '',                // 検査施設の住所
            facilityPhone: '',                  // 検査施設の電話
        }
    },
    testItem: []                                // 検査項目と結果値の配列
};
// 検査項目と結果値
var simpleItem = {
    spcCode: '',                                // 検体コード
    spcName: '',                                // 検体名称
    testCode: '',                               // テスト項目コード
    testName: '',                               // テスト項目名
    testResult: '',                             // 結果値
    unit: '',                                   // 単位 数値の場合は必須
    low: '',                                    // 下限値
    up: '',                                     // 上限値
    out: '',                                    // フラグ
    memoCode: '',                               // メモコード ?
    memo: ''                                    // メモ ?
};
```

#### 報告書
```javascript
var simpleReport = {
    context: {},                                // 報告書ヘッダー情報
    body: {}                                    // 報告書本文情報
};

var context = {
    performTime: '',                            // 検査実施日時
    reportTime: '',                             // 報告日時
    reportStatus: '',                           // 報告状態
    statusCode: '',                             // mid 検査中 final 最終報告 required
    testClass: '',                              // 報告書種別
    testClassCode: '',                          // MML0033 required
    testClassCodeId: '',                        // MML0033 required
    testSubclass: '',                           // 報告書詳細種別 ?
    testSubclassCode: '',
    testSubclassCodeId: '',
    organ: '',                                  // 臓器 ?
    consultFrom: {
        facility: '',                           // 依頼者情報 ?
        facilityCode: '',
        department: '',                         // 依頼診療科 ?
        departmentCode: '',
        ward: '',                               // 依頼病棟 ?
        wardCode: '',
        wardCodeId: '',
        client: '',                             // 依頼者 ?
        clientCode: '',
        clientCodeId: ''
    },
    perform: {                                  // 実施者情報
        facility: '',                           // 実施施設
        facilityCode: '',                       // required
        facilityCodeId: '',                     // required
        department: '',                         // 実施診療科 ?
        departmentCode: '',
        departmentCodeId: '',
        ward: '',                               // 実施病棟 ?
        wardCode: '',
        wardCodeId: '',
        performer: '',                          // 実施者
        performerCode: '',                      // required
        performerCodeId: '',                    // required
        supervisor: '',                         // 監督者 ?
        supervisorCode: '',
        supervisorCodeId: ''
    }
};

var body = {                                    // 報告書本文情報
    chiefComplaints: '',                        // 主訴 ?
    testPurpose: '',                            // 検査目的 ?
    testDx: '',                                 // 検査診断 ?
    testNotes: {                                // 検査所見記載 ?
        value: ''                               // mixed=true extRef * 外部参照図
    },
    testMemo: [],                               // 検査コメント ? [testMemo]
    testMemoF: ''                               // 検査フリーコメント ?
};

var testMemo = {
    memo: '',
    memoCodeName: '',
    memoCode: '',
    memoCodeId: ''
};
```

#### 紹介状
```javascript
var simpleReferral = {
    patient: {},                                // 患者情報
    occupation: '',                             // 職業 ?
    referFrom: {},                              // 紹介者情報を入れる親エレメント mmlPsi:PersonalizedInfo
    title: '',                                  // タイトル
    greeting: '',                               // 挨拶文 ?
    chiefComplaints: '',                        // 主訴
    clinicalDiagnosis: '',                      // 病名 ?
    pastHistory: '',                            // 既往歴
    familyHistory: '',                          // 家族歴
    presentIllness: '',                         // 現病歴
    testResults: '',                            // 検査結果
    clinicalCourse: '',                         // 治療経過 ?
    medication: {},                             // 現在の処方 ?
    referPurpose: '',                           // 紹介目的
    remarks: '',                                // 備考 ?
    referToFacility: {                          // 紹介先医療機関名
        Facility: {},
        Department: {}
    },
    referToPerson: {},                          // 紹介先医師 ? mmlPsi:PersonalizedInfo
    referToUnknownName: ''                      // 医師名を指定しない相手 ?
};

var medication = {
    value: '',                                  // テキストとmmlCm:extRefの混在可
    PrescriptionModule: {},                     // mmlPs:PrescriptionModule
    InjectionModule: {},                        // mmlInj:InjectionModule
    extRef: []
};
```

#### バイタルサイン
```javascript
var simpleVitalSign = {
    context: {                                  // バイタルサインが計測された時のコンテキスト（オプション）
        observer: '',                           // バイタルサインを計測した人（オプション）
    },
    item: [],                                   // バイタルサイン項目の配列
    observedTime: '',                           // バイタルサインを観察した時間 YYYY-MM-DDTHH:mm:ss 形式
    protocol: {                                 // バイタルサインの測定方法を記載する親エレメント（オプション）
        position: '',                           // バイタルサインを測定した時の体位 mmlVs03を使用（オプション）
        device: '',                             // バイタルサインの測定に使用した機材、デバイス。聴診器、水銀柱血圧計、機械式血圧計、動脈内プローベなど。（オプション）
        bodyLocation: ''                        // バイタルサインを測定した身体の部位。右上腕、左下腿など（オプション）
    }
};
// バイタルサイン項目
var vitalItem {
    itemName: '',                               // バイタルサイン項目 mmlVs01を使用
    numValue: 0,                                // 計測値
    unit: ''                                    // 単位 mmlVs02を使用
});
```

#### 体温表
```javascript
var simpleFlowSheet = {
    context: {},
    VitalSignModule: [],                        // *
    intake: [],                                 // *
    bodilyOutput: [],                           // *
    fsMemo: ''                                  // ?
};

var context = {
    facility: '',
    facilityCode: '',
    facilityCodeId: '',                         // ca | insurance | monbusho | JMARI
    department: '',                             // ?
    depCode: '',
    depCodeId: '',
    ward: '',                                   // ?
    wardCode: '',
    wardCodeId: '',
    observer: '',                               // ?
    obsCode: '',
    obsCodeId: ''
};

var intake = {
    intakeType: '',
    intakeVolume: '',                           // xs:decimal
    intakeUnit: '',
    intakePathway: '',
    intakeStartTime: '',                        // xs:dateTime
    intakeEndTime: '',                          // xs:dateTime
    intakeMemo: ''
};

var bodilyOutput = {
    boType: '',
    boVolume: '',                               // xs:decimal
    boUnit: '',
    boStatus: '',
    boColor: '',
    boPathway: '',
    boStartTime: '',                            // xs:dateTime
    boEndTime: '',                              // xs:dateTime
    boFrequency: [],
    boMemo: ''
};

var boFrequency = {
    bofTimes: '',
    bofPeriodStartTime: '',                     // xs:dateTim
    bofPeriodEndTime: '',                       // xs:dateTim
    bofMemo: ''
};
```

#### 処方箋
```javascript
var simplePrescription = {
    medication: [
        {
            issuedTo: '',                       // 院外処方:external 院内処方:internal
            medicine: '',                       // 処方薬名称
            medicineCode: '',                   // 処方薬コード
            medicineCodeSystem: '',             // コード体系
            dose: 0,                            // 数量
            doseUnit: '',                       // 単位
            frequencyPerDay: 0,                 // 1日の内服回数（オプション）
            startDate: '',                      // 服薬開始日 YYYY-MM-DD（オプション）
            duration: '',                       // 服薬期間　P数値Dで記述（オプション）
            instruction: '',                    // 用法（オプション）
            PRN: false,                         // 頓用の時true（オプション）
            brandSubstitutionPermitted: false,  // ジェネリック可否 省略時は可とみなす（オプション）
            longTerm: false                     // 長期処方の時true（オプション）
        },
    ]
};
```

#### 注射記録
```javascript
var simpleInjection = {
    medication: [
        {
            medicine: '',                       // 薬剤名称
            medicineCode: '',                   // 薬剤コード
            medicineCodeystem: '',              // コード体系
            dose: '',                           // 用量
            doseUnit: '',                       // 単位
            startDateTime: '',                  // 投与開始日時 YYYY-MM-DDTHH:mm:ss（オプション）
            endDateTime: '',                    // 投与終了日時 YYYY-MM-DDTHH:mm:ss（オプション）
            instruction: '',                    // 用法指示（オプション）
            route: '',                          // 投与経路 投与する注射ルートを記載する。例：右前腕留置ルート，右鎖骨下中心静脈ルート（オプション）
            site: '',                           // 投与部位 注射した部位を記載する。例：右上腕三角，腹部（オプション）
            deliveryMethod: '',                 // 注射方法 例：筋注，皮下注，静注，点滴静注，中心静脈注射（オプション）
            batchNo: ''                         // 処方番号 これにより用法が共通する薬剤をまとめて一つの処方単位とすることができる。（オプション）
        },
    ]
};
```

#### 透析記録
　開発中


### 7. 注意を要する属性設定

#### 7-1. 患者氏名
 * 人名表現形式としてフルネームを使用する。
 * 全角文字を使用する。
 * 和名、英字とも、区切り文字は『 (全角または半角の空白)』とする。
 * 英字表記名について
  - ファミリーネーム(姓)とギブンネーム(名)は、頭文字を大文字で他は小文字とする。
  - ミドルネームを文化的に記載する場合は頭文字のみとする。
  - 語順は、ギブンネーム(名) ミドルネーム ファミリーネーム(姓)とする。

例）
```javascript
// 日本人名
var patient = {
    ...
    kanjiName: '宮田　奈々',             // 区切り文字は全角または半角の空白
    kanaName: 'ミヤタ　ナナ',            // 全角のカタカナ、区切り文字は同上
    ...
};
// 外国人名
var patient = {
    ...
    kanjiName: 'James F Brown',         // 全角の英字、区切り文字は全角または半角の空白
    kanaName: 'ジェームス エフ ブラウン',   // 全角のカタカナ、区切り文字は同上
    ...
};
```


#### 7-2. 診療科コードと施設コード

| Value | Description |
| ----- | ----------- |
| 診療科コード | 施設で発番されているもの |
| 施設コード | プロジェクトから発番されたOID |


### 8. MMLテーブル一覧

##### MML0008　Document relation (関連文書との関係)

| Value | Description |
| ----- | ----------- |
| origin | parent文書は原因で，本文書はその結果である |
| oldEdition | parent文書は訂正前文書で，本文書はその訂正後文書である |
| order | parent文書はオーダーで，本文書はそのオーダー結果である |
| consult | parent文書はコンサルト (質問，依頼) で，本文書はその返答である |
| originalDiagnosis | parent文書は変遷前病名で，本文書はその変遷後病名である |
| diagnosis | parent文書は病名で，本文書はその関連情報である |
| surgery | parent文書は手術記録情報で，本文書はその関連情報である |
| patient | parent文書は患者情報で，本文書はその関連情報である |
| healthInsurance | parent文書は健康保険で，本文書はその関連情報である |
| detail | parent文書は詳細情報で，本文書はその要約である |
| simpleLink | parent文書は本文書の参照情報である |

##### MML0010 Sex（性別）

| Value | Description |
| ----- | ----------- |
| female | Female |
| male | Male |
| other | Other |
| unknown | Unknown |


##### MML0011　Marital Status (婚姻状態，HL7table0002準拠)

| Value | Description |
| ----- | ----------- |
| separated | Separated |
| divorced | Divorced |
| married | Married |
| single | Single |
| widowed | Widowed |


##### MML0012　Diagnosis category 1

| Value | Description |
| ----- | ----------- |
| mainDiagnosis | 主病名 |
| complication | 合併 (併存) 症 |
| drg | 診断群名 (DRG) |


##### MML0013　Diagnosis category 2

| Value | Description |
| ----- | ----------- |
| academicDiagnosis | 学術診断名 |
| claimingDiagnosis | 医事病名 |


##### MML0014　Diagnosis category 3

| Value | Description |
| ----- | ----------- |
| clinicalDiagnosis | 臨床診断名 |
| pathologicalDiagnosis | 病理診断名 |
| laboratoryDiagnosis | 検査診断名 |
| operativeDiagnosis | 手術診断名 |
| preOperativeDiagnosis | 術前診断名 |
| intraOperativeDiagnosis | 術中診断名 |
| postOperativeDiagnosis | 術後診断名 |


##### MML0015　Diagnosis category 4

| Value | Description |
| ----- | ----------- |
| confirmedDiagnosis | 確定診断 |
| suspectedDiagnosis | 疑い病名 |


##### MML0016　Outcome (転帰)

| Value | Description |
| ----- | ----------- |
| died | 死亡 |
| worsening | 悪化 |
| unchanged | 不変 |
| recovering | 回復 |
| fullyRecovered | 全治 |
| sequelae | 続発症 (の発生) |
| end | 終了 |
| pause | 中止 |
| continued | 継続 |
| transfer | 転医 |
| transferAcute | 転医(急性病院へ) |
| transferChronic | 転医(慢性病院へ) |
| home | 自宅等へ退院 |
| unknown | 不明 |


##### MML0021　Type of surgery (手術区分)

| Value | Description |
| ----- | ----------- |
| elective | 待期手術 |
| emergent | 緊急手術 |


##### MML0022　Classification of surgical staffs (手術スタッフ区分)

| Value | Description |
| ----- | ----------- |
| operator | 執刀者 |
| assistant | 手術助手 |
| scrubNurse | 器械出し看護師 |
| perfusionist | 体外循環等担当者 |
| other | その他 |


##### MML0023　Classification of anesthesiologists (麻酔医区分)

| Value | Description |
| ----- | ----------- |
| anesthesiologist | 麻酔者 |
| assistant | 麻酔助手 |
| supervisor | 麻酔監督者 |


##### MML0026　Creator license code (記録者分類および医療資格コード)

| Value | Description |
| ----- | ----------- |
| doctor | 医師 |
| dentist | 歯科医師 |
| nurse | 看護師 |
| assistantNurse | 准看護師 |
| lab | 臨床検査技師 |
| rad | レントゲン技師 |
| pharmacist | 薬剤師 |
| pt | 理学療法士 |
| ot | 作業療法士 |
| psy | 精神保険福祉士 |
| cps | 臨床心理技術者 |
| nutritionist | 栄養士 |
| dentalHygienist | 歯科衛生士 |
| dentalTechnician | 歯科技工士 |
| clinicalEngineer | 臨床工学技士 |
| careManager | 介護支援専門員 |
| other | その他の医療従事者 |
| acupuncturist | 鍼灸師 |
| patient | 患者およびその代理人 |


##### MML0032　Pay Ratio Type (負担方法コード)

| Value | Description |
| ----- | ----------- |
| fix | 定額負担 |
| ratio | 割合負担 |

