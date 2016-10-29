#### 5-11. 報告書

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleReport | /mml/api/v1/report |


```JavaScript
// 報告書
var simpleReport = {
    context: {},                                        // 報告書ヘッダー情報
    body: {}                                            // 報告書本文情報
};

// 報告書のコンテキスト
var context = {
    performTime: '2008-08-23T00:00:00',                 // 検査実施日時 required
    reportTime: '2008-08-23T00:00:00',                  // 報告日時 required
    reportStatus: '最終報告',                            // 報告状態
    statusCode: 'final',                                // mid 検査中 final 最終報告 required
    testClass: 'CT 検査',                                // 報告書種別
    testClassCode: 'ctscan',                            // MML0033 required
    organ: '腹部',                                        // 臓器 ?
    consultFrom: {
        facility: '山下病院',                                   // 依頼者情報 ?
        facilityCode: '1.2.840.114319.5.1000.1.26.1',
        // department: '第一外科',                                 // 依頼診療科 ?
        // departmentCode: '01',
        // departmentCodeId: 'facility',
        client: '高松 愛海',                                     // 依頼者 ?
        clientCode: '12',
        clientCodeId: 'facility'
    },
    perform: {                                              // 実施者情報
        facility: '山下病院',                                   // 実施施設
        facilityCode: '1.2.840.114319.5.1000.1.26.1',                               // required
        // department: '放射線科',                                 // 実施診療科 ?
        // departmentCode: '30',
        // departmentCodeId: 'MML0028',
        performer: '緒方 誠也',                                  // 実施者
        performerCode: '51',
        performerCodeId: 'facility'                              // required
    }
};
simpleReport.context = context;

// 報告書本体
var body = {                                            // 報告書本文情報
    chiefComplaints: 'nothing in particular HCC',                                    // 主訴 ?
    testPurpose: '(CT scanning)I would like to ask for evaluation after treatment. On March 28, 2002, SMANCS was injected at S5 and S8.On April 8, 19, June 22, and July 2, RFAwas performed.It was confirmed that viable lesion was left.On July 17, PEIT was performed under CT guide.On August 1 and August 16, TACE was performed.',                                        // 検査目的 ?
    testDx: 'HCC, post TACE',                                             // 検査診断 ?
    testNotes: {                                            // 検査所見記載 ?
        value: 'Around hepatic anterior post TACE lipiodolaccumulation was observed.Since abnormal enhancement and lipiodol accumulation exist as a result of the treatment, it is hard to evaluate whether there is viability or not, but there is a possibility of a lesion because nodular pigment is partially found. Follow-up evaluation is appreciated. An obvious new lesioncan not be pointed out.',
        extRef: [imageExtRef()]
    }
};
simpleReport.body = body;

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
