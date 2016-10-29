#### 5-8. 手術記録

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleSurgery | /mml/api/v1/surgery |


```JavaScript
// 手術記録
var simpleSurgery = {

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
    content: [simpleSurgery]                            // content: [simpleSurgery]
};

// POST
post('/mml/api/v1/simpleSurgery', simpleComposition);

```
