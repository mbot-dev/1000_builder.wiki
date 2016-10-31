#### 5-10. 検歴情報

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleTest | /mml/api/v1/test |


```JavaScript

// 検歴情報
var simpleTest = {
    context: {
        issuedId: uuid,                                  // 検査依頼ID
        issuedTime: '2016-11-01T10:00:00',               // 受付日時 YYYY-MM-DDTHH:mm:ss 形式
        resultIssued: '2016-11-01T18:00:00',             // 報告日時 YYYY-MM-DDTHH:mm:ss 形式
        resultStatus: '最終報告',                         // 報告状態 最終報告または検査中
        resultStatusCode: 'final',                       // 報告状態コード  検査中:mid  最終報告:final
        codeSystem: 'YBS_2016',                          // 検査コード体系名
        facilityId: simpleCreator.facilityId,            // 検査依頼施設ID
        facilityIdType: 'facility',                      // 検査依頼施設ID体系
        facilityName: simpleCreator.facilityName,        // 検査依頼施設名称
        laboratory: {                                    // 検査実施施設の情報
            id: '303030',                                // 施設で発番している代表のID
            idType: 'facility',                          // 施設で付番されているIDであることを示す
            kanjiName: '石山 由美子',                      // 施設の代表（kanjiName、kanaName、romanNameのどれか一つは必須）代表とは?
            facilityId: '1.2.3.4.5.6.7890.1.2',          // 施設のID プロジェクトから指定
            facilityIdType: 'facility',                  // 施設ID体系
            facilityName: 'ベイサイド・ラボ',               // 施設の名称
            facilityZipCode: '231-0000',                 // 施設の郵便番号
            facilityAddress: '横浜市中区スタジアム付近 1-5', // 施設の住所
            facilityPhone: '045-000-0072',               // 施設の電話
            license: 'lab'                               // MML0026を使用（オプション）
        }
    },
    testResult: []                                       // 検査結果 [simpleItem]
};


// 検査結果を追加する
// CSVファイル等から結果を読み込み、simpleItemを生成してtestResult配列へ追加する
for (var i=0; i < numLines; i++) {
    var simpleItem = {
        spcCode: '',                                // 検体コード
        spcName: '',                                // 検体名称
        testCode: '',                               // テスト項目コード
        testName: '',                               // テスト項目名
        testResult: '',                             // 結果値
        unit: '',                                   // 単位 数値の場合は必須
        low: '',                                    // 下限値
        up: '',                                     // 上限値
        out: '',                                    // フラグ
        memoCode: '',                               // メモコード ?
        memo: ''                                    // メモ ?
    };
    // 配列へ追加
    simpleTest.testResult.push(simpleItem);
}


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleTest]                               // content: [simpleTest]
};

// POST
post('/mml/api/v1/test', simpleComposition);

```
