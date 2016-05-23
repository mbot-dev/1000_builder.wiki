#### 患者

```javascript
var simplePatient = {
    id: '',                         // 患者 Id
    idType: '',                     // Id タイプ
    facilityId: '',                 // 医療連携等のために施設に振られているId
    kanjiName: '',                  // 漢字の氏名
    kanaName: '',                   // カナ
    romanName: '',                  // ローマ字
    sex: '',                        // MML0010(女:femail 男:male その他:other 不明:unknown)
    birthday: '',                   // 生年月日
    maritalStatus: '',              // 婚姻状況 MML0011を使用 オプション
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
    id: '',                         // 医師 Id
    idType: '',                     // Id タイプ
    kanjiName: '',                  // 医師名
    prefix: '',                     // 肩書き等 オプション
    degree: '',                     // 学位 オプション
    facilityId: '',                 // 医療連携等のために施設に振られているId
    facilityIdType: '',             // 上記施設IDを発番している体系 MML0027(ca|insurance|monbusho|JMARI|OID)から選ぶ
    facilityName: '',               // 施設名
    facilityZipCode: '',            // 施設郵便番号
    facilityAddress: '',            // 施設住所
    facilityPhone: '',              // 施設電話番号
    departmentId: '',               // 医科用:MML0028 歯科用:MML0030 から選ぶ
    departmentIdType: '',           // 医科用の診療科コード:medical 歯科用の診療科コード:dental を指定 MML0029(medical|dental|facility)から選ぶ
    departmentName: '',             // 診療科名
    license: ''                     // 医療資格 MML0026から選ぶ
};
```

#### 処方

```javascript
var simplePrescription = {
    medication: [
        {
            issuedTo: '',
            medicine: '',                       // 処方薬
            medicineCode: '',                   // 処方薬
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
    registId: '',                           // 検査Id
    registTime: '',                         // 受付日時
    reportTime: '',                         // 報告日時
    reportStatusCode: '',                   // 報告状態 コード  mmlLb0001
    reportStatusName: '',                   // 報告状態
    codeSystem: '',                         // 検査コード体系名
    facilityName: '',                       // 検査依頼施設
    facilityId: '',                         // 検査依頼施設
    facilityIdType: '',                     // 検査依頼施設
    labCenter: {
        id: '',                             // 検査会社代表の個人 Id
        idType: '',                         // Id タイプ
        kanjiName: '',                      // 検査実施施設の代表
        facilityId: '',                     // 施設 Id
        facilityIdType: '',                 // 施設 Id のタイプ MML0027
        facilityName: '',                   // 検査実施会社の名称
        facilityZipCode: '',                // 検査実施会社の郵便番号
        facilityAddress: '',                // 検査実施会社の住所
        facilityPhone: '',                  // 検査実施会社の電話
        license: ''                         // MML0026
    },
    testItem: []
};
// テスト項目と結果値
var simpleItem = {
    spcCode: '',                        // 検体コード
    spcName: '',                        // 検体名
    testCode: '',                       // テスト項目コード
    testName: '',                       // テスト項目名
    testResult: '',                     // 結果値
    unit: '',                           // 単位
    low: '',                            // 下限値
    up: '',                             // 上限値
    out: '',                            // フラグ
    memoCode: '',                       // メモコード
    memo: ''                            // メモ
};
```

#### 病名

```javascript
var simpleDiagnosis = {
    diagnosis: '',                      // 傷病名
    code: '',                           // コード
    system: '',                         // コード体系
    category: '',                       // カテゴリー　MML0012 ~ MML0015 から選ぶ
    startDate: '',                      // 開始日　YYYY-MM-DD
    endDate: '',                        // 終了日　YYYY-MM-DD
    outcome: ''                         // 転帰　MML0016 から選ぶ
};
```

### docInfo simpleModule simpleMML

```javascript
// simpleModule
var simpleModule = {
    docInfo: {                          // docInfo
        contentModuleType: '',          // モジュールタイプ
        uuid: '',                       // UUIDを発行
        confirmDate: '',                // 確定日時 YYYY-MM-DDTHH:mm:ss
    },
    data: [simplePrescription | simpleLabTest | simpleDignosis]
};

// simpleMML
var simpleMML = {
    patient: simplePatient,
    creator: simpleCreator,
    content: [simpleModule]
};
```
