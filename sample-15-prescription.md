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
