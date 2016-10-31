#### 5-13. バイタルサイン

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleVitalSign | /mml/api/v1/vitalsign |


```JavaScript

// バイタルサイン
var simpleVitalSign = {
    context: {                                              // バイタルサインが計測された時のコンテキスト（オプション）
        observer: '花田 綾子',                               // バイタルサインを計測した人（オプション）
    },
    item: [],                                               // 計測項目の配列
    observedTime: '2016-11-01:T14:16:30',                   // バイタルサインを観察した時間 YYYY-MM-DDTHH:mm:ss 形式
    protocol: {                                             // バイタルサインの測定方法を記載する親エレメント（オプション）
        position: 'sitting',                                // バイタルサインを測定した時の体位 mmlVs03を使用（オプション）
        device: 'Apple Watch',                              // バイタルサインの測定に使用した機材、デバイス。聴診器、水銀柱血圧計、機械式血圧計、動脈内プローベなど。（オプション）
        bodyLocation: '右腕'                                 // バイタルサインを測定した身体の部位。右上腕、左下腿など（オプション）
    }
};


// 収縮期血圧
simpleVitalSign.item.push({
    itemName: 'Systolic blood pressure',                    // バイタルサイン項目 mmlVs01を使用
    numValue: 135,                                          // 値
    unit: 'mmHg'                                            // 単位 mmlVs02を使用
});
// 拡張期血圧
simpleVitalSign.item.push({
    itemName: 'Diastolic blood pressure',                   // バイタルサイン項目 mmlVs01を使用
    numValue: 80,                                           // 値
    unit: 'mmHg'                                            // 単位 mmlVs02を使用
});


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
