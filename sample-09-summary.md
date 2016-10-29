#### 5-9. 臨床サマリー

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleSummary | /mml/api/v1/summary |


```JavaScript
// 臨床サマリー
var simpleSummary = {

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
    content: [simpleSummary]                            // content: [simpleSummary]
};

// POST
post('/mml/api/v1/summary', simpleComposition);

```
