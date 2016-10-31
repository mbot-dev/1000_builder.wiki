#### 5-7. 経過記録

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleProgressCourse | /mml/api/v1/progressCourse |


```JavaScript
// 経過記録
var simpleProgressCourse = {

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
    content: [simpleLifestyle]                          // content: [simpleProgressCourse]
};

// POST
post('/mml/api/v1/progressCourse', simpleProgressCourse);

```
