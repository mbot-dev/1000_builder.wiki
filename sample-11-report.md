#### 5-11. 報告書

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleReport | /mml/api/v1/report |


```JavaScript

// 報告書
var simpleReport = {
    context: {},                                        // 報告書文脈情報
    body: {}                                            // 報告書本文情報
};


// 報告書のコンテキスト
simpleReport.context = {
    performTime: '2008-08-23T00:00:00',                 // 検査実施日時 required
    reportTime: '2008-08-23T00:00:00',                  // 報告日時 required
    reportStatus: '最終報告',                            // 報告状態
    statusCode: 'final',                                // mid 検査中 final 最終報告 required
    testClass: 'CT スキャン',                            // 報告書種別 MML0033のDescription
    testClassCode: 'ctScan',                            // MML0033 required
    organ: '腹部',                                       // 臓器 ?
    consultFrom: {                                      // 依頼者情報 ?
        facility: '山下病院',                             // 依頼施設 ?                             
        facilityCode: '1.2.840.114319.5.1000.1.26.1',   // 依頼施設コード ?
        client: '高松 愛美',                              // 依頼者 ?
        clientCode: '12',                                // 依頼者コード ?
        clientCodeId: 'facility'                         // 依頼者コードを発番している体系 ? ユーザー指定
    },
    perform: {                                           // 実施者情報
        facility: '山下病院',                             // 実施施設
        facilityCode: '1.2.840.114319.5.1000.1.26.1',    // 実施施設コード required
        performer: '大谷 誠也',                           // 実施者
        performerCode: '51',                             // 実施者コード
        performerCodeId: 'facility'                      // 実施者コードを発番している体系 ? ユーザー指定 required
    }
};


// 報告書本体
simpleReport.body = {                                   // 報告書本文情報
    chiefComplaints: '',                                // 主訴 ?
    testPurpose: '',                                    // 検査目的 ?
    testDx: '',                                         // 検査診断 ?
    testNotes: {}                                       // 検査所見記載 ?
};


// 主訴
simpleReport.body.chiefComplaints = '特になし HCC';


// 検査目的
simpleReport.body.testPurpose = '（CT精査）治療後の評価をお願いします。平成14年3月28日にs5,s8にSMANCS注入を施行。4月8日、19日、6月22日、7月2日 RFA 施行。viableな病変の存在を確認。7月17日 CTガイド下PEIT施行。8月1日、8月16日 TACE 施行。';


// 検査診断
simpleReport.body.testDx = 'HCC, post TACE';


// 検査所見記載
simpleReport.body.testNotes = {
    value: '',
    extRef: []
};
simpleReport.testNotes.value = '肝前区域にTACE後のlipiodol集積を認めます。治療後のvaibilityの有無については治療後の変化に伴うabnormal enhance やlipiodol集積もあり評価困難ですが、一部結節状のソマリもあり残存ありそうです。follow評価下さい。明らかなnew lesionは指摘できません。腹水はありません。';


// 参考画像1  オプション
// jpegをBase64でエンコードして属性base64にセット
var extRef1 = {
    href: '0001.jpg',                                   // ファイル名
    contentType: 'imge/jpeg',                           // MIME type ?
    medicalRole: 'ctScan',                              // 医学的役割 ? MML0033 から
    title: 'plain',                                     // タイトル ?
    base64: fileAsBase64('0001.jpg')                    // Base64
};

// 参考画像2  オプション
// jpegをBase64でエンコードして属性base64にセット
var extRef2 = {
    href: '0002.jpg',                                   // ファイル名
    contentType: 'imge/jpeg',                           // MIME type ?
    medicalRole: 'ctScan',                              // 医学的役割 ? MML0033 から
    title: 'plain',                                     // タイトル ?
    base64: fileAsBase64('0002.jpg')                    // Base64
};
// 配列へ追加する
simpleReport.testNotes.extRef.push(extRef1);
simpleReport.testNotes.extRef.push(extRef2);


// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleReport]                             // content: [simpleReport]
};

// POST
post('/mml/api/v1/report', simpleComposition);

```
