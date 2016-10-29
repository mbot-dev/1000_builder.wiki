#### 5-0. サンプルプログラム 共通操作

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
