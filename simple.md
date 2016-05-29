#### 患者

```javascript
var simplePatient = {
    id: '',                         // 患者Id
    idType: '',                     // Idタイプ MML0024
    facilityId: '',                 // 医療連携等のために施設に発番ているId
    kanjiName: '',                  // 漢字の氏名
    kanaName: '',                   // カナ
    romanName: '',                  // ローマ字
    sex: '',                        // 性別 MML0010
    birthday: '',                   // 生年月日 YYYY-MM-DD
    maritalStatus: '',              // 婚姻状況 MML0011 オプション
    nationality: '',                // 国籍 オプション
    zipCode: '',                    // 郵便番号
    address: '',                    // 住所
    telephone: '',                  // 電話番号
    mobile: '',                     // モバイル
    email: ''                       // 電子メール オプション
};
```

#### 記載者

```javascript
var simpleCreator = {
    id: '',                         // 医師Id
    idType: '',                     // Idタイプ MML0024
    kanjiName: '',                  // 医師名
    prefix: '',                     // 肩書き等 オプション
    degree: '',                     // 学位 オプション
    facilityId: '',                 // 医療連携のために施設に振られているId
    facilityIdType: '',             // 上記施設IDを発番している体系 MML0027
    facilityName: '',               // 施設名
    facilityZipCode: '',            // 施設郵便番号
    facilityAddress: '',            // 施設住所
    facilityPhone: '',              // 施設電話番号
    departmentId: '',               // 医科用:MML0028 歯科用:MML0030
    departmentIdType: '',           // 診療科コードのタイプ MML0029
    departmentName: '',             // 診療科名
    license: ''                     // 医療資格 MML0026
};
```

#### 処方

```javascript
var simplePrescription = {
    contentModuleType: 'prescription'           // MML公式名称
    medication: [
        {
            issuedTo: '',                       // 院外処方:external 院内処方:internal
            medicine: '',                       // 処方薬
            medicineCode: '',                   // 処方薬コード
            medicineCodeSystem: '',             // コード体系
            dose: 0,                            // 1回の量
            doseUnit: '',                       // 単位
            frequencyPerDay: 0,                 // 1日の内服回数
            startDate: '',                      // 服薬開始日 YYYY-MM-DD
            duration: 7,                        // 服薬期間
            instruction: '',                    // 用法
            PRN: false,                         // 頓用の時: true
            brandSubstitutionPermitted: false,  // ジェネリック可否
            longTerm: false                     // 長期処方の時: true
        },
    ]
};
```

#### 検体検査

```javascript
var simpleTest = {
    contentModuleType: 'test'               // MML公式名称
    registId: '',                           // 検査Id
    registTime: '',                         // 受付日時 YYYY-MM-DDTHH:mm:ss
    reportTime: '',                         // 報告日時 YYYY-MM-DDTHH:mm:ss
    reportStatusCode: '',                   // 報告状態コード 検査中:mid  最終報告:final
    reportStatusName: '',                   // 報告状態
    codeSystem: '',                         // 検査コード体系名
    facilityName: '',                       // 検査依頼施設
    facilityId: '',                         // 検査依頼施設Id
    facilityIdType: '',                     // 検査依頼施設Idタイプ MML0027
    labCenter: {
        id: '',                             // 検査会社代表の個人Id
        idType: '',                         // Idタイプ
        kanjiName: '',                      // 検査実施施設の代表
        facilityId: '',                     // 施設Id
        facilityIdType: '',                 // 施設Id のタイプ MML0027
        facilityName: '',                   // 検査実施会社の名称
        facilityZipCode: '',                // 検査実施会社の郵便番号
        facilityAddress: '',                // 検査実施会社の住所
        facilityPhone: '',                  // 検査実施会社の電話
        license: ''                         // 医療資格 MML0026
    },
    testItem: []
};
// テスト項目と結果値
var simpleItem = {
    spcCode: '',                            // 検体コード
    spcName: '',                            // 検体名
    testCode: '',                           // テスト項目コード
    testName: '',                           // テスト項目名
    testResult: '',                         // 結果値
    unit: '',                               // 単位
    low: '',                                // 下限値
    up: '',                                 // 上限値
    out: '',                                // フラグ
    memoCode: '',                           // メモコード
    memo: ''                                // メモ
};
```

#### 病名

```javascript
var simpleDiagnosis = {
    contentModuleType: 'registeredDiagnosis'    // MML公式名称
    diagnosis: '',                      // 傷病名
    code: '',                           // コード
    system: '',                         // コード体系
    category: '',                       // カテゴリー　MML0012 ~ MML0015
    startDate: '',                      // 開始日　YYYY-MM-DD
    endDate: '',                        // 終了日　YYYY-MM-DD
    outcome: ''                         // 転帰　MML0016
};
```

### simpleMML JSON-RPC 2.0

```javascript
// simpleMML コンテナ
var simpleMML = {
    patient: simplePatient,             // simplePatient
    creator: simpleCreator,             // simpleCreator
    mmlInfo: {                          // 簡単なメタ情報をつける
        uuid: '',                       // UUIDを発行
        confirmDate: '',                // 確定日時 YYYY-MM-DDTHH:mm:ss
    },
    content: [simplePrescription| simpleDiagnosis | simpleTest...]
};

// JSON-RPC 2.0
var jsonRpc2 = {
    jsonrpc: '2.0',                     // must be '2.0'
    method: 'build',                    // method名 'build'
    params: [simpleMML],                // [simpleMML]
    id: ''                              // RPCのId（クライアントで発番）
};

// RPC POST方法は処理系に依存
function rpc () {
    url: 'https://1000-builder/api/v1', // エンドポイント URL               
    contentType: 'application/json',    // MIME contentType
    body: jsonRpc2,                     // body text/binary
    http_method: 'POST'                 // method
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
