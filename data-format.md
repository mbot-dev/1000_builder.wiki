### 6. データ形式一覧

#### 記述方法
 * データ構造はJSONで示す。（javaScriptのリテラルで記載）
 * 属性説明の後の記号は下記を意味する。（XMLの出現パラメータに同じ）

| 記号 | 意味 |
| --- | ---- |
| 記号なし | 必須、必ず1回出現 |
| ？ | オプション、0回もしくは1回出現 |
| ＋ | 必須、一回以上出現 |
| ＊ | オプション、0回以上出現 |


#### 属性設定について
 * 患者氏名、診療科コード、医療機関コードの設定方法は9節を参照すること。
 * テーブルから選択する値については一覧を10節に示す。

　以下では医療機関を「施設」として表示する。

#### 医療機関情報
```javascript
var simpleFacility = {
    id: '',                                     // 施設ID プロジェクトから指定される
    name: '',                                   // 施設名
    zipCode: '',                                // 郵便番号
    address: '',                                // 住所
    telephone: ''                               // 電話番号
};
```

#### 診療科情報
```javascript
var simpleDepartment = {
    id: '',                                     // 診療科ID 施設で発番したもの
    name: ''                                    // 診療科名称 施設で決めた名称
};
```

#### 記載者情報
```javascript
var simpleCreator = {
    id: '',                                     // 医師ID（施設で付番されている医師のID）
    fullName: '',                               // 医師名（人名表記に同じ、ただしカナは不要）
    prefix: '',                                 // 肩書き等 ?
    degree: '',                                 // 学位 ?
    facility: simpleFacility,                   // 施設情報
    department: simpleDepartment,               // 診療科情報 ?
    license: ''                                 // 医療資格 MML0026を使用
};
```

#### アクセス権
```javascript
var simpleAccessRight = {
    patient: '',                                // 患者に与えるアクセス権 read | none
    creator: '',                                // 記載者施設に与えるアクセス権 all | none
    experience: ''                              // 診療歴のある施設に与えるアクセス権 read | none
};
```

#### 外部参照
```javascript
var simpleExtRef = {                            // 外部参照 ?
    contentType: '',                            // コンテントタイプ ? MIME形式で指定 ex. image/jpeg application/pdf
    medicalRole: '',                            // 医学的な役割 ? MML0033を使用
    title: '',                                  // タイトル ?
    href: '',                                   // 外部参照の所在 URI ?
    base64: ''                                  // 外部参照がファイルである場合、そのコンテンツをBase64にエンコードした文字列 ?
};
```

#### 患者情報
```javascript
var simplePatient = {
    id: '',                                     // 患者ID（施設で固有に付番されているID）
    fullName: '',                               // 漢字の人名表現
    kana: '',                                   // カナの人名表現（名寄せのため必須）
    gender: '',                                 // 性別 MML0010を使用
    dateOfBirth: '',                            // 生年月日 YYYY-MM-DD 形式
    maritalStatus: '',                          // 婚姻状況 MML0011を使用 ?
    nationality: '',                            // 国籍 ?
    postalCode: '',                             // 郵便番号 ?
    address: '',                                // 住所 ?
    telephone: '',                              // 電話番号 ?
    mobile: '',                                 // モバイル ?
    email: '',                                  // 電子メール ?
    facilityId: '',                             // 千年カルテプロジェクトから指定された施設ID
};
```

#### 健康保険情報
```javascript
// 主保険
var simpleHealthInsurance = {
    countryType: '',                            // 国コード ?
    insuranceClass: '',                         // 保険種別 ?
    insuranceClassCode: '',                     // 保険種別コード ?
    insuranceNumber: '',                        // 健康保険者番号
    clientGroup: '',                            // 被保険者記号
    clientNumber: '',                           // 被保険者番号
    familyClass: '',                            // 本人家族区分．true：本人，false：家族
    startDate: '',                              // 開始日 (交付年月日) YYYY-MM-DD
    expiredDate: '',                            // 有効期限 YYYY-MM-DD
    paymentInRatio: '',                         // 入院時の負担率 ?
    paymentOutRatio: '',                        // 外来時の負担率 ?
    publicInsurance: []                         // 公費負担医療情報 * [publicInsuranceItem]
};

// 公費
var publicInsuranceItem = {
    priority: '',                               // 優先順位
    providerName: '',                           // 公費負担名称 ?
    provider: '',                               // 負担者番号
    recipient: '',                              // 受給者番号
    startDate: '',                              // 開始日 YYYY-MM-DD
    expiredDate: '',                            // 有効期限 YYYY-MM-DD
    paymentRatio: '',                           // 負担率または負担金 ?
    ratioType: ''                               // paymentRatioのタイプ paymentRatioがある時は必須 MML0032
};
```

#### 診断履歴情報
```javascript
var simpleDiagnosis = {
    diagnosis: '',                              // 疾患名
    code: '',                                   // 疾患コード
    system: '',                                 // 疾患コード体系名
    category: '',                               // 診断の分類　MML0012からMML0015を使用 ?
    dateOfOnset: '',                            // 疾患開始日 YYYY-MM-DD 形式 ?
    dateOfRemission: '',                        // 疾患終了日 YYYY-MM-DD 形式 ?
    outcome: ''                                 // 転帰 MML0016を使用 ?
};
```

#### 生活習慣
```javascript
var simpleLifestyle = {
    occupation: '',                             // 職業
    tobacco: '',                                // タバコ
    alcohol: '',                                // アルコール
    other: ''                                   // その他の生活習慣 ?
};
```

#### 基礎的診療情報
```javascript
var simpleBaseClinic = {
    allergy: [],                                // アレルギー情報 * [allergyItem]
    bloodtype: {},                              // 血液型情報 ?
    infection: []                               // 感染性情報 * [infectionItem]
};

// アレルギー
var allergyItem = {
    factor: '',                                 // アレルギー原因 => 物質(substance)
    severity: '',                               // アレルギー反応程度 ? MML0017
    identifiedDate: '',                         // アレルギー同定日 ? 小学5年の時、3年前等も可
    memo: ''                                    // アレルギーメモ ?
};

// 血液型
var bloodtype = {
    abo: '',                                    // ABO 式血液型 MML0018
    rh: '',                                     // Rho(D) 式血液型 ? MML0019
    others: [],                                 // その他の血液型 * [other]
    memo: ''                                    // メモ ?
};

// その他の血液型
var other = {
    typeName: '',                               // 血液型名称
    typeJudgement: '',                          // 血液型判定
    description: ''                             // 血液型注釈 ?
};

// 感染症
var infectionItem = {
    factor: '',                                 // 感染性要因名
    examValue: '',                              // 感染性要因検査値
    identifiedDate: '',                         // 感染性要因同定日 ?
    memo: ''                                    // 感染性要因メモ ?
};
```

#### 初診時特有情報
```javascript
var simpleFirstClinic = {
    familyHistory: [],                          // 家族歴情報 * [familyHistoryItem]
    childhood: {},                              // 小児期情報 ?
    pastHistory: {},                            // 既往歴情報 ?
    chiefComplaints: '',                        // 主訴 ?
    presentIllnessNotes: ''                     // 現病歴自由記載 ?
};

// 家族歴
var familyHistoryItem = {
    relation: '',                               // 続柄コード MML0020
    simpleDiagnosis: {},                        // 疾患名情報 simpleDiagnosis
    age: '',                                    // 家族の疾患時年齢 ? PnYで表現 ex.40歳 => P40Y
    memo: ''                                    // メモ ?
};

// 小児期情報
var childhood = {
    birthInfo: {
        facilityId: '',                         // 分娩施設ID OID形式
        facilityName: '',                       // 分娩施設名称
        deliveryWeeks: '',                      // 分娩時週数 ? PnW
        deliveryMethod: '',                     // 分娩方法 ?
        bodyWeight: '',                         // 出生時体重 ?  g
        bodyHeight: '',                         // 出生時身長 ? cm
        chestCircumference: '',                 // 出生時胸囲 ? cm
        headCircumference: '',                  // 出生時頭囲 ? cm
        memo: ''                                // 出生時メモ ?
    },
    vaccination: []                             // 予防接種情報 * [vaccinationItem]
};

// 個々の予防接種のエントリー
var vaccinationItem = {
    vaccine: '',                                // 接種ワクチン名
    injected: '',                               // 実施状態．true：ワクチン接種，false：接種せず
    age: '',                                    // 接種時年齢 ? PnYnM 1歳6ヶ月 => P1Y6M
    memo: ''                                    // 実施時メモ ?
};

// 既往歴
var pastHistory = {
    freeNotes: '',                              // 自由文章表現 choice  自由文章表現か時間表現併用を選択
    pastHistoryItem: []                         // 時間表現併用 choice　同上 こちらを選んだ場合は +
};

// 既往歴個々のエントリー
var pastHistoryItem = {
    timeExpression: '',                         // 時間表現
    eventExpression: []                         // 時間表現に対応するイベント表現 * [string]
};
```

#### 経過記録
```javascript
var simpleProgressCource = {
    freeExpression: '',                         // 自由記載（テキスト　xhtml可） 構造化表記はこのバージョンではサポートしない
    extRef: []                                  // 外部参照 * [extRef]
};
```

#### 手術記録
```javascript
var simpleSurgery = {
    surgeryItem: []                             // 手術情報エントリーの配列 + [surgeryItem]
};

// 個々の手術情報エントリー
var surgeryItem = {
    context: {},                                // 手術ヘッダー（文脈）情報 context
    surgicalDiagnosis: [],                      // 外科診断情報 + [simpleDiagnosis]
    surgicalProcedure: [],                      // 手術法情報 + [procedureItem]
    surgicalStaffs: [],                         // 麻酔を除く手術スタッフの情報 * [staff]
    anesthesiaProcedure: [],                    // 麻酔法名情報 * [titleItem]
    anesthesiologists: [],                      // 麻酔医情報 * [staff]
    anesthesiaDuration: '',                     // 麻酔時間 ? PTnHnM
    operativeNotes: '',                         // 手術記録の自由文章表現 ?
    referenceInfo: {},                          // 手術記録に用いる図や写真を外部参照 ? データ形式はextRef
    memo: ''                                    // 手術に関する追加事項 ?
};

// 手術ヘッダー（文脈）情報
var context = {
    type: '',                                   // 手術区分 MML0021を使用 (elective | emergent)
    date: '',                                   // 手術施行日 YYYY-MM-DD
    startTime: '',                              // 手術開始時刻 ? hh:mm:ss
    duration: '',                               // 手術時間 ? PTnHnM ex. 5時間25分=PT5H25M
    // surgicalDepartment: simpleDepartment,    // 手術実施診療科情報 ?  XSDとの生合成を取るためこのバージョンでは未使用
    // patientDepartment: simpleDepartment      // 手術時に患者の所属していた診療科 ?  同上
};

// 手術法情報のエントリー
var procedureItem = {
    operation: ''                               // 手術法 choice このバージョンではこちらを使用
    code: '',                                   // 手術法コード ?
    system: ''                                  // 手術法コード体系名 ?
    // operationElement: [],                        // 手術法の要素分割表記 choice [operationElementItem] 未使用
    procedureMemo: ''                           // 手術法に関する追加事項 ?
};

// var operationElementItem = {
    // values: []                                  // 分割された手術要素名 [title]
// };

// 麻酔法名個々のエントリー
var titleItem = {                                       
    title: '',                                  // 麻酔法名（分割された手術要素名への適用は未使用）
    code: '',                                   // 手術法コード ? 麻酔法名コード
    system: ''                                  // 手術法コード体系名 ? 麻酔法名コード体系名
};

// 手術及び麻酔のスタッフ情報
var staff = {
    superiority: '',                            // 序列 ?
    staffClass: '',                             // 手術スタッフ区分 ? MML0022
    staffInfo: simpleCreator                    // スタッフ情報 simpleCreator  
};
```

#### 臨床サマリ
```javascript
var SummaryModule = {
    context: {},                                // 期間情報 context
    simpleDiagnosis: [],                        // サマリーにおける診断履歴情報 * [simpleDiagnosis]
    deathInfo: {},                              // 死亡関連情報 ?
    simpleSurgery: [],                          // サマリーにおける手術記録情報 * [simpleSurgery]
    chiefComplaints: '',                        // 主訴 ?
    patientProfile: '',                         // 患者プロフィール ?
    history: '',                                // 入院までの経過 ?
    physicalExam: {},                           // 入院時理学所見 ? physicalExam
    clinicalCourse: [],                         // 経過および治療 * [clinicalRecord]
    dischargeFindings: {},                      // 退院時所見 ? dischargeFindings
    medication: {},                             // 退院時処方 ? medication
    testResults: [],                            // 退院時検査結果 * [testResult]
    plan: {}                                    // 退院後治療方針 ? plan
    remarks: ''                                 // 患者に関する留意事項 ?
};

// 期間情報
var context = {                                  
    start: '',                                  // サマリー対象期間の開始日 YYYY-MM-DD
    end: '',                                    // サマリー対象期間の終了日 YYYY-MM-DD
    outPatient: [],                             // 外来受診歴情報 * [outPatientItem]
    inPatient: []                               // 入院暦情報 * [inPatientItem]
};

// 外来受診歴情報
var outPatientItem = {
    date: '',                                   // 外来受診日 YYYYY-MM-DD
    outPatientCondition: '',                    // 外来受診状態 ?
    first: '',                                  // 初診 ? true：初診，false：再診
    emergency: '',                              // 救急受診 ? true：救急，false：通常
    staffs: []                                  // 患者担当スタッフ情報 * [simpleCreator]
};

// 入院暦情報
var inPatientItem = {                           // 個々の入院暦
    admission: {},                              // 入院
    discharge: {},                              // 退院
    staffs: []                                  // スタッフ情報 * [simpleCreator]
};

// 入院
var admission = {                               
    date: '',                                   // 入院 (転入) 日 YYYY-MM-DD
    admissionCondition: '',                     // 入院時状態 ?
    emergency: '',                              // 緊急入院．true：緊急入院，false：通常
    referFrom: {}                               // 紹介元情報 ? simpleCreator
};

// 退院
var discharge = {                               
    date: '',                                   // 退院 (転出) 日 YYYY-MM-DD
    dischargeCondition: '',                     // 退院時状態 ?
    outcome: '',                                // 退院時転帰 ? MML0016
    referTo: {}                                 // 紹介先情報 ? simpleCreator
};

// 死亡情報
var deathInfo = {
    info: '',                                  // 説明
    date: '',                                  // 死亡日時 ? YYYY-MM-DDTHH:mm:ss
    autopsy: ''                                // 剖検の有無．? true：剖検あり，false：なし
};

// 入院時理学所見
var physicalExam = {                           
    value: '',                                 // 説明
    extRef: []                                 // 外部参照 * [extRef]                          
};

// 退院時所見
var dischargeFindings = {                      
    value: ''                                  // 説明
    extRef: []                                 // 外部参照 * [extRef]
};

// 退院時処方
var medication = {                    
    value: '',                                  // 説明
    simplePrescription: {},                     // simplePrescription ?
    extRef: []                                  // 外部参照 * [extRef]
};

// 退院後治療方針
var plan = {                                    
    value: '',                                  // 説明
    extRef: []                                  // 外部参照 * [extRef]                                  
};

// 経過および治療の個々のエントリー
var clinicalRecord = {
    date: '',                                   // イベント発生日時 ? YYYY-MM-DDTHH:mm:ss
    recode: '',                                 // 説明
    relatedDoc: [],                             // 関連文書 * [relatedDoc]
    extRef: []                                  // 外部参照 * [extRef]
};

// 個々の検査結果エントリー
var testResult = {                              
    date: '',                                   // 検査実施日 YYYY-MM-DD
    testResult: '',                             // 検査結果
    extRef: [],                                 // 外部参照 * [extRef]
    relatedDoc: []                              // 関連文書 * [relatedDoc]
};

// 関連文書
var relatedDoc = {
    uuid: '',                                   // simpleCompositionのuuid
    relation: ''                                // 文書の関係 MML0008
};
```

#### 検歴情報
```javascript
var simpleTest = {
    context: {                                  // 検査を実施した時の文脈
        issuedId: '',                           // 検査依頼ID
        issuedTime: '',                         // 受付日時 YYYY-MM-DDTHH:mm:ss 形式
        resultIssued: '',                       // 報告日時 YYYY-MM-DDTHH:mm:ss 形式
        resultStatus: '',                       // 報告状態 最終報告または検査中
        resultStatusCode: '',                   // 報告状態コード  検査中:mid  最終報告:final
        codeSystem: '',                         // 検査コード体系名
        facilityId: '',                         // 検査依頼施設ID
        facilityName: '',                       // 検査依頼施設名称
        laboratory: {}                          // 検査実施施設の情報 simpleLabTester
    },
    testItem: []                                // 検査項目と結果値の配列 + [simpleItem]
};

// 検査施設情報
var simpleLabTester = {
    id: '',                                     // 検査実施施設で発番している代表のID
    fullName: '',                               // 検査施設の代表者氏名　 ToDo 代表とは
    license: ''                                 // 代表者医療資格 ? MML0026を使用
    facility: {                                 // 検査施設情報
        id: '',                                 // 検査施設のID プロジェクトから指定 OID
        name: '',                               // 検査施設の名称
        zipCode: '',                            // 検査施設の郵便番号
        address: '',                            // 検査施設の住所
        telephone: '',                          // 検査施設の電話
    }
};

// 検査項目と結果値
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
    memo: '',                                   // メモ ? 使用する場合は memoCode とセット
    memoF: ''                                   // フリーメモ ?
};
```

#### 報告書
```javascript
var simpleReport = {
    context: {},                                // 報告書ヘッダー情報
    body: {}                                    // 報告書本文情報
};

// 報告書ヘッダー（文脈）情報
var context = {
    performTime: '',                            // 検査実施日時 YYYY-MM-DDThh:mm:ss
    reportTime: '',                             // 報告日時 YYYY-MM-DDThh:mm:ss
    reportStatus: '',                           // 報告状態 報告状態 検査中または最終報告を入力
    statusCode: '',                             // 検査中=mid  最終報告=final
    testClass: '',                              // 報告書種別 MML0033 のdescription
    testClassCode: '',                          // 種別コード MML0033を使用
    organ: '',                                  // 臓器 ?
    consulter: {},                              // 依頼者情報 ? simpleCreator 形式
    performer: {}                               // 実施者情報 simpleCreator 形式
};

// 報告書本文情報
var body = {
    chiefComplaints: '',                        // 主訴 ?
    testPurpose: '',                            // 検査目的 ?
    testDx: '',                                 // 検査診断 ?
    testNotes: {},                              // 検査所見記載 ? testNotes
    testMemoF: ''                               // 検査フリーコメント ?
};

// 検査所見記載
var testNotes = {
    value: '',                                  // 検査所見
    extRef: []                                  // 外部参照図 * [extRef]
};
```

#### 紹介状
```javascript
var simpleReferral = {
    patient: {},                                // 患者情報 simplePatientInfo
    occupation: '',                             // 職業 ?
    referFrom: {},                              // 紹介者情報を入れる親エレメント simpleCreator
    title: '',                                  // タイトル
    greeting: '',                               // 挨拶文 ?
    chiefComplaints: '',                        // 主訴
    clinicalDiagnosis: '',                      // 病名 ?
    pastHistory: {},                            // 既往歴 ?
    familyHistory: {},                          // 家族歴 ?
    presentIllness: {},                         // 現病歴
    testResults: {},                            // 検査結果 ?
    clinicalCourse: '',                         // 治療経過 ?
    medication: {},                             // 現在の処方 ?
    referPurpose: '',                           // 紹介目的
    remarks: {},                                // 備考 ?
    referToFacility: {},                        // 紹介先医療機関名
    referToPerson: {},                          // 紹介先医師 ? simpleCreator
    referToUnknownName: ''                      // 医師名を指定しない相手 ?
};

// 既往歴
var pastHistory = {
    value: '',                                  // 既往歴
    extRef: []                                  // 外部参照図 * [extRef]
};

// 家族歴歴
var familyHistory = {
    value: '',                                  // 家族歴歴
    extRef: []                                  // 外部参照図 * [extRef]
};

// 現病歴
var presentIllness = {
    value: '',                                  // 現病歴
    extRef: []                                  // 外部参照図 * [extRef]
};

// 検査結果
var testResults = {
    value: '',                                  // 検査結果
    extRef: []                                  // 外部参照図 * [extRef]
};

// 現在の処方
var medication = {
    value: '',                                  // 説明
    simplePrescription: {},                     // simplePrescription
    simpleInjection: {},                        // simpleInjection
    extRef: []                                  // 外部参照 * [extRef]
};

// 備考
var remarks: {                              
    value: ''                                   // 備考
    extRef: []                                  // 外部参照図 * [extRef]
},

// 紹介先医療機関名
var referToFacility = {
    facilityId: '',                             // 施設ID プロジェクトから指定
    facilityName: '',                           // 施設名称
    departmentId: '',                           // 診療科ID ?
    departmentName: ''                          // 診療科名称 ?
};
```

#### バイタルサイン
```javascript
var simpleVitalSign = {
    context: {                                  // バイタルサインが計測された時のコンテキスト（オプション）
        observer: '',                           // バイタルサインを計測した人（オプション）
    },
    item: [],                                   // バイタルサイン項目の配列 +
    observedTime: '',                           // バイタルサインを観察した時間 YYYY-MM-DDTHH:mm:ss 形式
    protocol: {                                 // バイタルサインの測定方法を記載する親エレメント（オプション）
        position: '',                           // バイタルサインを測定した時の体位 mmlVs03を使用（オプション）
        device: '',                             // バイタルサインの測定に使用した機材、デバイス。聴診器、水銀柱血圧計、機械式血圧計、動脈内プローベなど。（オプション）
        bodyLocation: ''                        // バイタルサインを測定した身体の部位。右上腕、左下腿など（オプション）
    }
};
// バイタルサイン項目
var vitalItem {
    itemName: '',                               // バイタルサイン項目 mmlVs01を使用
    numValue: 0,                                // 計測値
    unit: ''                                    // 単位 mmlVs02を使用
});
```

#### 体温表
```javascript
var simpleFlowSheet = {
    context: {},
    VitalSignModule: [],                        // *
    intake: [],                                 // *
    bodilyOutput: [],                           // *
    fsMemo: ''                                  // ?
};

var context = {
    facility: '',
    facilityCode: '',
    facilityCodeId: '',                         // ca | insurance | monbusho | JMARI
    department: '',                             // ?
    depCode: '',
    depCodeId: '',
    ward: '',                                   // ?
    wardCode: '',
    wardCodeId: '',
    observer: '',                               // ?
    obsCode: '',
    obsCodeId: ''
};

var intake = {
    intakeType: '',
    intakeVolume: '',                           // xs:decimal
    intakeUnit: '',
    intakePathway: '',
    intakeStartTime: '',                        // xs:dateTime
    intakeEndTime: '',                          // xs:dateTime
    intakeMemo: ''
};

var bodilyOutput = {
    boType: '',
    boVolume: '',                               // xs:decimal
    boUnit: '',
    boStatus: '',
    boColor: '',
    boPathway: '',
    boStartTime: '',                            // xs:dateTime
    boEndTime: '',                              // xs:dateTime
    boFrequency: [],
    boMemo: ''
};

var boFrequency = {
    bofTimes: '',
    bofPeriodStartTime: '',                     // xs:dateTim
    bofPeriodEndTime: '',                       // xs:dateTim
    bofMemo: ''
};
```

#### 処方箋
```javascript
var simplePrescription = {
    medication: [
        {
            issuedTo: '',                       // 院外処方:external 院内処方:internal
            medicine: '',                       // 処方薬名称
            medicineCode: '',                   // 処方薬コード
            medicineCodeSystem: '',             // コード体系
            dose: 0,                            // 数量
            doseUnit: '',                       // 単位
            frequencyPerDay: 0,                 // 1日の内服回数（オプション）
            startDate: '',                      // 服薬開始日 YYYY-MM-DD（オプション）
            duration: '',                       // 服薬期間　P数値Dで記述（オプション）
            instruction: '',                    // 用法（オプション）
            PRN: false,                         // 頓用の時true（オプション）
            repetitions: 0,                     // 総投与回数。(頓用、外用などの場合) （オプション）              
            brandSubstitutionPermitted: false,  // ジェネリック可否 省略時は可とみなす（オプション）
            longTerm: false                     // 長期処方の時true（オプション）
        },
    ]
};
```

#### 注射記録
```javascript
var simpleInjection = {
    medication: [
        {
            medicine: '',                       // 薬剤名称
            medicineCode: '',                   // 薬剤コード
            medicineCodeystem: '',              // コード体系
            dose: '',                           // 用量
            doseUnit: '',                       // 単位
            startDateTime: '',                  // 投与開始日時 YYYY-MM-DDTHH:mm:ss（オプション）
            endDateTime: '',                    // 投与終了日時 YYYY-MM-DDTHH:mm:ss（オプション）
            instruction: '',                    // 用法指示（オプション）
            route: '',                          // 投与経路 投与する注射ルートを記載する。例：右前腕留置ルート，右鎖骨下中心静脈ルート（オプション）
            site: '',                           // 投与部位 注射した部位を記載する。例：右上腕三角，腹部（オプション）
            deliveryMethod: '',                 // 注射方法 例：筋注，皮下注，静注，点滴静注，中心静脈注射（オプション）
            batchNo: ''                         // 処方番号 これにより用法が共通する薬剤をまとめて一つの処方単位とすることができる。（オプション）
        },
    ]
};
```

#### 透析記録
　開発中
