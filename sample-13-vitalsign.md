#### 5-13. バイタルサイン

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleVitalSign | /mml/api/v1/vitalsign |


```JavaScript
// バイタルサイン
var simpleVitalSign = {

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
    content: [simpleVitalSign]                          // content: [simpleVitalSign]
};

// POST
post('/mml/api/v1/vitalsign', simpleComposition);

```
