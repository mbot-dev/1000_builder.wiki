#### 5-3. 診断履歴

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleRegisteredDiagnosis | /mml/api/v1/registeredDiagnosis |

 * １病名１コンポジション

```JavaScript

// 疾患開始日
var dateOfOnset = '2016-07-01';


// 疾患終了日
var dateOfRemission = '2016-11-01';


// 診断履歴
var simpleDiagnosis = {
    diagnosis: 'colon carcinoid',                       // 疾患名
    code: 'C189-.006',                                  // 疾患コード
    system: 'ICD10',                                    // 疾患コード体系名
    category: 'mainDiagnosis',                          // 診断の分類　? MML0012からMML0015を使用
    dateOfOnset: dateOfOnset,                           // 疾患開始日 ? YYYY-MM-DD 形式
    dateOfRemission: dateOfRemission,                   // 疾患終了日 ? YYYY-MM-DD 形式
    outcome: 'fullyRecovered'                           // 転帰 ? MML0016を使用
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
    content: [simpleDiagnosis]                          // content: [simpleDiagnosis]
};

// POST
post('/mml/api/v1/registeredDiagnosis', simpleDiagnosis);

```
