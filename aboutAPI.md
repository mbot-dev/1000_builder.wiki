### MML 4 アップコンバータとは

電子カルテなどの医療情報システムに簡単なAPIを提供し、千年カルテが必要とするMML4.0形式のデータを生成するAPIサーバー。  


### API を使用するメリット

 * MMLを直接サポートする場合に比べ、開発の時間を大幅に短縮できる。
 * 千年カルテに固有なデータ設定が隠蔽されているため、医療情報自体に集中できる。
 * MML/openEHR の理解に役立つ（APIはMMLのXMLスキーマから導出されたものである）。

### API の概要

 * APIのスタイルとしてはREST、データ形式としてはJSONを使用。
 * APIは情報の種類に応じて17種類が定義されている。
 * APIは保護されており、コールするにはアクセス・トークンの取得が必要である。


### 具体例

例として患者の処方データを千年カルテに送信する場合を説明する。処方された時は次のような情報が存在する。

 * 対象患者、医師、処方箋、カルテ（確定日時）

このデータを次の手順で送信する。

 1. 対象患者や医師をJSON形式のデータで表す。（JSONの構造はAPIで定義されている）
 2. アクセス権を設定する。
 3. これらを後述のコンポジション（情報のコンテナ）にセットする。
 4. アクセス・トークンを取得する。（仕様は後述）
 5. コンポジションをエンドポイントにPOSTする。

以下、JavaScriptによるサンプルコードを示す。また氏名は[なんちゃって個人情報](http://kazina.com/dummy/)を使用している。

#### 1. 対象となる情報をJSONで表す
```JavaScript

// 対象患者
var simplePatient = {
    id: '0516',                                        // 患者ID（病院内で発番されているID）
    facilityId: '1.2.840.114319.5.1000.1.26.1',        // 病院のID（プロジェクトから指定される）
    kanjiName: '宮田 奈々',                             // 漢字の氏名
    kanaName: 'ミヤタ ナナ',                             // カナの氏名
    gender: 'female',                                  // 性別 (女:female 男:male その他:other 不明:unknown)
    dateOfBirth: '1994-11-26'                          // 生年月日 YYYY-MM-DD 形式
};

// 医師
var simpleCreator = {
    id: '201605',                                      // 医師のID（病院内で発番されているID）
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
        dose: 1,                                       // 数量
        doseUnit: 'g',                                 // 単位
        frequencyPerDay: 2,                            // 1日の内服回 数総量のみが記載される外用剤などの場合には省略可（オプション）
        startDate: '2016-11-01',                       // 服薬開始日 YYYY-MM-DD（オプション）
        duration: 'P30D',                              // 30日分 P数値D で記述する（オプション）
        instruction: '内服2回 朝夜食後に'                 // 用法（オプション）
    }]                            
};
```

#### 2. アクセス権設定
 * アクセス権とは、千年カルテに送信されたデータの、参照、修正、削除権限のことである。
 * 権限は、患者、診察した病院、診療歴のある病院（患者が受診したことのある病院）について設定する。

```JavaScript
var simpleRight = {
    patient: 'read',                                    // 患者は参照できる
    creator: 'all',                                     // 診察した病院は全ての権限を有する
    experience: 'read'                                  // 診療歴のある病院は参照できる
};
```

#### 3. コンポジションにセットする
 * コンポジションは情報のコンテナの役目を担う。＊）

```JavaScript
var simpleComposition = {                               // POSTする際のコンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: '570818C7-E921-469E-802C-3EE03DDD3EAB',   // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: '2016-11-01',                      // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simplePrescription]                       // content: 処方せんで臨床データを表す
};
```
* コンポジションは、文脈情報（context）と臨床データ（content）からなる。
* 文脈（context)には対象患者と医師をセットする。また次の情報が必要である。
 - コンポジションを一意に識別するための uuid
 - 対象患者のカルテが確定された日時 confirmDate
* 臨床データ（content)に処方箋をセットする

＊）コンポジションはMML/openEHRのトップ構造である。

###### 重要
UUIDはデータの修正や削除の場合も必要になる。そのためAPIを使用するアプリケーション側で、データベースに保存する等の管理が必要である。  


#### 4. アクセス・トークンを取得する
 * APIは保護されており、有効なアクセス・トークンを持つリクエストのみが通過できる。
 * プロジェクトから支給されたConsumer KeyとSecret keyでHTTP Basic認証を受ける。
 * その時、ボディに grant_type=client_credentials をBase64でエンコードした値をセットしてリクエストする。
 * 認証に成功するとアクセス・トークンが発行される。これを保存し、次のPOSTで使用する。


#### 5. POST
 * 取得したアクセス・トークンをHTTPヘッダーにセットする。
 * コンポジションをAPIが規定するエンドポイントにPOSTする。
 * アクセス・トークンは有効期間が設定されている。そのため、
  - 有効期間が切れるまでは同じトークンを使用できる。
  - トークンが失効した場合は再度取得してPOSTする。
  - トークンの失効は、POSTが失敗した時のHTTP Statusコードで判定する。


4と4のサンプルコード  
```JavaScript
// Access Tokenを保存しておくグローバル変数
var accessToken = null;

// Access Tokenが失効するとPOSTに失敗する。
// 再取得後にPOSTするためにコンポジヨンを保存しておくキュー（配列等）
var queue = [];

//------------------------------------------------------------------
// #3 アクセス・トークンを取得する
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
//------------------------------------------------------------------
// #4 simpleCompositionをポストする
// url: APIのエンドポイント　例）処方の場合 /mml/api/v1/prescription
//------------------------------------------------------------------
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

### 開発手順

プロジェクトから支給されるもの
 * 開発用のAPIサーバー
 * Consumer Key と Secret Key
 * 質問の受付場所 Git Hub の Issue Tracker（予定）


方針決定
 * API一覧（後述）を参考にし、電子カルテからどの情報を千年カルテに送信するかを決定する。


アクセス権設定
 * 病院の方針に基づき、情報の種類（病名、処方、報告書...）毎にアクセス件を設定する。


プログラミング
 * APIのJSONデータを生成できるようにする。
 * コンポジジョン単位にUUIDを生成しデータベース等で管理する。（次項の修正と削除で必要）
 * POST手順を組み込む。
 * 開発用に提供されたサーバーで生成されたMMLのValidation Checkを行う。


送信した診療データ（コンポジション）が修正された場合  
 * 修正されたデータでコンポジションを再度送信する。
 * その際、コンテキストの UUID は修正前のものを使用する。
 * HTTPメソッドはPOSTとする。（PUTではない、またURLは同じ）


送信した診療データ（コンポジション）を削除する場合
 * コンポジションのコンテント属性は設定しない。（content属性に空白を含めて値をセットしない）
 * コンテキストの UUID に削除対象のものを使用する。
 * HTTPメソッドはDELETEとする。（URLは同じ）   


### アクセス・トークン

###### 取得方法
| 項目 | 値 |
| -------- | --------- |
| 取得先URL | /mml/api/v1/oauth2/token |
| メソッド | POST |
| Authorization ヘッダー | base64(consumerKey:secret) |
| ボディ | base64(grant_type=client_credentials) |


###### レスポンス  
| HTTP Status | 状況 | 戻り値・原因 |
| ----- | ----------- | ------------ |
| 200 | 成功 | 戻り値 {token_type: 'bearer', access_token: トークン値, expires_in: '有効期間秒'} |
| 400 | 失敗 | 原因 Authorizationヘッダーの誤り、 Content-typeの誤り、ボディにbase64(grant_type=client_credentials)がセットされていない |
| 401 | 失敗 | 原因 consumerKey または secretの誤り |


###### トークンの諸元  
| 対象 | 仕様 | 備考 |
| ----- | ----------- | --------- |
| 認証とアクセス方法 | RFC6749 | Client Credentials Grant flow of the OAuth 2 specification |
| トークンのタイプ | RFC7516 | JWE (JSON Web Encryption ) 暗号化 AES/256/GCM モード direct |
| ペイロード | - | 発行日時、有効期間、アプリケーション情報 |


### API一覧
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
| 透析記録 | 開発中 | /mml/api/v1/hemodialysis |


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
