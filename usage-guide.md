### 1. API 使用ガイド

例として処方データを千年カルテに送信する場合を説明する。処方箋が発行される状況では次のような情報が存在する。

 * 対象患者、医師、処方箋、カルテ（確定日時）、病院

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
    id: '0516',                                       // 患者ID（病院で発番されているID）
    fullName: '宮田 奈々',                              // 漢字のフルネーム
    kana: 'ミヤタ ナナ',                                // カナのフルネーム
    gender: 'female',                                  // 性別 (女:female 男:male その他:other 不明:unknown)
    dateOfBirth: '1994-11-26',                         // 生年月日 YYYY-MM-DD 形式
    facilityId: '1.2.840.114319.5.1000.1.26.1'         // 病院のID（プロジェクトから指定される）
};

// 医師 => MMLでは creator （記録の確定責任者）と称す
// 病院の情報は creator に組み込んで使用する
var simpleCreator = {
    id: '201605',                                      // 医師のID（病院で発番されているID）
    fullName: '青山 慶二',                              // 漢字の医師名
    license: 'doctor',                                 // 医療資格
    department: {                                      // 診療科情報
        id: '01',                                      // 診療科ID（病院で発番されているID）
        name: '内科'                                    // 診療科名称（病院で決めている名前）
    }
    facility: {                                        // 病院情報
        id: '1.2.840.114319.5.1000.1.26.1',            // 病院のID（プロジェクトから指定される）
        name: 'シルク内科',                              // 病院名
        zipCode: '231-0023',                           // 郵便番号
        address: '横浜市中区山下町1番地 8-9-01',           // 住所
        telephone: '045-571-6572'                      // 電話番号
    }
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
                // paresed.result.mml が結果の MML4.0
                alert(parsed.result.mml);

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
