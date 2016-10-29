#### 5-14. 体温表

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleFlowSheet | /mml/api/v1/flowsheet |


```JavaScript
// 体温表
var simpleFlowSheet = {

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
    content: [simpleFlowSheet]                          // content: [simpleFlowSheet]
};

// POST
post('/mml/api/v1/flowsheet', simpleComposition);

```
