#### 患者

```javascript
var simplePatient = {
    id: '',                                 // 患者ID
    idType: '',                             // IDのタイプ MML0024 を使用する
    facilityId: '',                         // 医療連携用の施設（患者がかかっている病院）IDでプロジェクトから指定される
    kanjiName: '',                          // 漢字の氏名（氏名は漢字、カナ、ローマ字のどれか一つ必須）
    kanaName: '',                           // カナの氏名（同上）
    romanName: '',                          // ローマ字の氏名（同上）
    gender: '',                             // 性別 MML0010を使用 (女:female 男:male その他:other 不明:unknown)
    dateOfBirth: '',                        // 生年月日 YYYY-MM-DD 形式
    maritalStatus: '',                      // 婚姻状況 MML0011を使用（オプション）
    nationality: '',                        // 国籍（オプション）
    postalCode: '',                         // 郵便番号（オプション）
    address: '',                            // 住所（オプション）
    telephone: '',                          // 電話番号（オプション）
    mobile: '',                             // モバイル（オプション）
    email: ''                               // 電子メール（オプション）
};

```

#### 記載者

```javascript
var simpleCreator = {
    id: '',                                 // 医師ID
    idType: '',                             // IDのタイプ MML0024 を使用する
    kanjiName: '',                          // 医師名（kanjiName、kanaName、romanNameのどれか一つ必須）
    prefix: '',                             // 肩書き等（オプション）
    degree: '',                             // 学位（オプション）
    facilityId: '',                         // 医療連携用の施設ID プロジェクトから指定される
    facilityIdType: '',                     // 上記施設IDを発番している体系 MML0027を使用（ca|insurance|monbusho|JMARI|OID)
    facilityName: '',                       // 施設名
    facilityZipCode: '',                    // 施設郵便番号
    facilityAddress: '',                    // 施設住所
    facilityPhone: '',                      // 施設電話番号
    departmentId: '',                       // 医科用の場合は MML0028、歯科用の場合は MML0030 から選ぶ（オプション）
    departmentIdType: '',                   // 医科用の診療科コードの場合はmedicalを、歯科用の診療科コードの場合はdentalを指定するMML0029(medical|dental|facility)から選ぶ（オプション）
    departmentName: '',                     // 診療科名（オプション）
    license: ''                             // 医療資格 MML0026を使用（オプション）
};

```

#### 処方

```javascript
var simplePrescription = {
    contentType: 'Medication'                   // Medication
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

#### 注射

```javascript
var simpleInjection = {
    contentType: 'Injection'                    // Injection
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

#### 検体検査

```javascript
var simpleTest = {
    contentType: 'Laboratory Report'            // Laboratory Report
    context: {                                  // 検査を実施した時の文脈
        issuedId: '',                           // 検査依頼ID
        issuedTime: '',                         // 受付日時 YYYY-MM-DDTHH:mm:ss 形式
        resultIssued: '',                       // 報告日時 YYYY-MM-DDTHH:mm:ss 形式
        resultStatus: '',                       // 報告状態 最終報告または検査中
        resultStatusCode: '',                   // 報告状態コード  検査中:mid  最終報告:final
        codeSystem: '',                         // 検査コード体系名
        facilityName: '',                       // 検査依頼施設名称
        facilityId: '',                         // 検査依頼施設ID
        facilityIdType: '',                     // 検査依頼施設IDタイプ
        laboratory: {                           // 検査実施施設の情報
            id: '',                             // 施設で発番している代表のID
            idType: '',                         // 施設で付番されているIDであることを示す
            kanjiName: '',                      // 施設の代表（kanjiName、kanaName、romanNameのどれか一つは必須）代表とは?
            facilityId: '',                     // 施設のID プロジェクトから指定
            facilityIdType: '',                 // MML0027を使用 プロジェクトから指定
            facilityName: '',                   // 施設の名称
            facilityZipCode: '',                // 施設の郵便番号
            facilityAddress: '',                // 施設の住所
            facilityPhone: '',                  // 施設の電話
            license: ''                         // MML0026を使用（オプション）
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
    unit: '',                                   // 単位
    low: '',                                    // 下限値
    up: '',                                     // 上限値
    out: '',                                    // フラグ
    memoCode: '',                               // メモコード
    memo: ''                                    // メモ
};
```

#### 病名

```javascript
var simpleDiagnosis = {
    contentType: '',                            // Medical Diagnosis
    diagnosis: '',                              // 疾患名
    code: '',                                   // 疾患コード
    system: '',                                 // 疾患コード体系名
    category: '',                               // 診断の分類　MML0012からMML0015を使用（オプション）
    dateOfOnset: '',                            // 疾患開始日 YYYY-MM-DD 形式（オプション）
    dateOfRemission: '',                        // 疾患終了日 YYYY-MM-DD 形式（オプション）
    outcome: ''                                 // 転帰 MML0016を使用（オプション）
};
```

#### バイタルサイン

```javascript
var simpleVitalSign = {
    contentType: 'Vital Sign',                  // contentTypeをVital Signにする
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

### SimpleComposition

```javascript
var simpleComposition = {                       // POSTする simpleComposition
    context: {                                  // context: 確定時の文脈
        uuid: uid,                              // UUID
        confirmDate: confirmDate,               // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                 // 対象患者
        creator: simpleCreator                  // 担当/責任医師
    },
    content: [simplePrescription etc.]          // content: 臨床データで上記のsimplePrescriptionからsimpleVitalSignまでのうちの一つ
};
```

### POST手順

 * プロジェクトから支給された consumer key とsecret で Access Token を取得する
 * Access Token を Authorization Headerにセットして HTTP POST を実行する
 * Access Token には有効期間が設定されているので失効したら再度取得から行う

下記に JavaScript でのサンプルコードを示す。

```javascript
// Access Token
var accessToken = null;

// PostできなかったSimpleCompositionを保存しておくQueue
var queue = [];
//------------------------------------------------------------------
// Client Credentials Grant flow of the OAuth 2 specification
// https://tools.ietf.org/html/rfc6749#section-4.4
// Must use HTTPS endpoints in production
// consumer key and secret below are invalid in production stage
//------------------------------------------------------------------
var getAccessToken = function () {
    var xhr = new XMLHttpRequest();

    // プロジェクトから支給された consumer key（デモ用）
    var consumerKey = '2a1ecdd5-a1ec-4226-aaac-e42b8d602c1e';

    // プロジェクトから支給された secret（デモ用）
    var secret = '5dbe45c15f68209ff401e1e218639c25e86067bb7d11438d9ca343681b1cc141';

    // 上記二つをコロンで連結し base64 でエンコードする
    var base64 = btoa(consumerKey + ':'　+　secret);

    // ポスト先は /oauth2/token
    xhr.open('POST', '/oauth2/token', true);

    // 認証用の HTTP Header をセットする
    xhr.setRequestHeader('Authorization', 'Basic ' + base64);

    // Content type は application/x-www-form-urlencoded
    xhr.setRequestHeader('Content-type', 'application/x-www-form-urlencoded;charset=utf-8');

    // ポストするデータは grant_type=client_credentials で URL エンコードする
    var postString = encodeURI('grant_type=client_credentials');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {
        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status === 200 ) {
                // HTTP Status が 200 で正常取得できた場合
                // レスポンステキストをパースしてJSONに変換する
                // 結果は {token_type: 'bearer', access_token: 'token', expires_in: ''有効期間秒''}
                var parsed = JSON.parse(xhr.responseText);
                if (parsed.token_type === 'bearer' && parsed.hasOwnProperty('access_token')) {
                    // token_type が 'bearer' であることを確認しaccessTokenへ保存
                    accessToken = parsed.access_token;

                    // queueに残っているsimpleCompositionをPOSTする
                    while (queue.length > 0) {
                        var simple = queue.shift(); // 先頭から取り出す
                        post(simple);
                    }

                } else {
                    var e = new Error('Unexpected server response');
                    alert(e);
                }
            } else {
                // status !== 200 の原因
                // consumerKey または secretの誤り
                // Authorization ヘッダーの誤り
                // Content-typeの誤り
                // grant_type=client_credentials がセットされていない
                // 戻り値 {error: invalid_request(400) | invalid_client(401)}
                var err = JSON.parse(xhr.responseText);
                alert(new Error(err.error + ' ' + xhr.status));
            }
        }
    }
    xhr.send(postString);
};
//------------------------------------------------------------------
// simpleCompositionをポストする
//------------------------------------------------------------------
var post = function (simpleComposition) {
    var xhr = new XMLHttpRequest();

    // ポスト先 /1000/simple/v1
    xhr.open('POST', '/1000/simple/v1', true);

    // Authorizationヘッダーを Bearer accessToken にセットする
    xhr.setRequestHeader('Authorization', 'Bearer ' + accessToken);

    // contentType = json
    xhr.setRequestHeader('Content-type', 'application/json');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {
        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status > 199 && xhr.status < 300) {
                // response = 200, responseからJSONを生成する
                var parsed = JSON.parse(xhr.responseText);
                // paresed.mml が結果の MML4.0
                alert(parsed.mml);

            } else if (xhr.status > 399 && xhr.status < 500) {
                // status = 400 | 401 | 403 の原因
                // access tokenが失効しているか不正な場合
                // Authorization に Bearer token がセットされていない
                // ポストするsimpleCompositionを一旦 Queue に保存する
                queue.push(simpleComposition);

                // Tokenを再取得する
                // 成功すると保存した simpleCompositionが再度POSTされる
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

#### MML0010 Sex（性別）

| Value | Description |
| ----- | ----------- |
| female | Female |
| mail | Male |
| other | Other |
| unknown | Unknown |


#### MML0011　Marital Status (婚姻状態，HL7table0002準拠)

| Value | Description |
| ----- | ----------- |
| separated | Separated |
| divorced | Divorced |
| married | Married |
| single | Single |
| widowed | Widowed |


#### MML0012　Diagnosis category 1

| Value | Description |
| ----- | ----------- |
| mainDiagnosis | 主病名 |
| complication | 合併 (併存) 症 |
| drg | 診断群名 (DRG) |


#### MML0013　Diagnosis category 2

| Value | Description |
| ----- | ----------- |
| academicDiagnosis | 学術診断名 |
| claimingDiagnosis | 医事病名 |


#### MML0014　Diagnosis category 3

| Value | Description |
| ----- | ----------- |
| clinicalDiagnosis | 臨床診断名 |
| pathologicalDiagnosis | 病理診断名 |
| laboratoryDiagnosis | 検査診断名 |
| operativeDiagnosis | 手術診断名 |
| preOperativeDiagnosis | 術前診断名 |
| intraOperativeDiagnosis | 術中診断名 |
| postOperativeDiagnosis | 術後診断名 |


#### MML0015　Diagnosis category 4

| Value | Description |
| ----- | ----------- |
| confirmedDiagnosis | 確定診断 |
| suspectedDiagnosis | 疑い病名 |


#### MML0016　Outcome (転帰)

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


#### MML0024　ID type (ID区分)

| Value | Description |
| ----- | ----------- |
| national | 全国統一ID |
| local | 地域ID |
| facility | 施設内ID |


#### MML0026　Creator license code (記録者分類および医療資格コード)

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


#### MML0027　Facility ID type (施設ID区分)

| Value | Description |
| ----- | ----------- |
| ca | 認証局 (Certification Authority) 発行ID |
| insurance | 保険医療機関コード |
| monbusho | 文部省大学附属病院施設区分 |
| JMARI | 日本医師会総合政策研究機構コード |
| OID | Object Identifier識別子による施設識別 |


#### MML0028　Medical Department ID type (医科診療科コード)

| Value | Description | Value | Description |
| ----- | ----------- | ----- | ----------- |
| 01 | 内科 | 20 | ひ尿器科 |
| 02 | 精神科 | 21 | 性病科 |
| 03 | 神経科 | 22 | こう門科 |
| 04 | 神経内科 | 23 | 産婦人科 |
| 05 | 呼吸器科 | 24 | 産科 |
| 06 | 消化器科 | 25 | 婦人科 |
| 07 | 胃腸科 | 26 | 眼科 |
| 08 | 循環器科 | 27 | 耳鼻いんこう科 |
| 09 | 小児科 | 28 | 気管食道科 |
| 10 | 外科 | 29 | 理学診療科 |
| 11 | 整形外科 | 30 | 放射線科 |
| 12 | 形成外科 | 31 | 麻酔科 |
| 13 | 美容外科 | 32 | 人工透析科 |
| 14 | 脳神経外科 | 33 | 心療内科 |
| 15 | 呼吸器外科 | 34 | アレルギー |
| 16 | 心臓血管外科 | 35 | リウマチ |
| 17 | 小児外科 | 36 | リハビリ |
| 18 | 皮膚ひ尿器科 | A1 | 鍼灸 |
| 19 | 皮膚 |  |  |


#### MML0029　Department ID type

| Value | Description |
| ----- | ----------- |
| medical | 医科診療科コード (MML0028参照) |
| dental | 歯科診療科コード (MML0030参照) |
| facility | 施設内 (ユーザー定義) 診療科コード |


#### MML0030　Dental Department ID type (歯科診療科コード)

| Value | Description |
| ----- | ----------- |
| 01 | 歯科 |
| 02 | 小児歯科 |
| 03 | 矯正歯科 |
| 04 | 歯科口腔外科 |
