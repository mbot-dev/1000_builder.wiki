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

// アレルギーに関して，特記事項がない場合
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
