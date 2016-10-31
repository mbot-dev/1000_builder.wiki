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
