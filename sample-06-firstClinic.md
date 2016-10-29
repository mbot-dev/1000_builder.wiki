#### 5-6. 初診時特有情報

| データ形式 | エンドポイント |
| -------- | ------------ |
| simpleFirstClinic | /mml/api/v1/firstClinic |


```JavaScript
// 初診時特有情報
var firstClinic = {
    familyHistory: [],                                      // 家族歴情報 ? [familyHistoryItem]
    childhood: {},                                          // 小児期情報 ?
    pastHistory: [],                                        // 既往歴情報 ? [pastHistoryItem]
    chiefComplaints: '頭痛',                                 // 主訴 ?
    presentIllnessNotes: '2週間前より一日に数回側頭部から頭頂部にかけてのずきずきする痛みがあり。' // 現病歴自由記載 ?
};

// 家族歴項目
var familyHistoryItem = {
    relation: 'motherInLaw',                                // 続柄コード MML0020
    simpleDiagnosis: {
        diagnosis: 'gastric cancer',                        // 疾患名
        code: 'C169-.007',                                  // 疾患コード
        system: 'ICD10',                                    // 疾患コード体系名
        dateOfRemission: '1989-08-25',                      // 疾患終了日 YYYY-MM-DD 形式（オプション）
        outcome: 'died'                                     // 転帰 MML0016を使用（オプション）
    },
    age: 'P40Y'                                             // 家族の疾患時年齢 ?
};
firstClinic.familyHistory.push(familyHistoryItem);

// 小児期情報
var childhood = {                                           // 出生時情報
    birthInfo: {
        deliveryWeeks: 'P40W',                              // 分娩時週数 ? PnW
        deliveryMethod: 'cesarean section',                 // 分娩方法 ?
        bodyWeight: '3270',                                 // 出生時体重 ? g
        bodyHeight: '50'                                    // 出生時身長 ? cm
    },
    vaccination: []                                         // 予防接種情報 ? [vaccinationItem]
};

// 予防接種項目
var vaccinationItem1 = {
    vaccine: 'polio',                                       // 接種ワクチン名
    injected: 'true',                                       // 実施状態．true：ワクチン接種，false：接種せず
    age: 'P6M',                                             // 接種時年齢 ? PnYnM 1歳6ヶ月=P1Y6M
    memo: 'first administration'                            // 実施時メモ ?
};
// 予防接種項目
var vaccinationItem2 = {
    vaccine: 'polio',                                       // 接種ワクチン名
    injected: 'true',                                       // 実施状態．true：ワクチン接種，false：接種せず
    age: 'P1Y6M',                                           // 接種時年齢 ? PnYnM 1歳6ヶ月=P1Y6M
    memo: 'second administration'                           // 実施時メモ ?
};
childhood.vaccination.push(vaccinationItem1);
childhood.vaccination.push(vaccinationItem2);
firstClinic.childhood = childhood;

// 既往歴項目
var pastHistoryItem1 = {
    timeExpression: '6 years old',                          // 時間表現
    eventExpression: 'appendectomy'                         // 時間表現に対応するイベント表現 ? [string]
};
// 既往歴項目
var pastHistoryItem2 = {
    timeExpression: '5 years ago (1994)',                   // 時間表現
    eventExpression: 'hypertension'                         // 時間表現に対応するイベント表現 ? [string]
};
firstClinic.pastHistory.push(pastHistoryItem1);
firstClinic.pastHistory.push(pastHistoryItem2);

// コンポジション
var simpleComposition = {                               // コンテナ
    context: {                                          // context: 処方箋が発行された時の文脈となる情報
        uuid: uuid,                                     // コンポジションを一意に識別するための UUID（値は例）
        confirmDate: confirmDate,                       // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                         // 対象患者
        creator: simpleCreator,                         // 担当医師
        accessRight: simpleRight                        // アクセス権
    },
    content: [simpleFirstClinic]                        // content: [simpleFirstClinic]
};

// POST
post('/mml/api/v1/firstClinic', simpleComposition);

```
