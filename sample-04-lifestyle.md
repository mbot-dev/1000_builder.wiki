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
