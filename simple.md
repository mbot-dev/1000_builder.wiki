#### 1. MML 4 アップコンバータとは

　電子カルテなどの医療情報システムに簡単なAPIを提供し、千年カルテが必要とするMML4.0形式のデータを生成するAPIサーバー。  


#### 2. API を使用するメリット

 * MMLを直接サポートする場合に比べ、開発の時間を大幅に短縮できる。
 * 千年カルテに固有なデータ設定等が隠蔽されているため、医療情報そのものに集中できる。
 * MML/openEHR の理解に役立つ。


#### 3. API の概要

 * APIのスタイルとしてはREST、データ形式としてはJSONを使用。
 * データ形式はMMLのXMLスキーマをJSONで表現し、それを簡単化したものである。
 * APIは抽出する情報の種類に応じて17種類が定義されている。
 * [稼働サンプル](http://1000-builder.au-syd.mybluemix.net)


#### 4. API一覧
| 情報の種類 | データ形式 | エンドポイント |
| -------- | --------- | ----------- |
| 患者情報 | simplePatient | /mml/api/v1/patientInfo
| 健康保険情報 | simpleHealthInsurance | /mml/api/v1/healthInsurance
| 診断履歴 | simpleRegisteredDiagnosis | /mml/api/v1/registeredDiagnosis
| 生活習慣 | simpleLifestyle | /mml/api/v1/lifestyle
| 基礎的診療情報 | simpleBaseClinic | /mml/api/v1/baseClinic
| 初診時特有情報 | simpleFirstClinic | /mml/api/v1/firstClinic
| 経過記録 | simpleProgressCourse | /mml/api/v1/progressCourse
| 手術記録 | simpleSurgery | /mml/api/v1/surgery
| 臨床サマリー | simpleSummary | /mml/api/v1/summary
| 検歴情報 | simpleTest | /mml/api/v1/test
| 報告書 | simpleReport | /mml/api/v1/report
| 紹介状 | simpleReferral | /mml/api/v1/referral
| バイタルサイン | simpleVitalSign | /mml/api/v1/vitalsign
| 体温表 | simpleFlowSheet | /mml/api/v1/flowsheet
| 処方箋 | simplePrescription | /mml/api/v1/prescription
| 注射記録 | simpleInjection | /mml/api/v1/injection
| 透析記録 | 開発中 | /mml/api/v1/hemodialysis

上記以外の重要なデータ形式

| 情報の種類 | データ形式 |
| -------- | --------- |
| 記載者（責任医師等） | simpleCreator |
| 外部参照 | extRef |
| アクセス件 | simpleRight |
| データPOST時のラッパー | simpleComposition（6.コンポジションで説明） |

HTTP メソッド

| 用途 | メソッド | 備考  |
| -------- | --------- | ----------- |
| 生成 | POST | 　|
| 修正 | POST | 8節参照　|
| 削除 | DELETE | 8節参照　|


#### 5. データ形式一覧
記述方法
 * データ構造はJSONで示す。（javaScriptのリテラルで記載）
 * 属性説明の後の記号は下記を意味する。（XMLの出現パラメータに同じ）

| 記号 | 意味 |
| --- | ---- |
| 記号なし | 必須、必ず1回出現 |
| ？ | オプション、0回もしくは1回出現 |
| ＋ | 必須、一回以上出現 |
| ＊ | オプション、0回以上出現 |


属性設定について
 * 患者氏名、診療科コード、医療機関コードの設定方法は9節を参照すること。
 * テーブルから選択する値については一覧を10節に示す。

　以下では医療機関を「施設」として表示する。

##### 患者情報
```javascript
var simplePatient = {
    id: '',                                     // 患者ID（施設で固有に付番されているID）
    facilityId: '',                             // 千年カルテプロジェクトから指定された施設ID
    kanjiName: '',                              // 漢字の人名表現
    kanaName: '',                               // カナの人名表現（名寄せのため必須）
    gender: '',                                 // 性別 MML0010を使用
    dateOfBirth: '',                            // 生年月日 YYYY-MM-DD 形式
    maritalStatus: '',                          // 婚姻状況 MML0011を使用 ?
    nationality: '',                            // 国籍 ?
    postalCode: '',                             // 郵便番号 ?
    address: '',                                // 住所 ?
    telephone: '',                              // 電話番号 ?
    mobile: '',                                 // モバイル ?
    email: ''                                   // 電子メール ?
};
```

##### 記載者情報
```javascript
var simpleCreator = {
    id: '',                                     // 医師ID（施設で付番されている医師のID）
    kanjiName: '',                              // 医師名（人名表記に同じ、ただしカナは不要）
    prefix: '',                                 // 肩書き等 ?
    degree: '',                                 // 学位 ?
    facilityId: '',                             // 千年カルテプロジェクトから指定された施設ID
    facilityName: '',                           // 施設名称
    facilityZipCode: '',                        // 施設郵便番号
    facilityAddress: '',                        // 施設住所
    facilityPhone: '',                          // 施設電話番号
    departmentId: '',                           // 診療科ID ? （施設で付番されている診療科のID）
    departmentName: '',                         // 診療科名称 ?
    license: ''                                 // 医療資格 MML0026を使用 ?
};
```

##### アクセス権
```javascript
var simpleAccessRight = {
    patient: '',                                // 患者に与えるアクセス権 read | none
    creator: '',                                // 記載者施設に与えるアクセス権 all | none
    experience: ''                              // 診療歴のある施設に与えるアクセス権 read | none
};
```

##### 健康保険情報
```javascript
var simpleHealthInsurance = {
    countryType: '',                            // 国コード ?
    insuranceClass: '',                         // 保険種別 ?
    insuranceClassCode: '',                     // 保険種別コード ?
    insuranceNumber: '',                        // 健康保険者番号
    clientGroup: '',                            // 被保険者記号
    clientNumber: '',                           // 被保険者番号
    familyClass: '',                            // 本人家族区分．true：本人，false：家族
    startDate: '',                              // 開始日 (交付年月日) CCYY-MM-DD
    expiredDate: '',                            // 有効期限
    paymentInRatio: '',                         // 入院時の負担率 ?
    paymentOutRatio: '',                        // 外来時の負担率 ?
    publicInsurance: []                         // 公費負担医療情報 [publicInsuranceItem]  ?
};

var publicInsuranceItem = {
    priority: '',                               // 優先順位
    providerName: '',                           // 公費負担名称 ?
    provider: '',                               // 負担者番号
    recipient: '',                              // 受給者番号
    startDate: '',                              // 開始日
    expiredDate: '',                            // 有効期限
    paymentRatio: '',                           // 負担率または負担金 ?
    ratioType: ''                               // paymentRatioのタイプ paymentRatioがある時は必須 MML0032
};
```

##### 診断履歴情報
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

##### 生活習慣
```javascript
var simpleLifestyle = {
    occupation: '',                             // 職業
    tobacco: '',                                // タバコ
    alcohol: '',                                // アルコール
    other: ''                                   // その他の生活習慣 ?
};
```

##### 基礎的診療情報
```javascript
var simpleBaseClinic = {
    allergy: [],                                // アレルギー情報 ? [allergyItem]
    bloodtype: {},                              // 血液型情報 ?
    infection: []                               // 感染性情報 ? [infectionItem]
};

var allergyItem = {
    factor: '',                                 // アレルギー原因
    severity: '',                               // アレルギー反応程度 ? MML0017
    identifiedDate: '',                         // アレルギー同定日 ?
    memo: ''                                    // アレルギーメモ ?
};

var bloodtype = {
    abo: '',                                    // ABO 式血液型 MML0018
    rh: '',                                     // Rho(D) 式血液型 ? MML0019
    others: [],                                 // その他の血液型 ? [other]
    memo: ''                                    // メモ ?
};

var other = {
    typeName: '',                               // 血液型名称
    typeJudgement: '',                          // 血液型判定
    description: ''                             // 血液型注釈 ?
};

var infectionItem = {
    factor: '',                                 // 感染性要因名
    examValue: '',                              // 感染性要因検査値
    identifiedDate: '',                         // 感染性要因同定日 ?
    memo: ''                                    // 感染性要因メモ ?
};
```

##### 初診時特有情報
```javascript
var simpleFirstClinic = {
    familyHistory: [],                          // 家族歴情報 ? [familyHistoryItem]
    childhood: {},                              // 小児期情報 ?
    pastHistory: {},                            // 既往歴情報 ?
    chiefComplaints: '',                        // 主訴 ?
    presentIllnessNotes: ''                     // 現病歴自由記載 ?
};

var familyHistoryItem = {
    relation: '',                               // 続柄コード MML0020
    simpleDiagnosis: {},                        // 疾患名情報 データ形式はsimpleDiagnosis
    age: '',                                    // 家族の疾患時年齢 ?
    memo: ''                                    // メモ ?
};

var childhood = {
    birthInfo: {
        facilityId: '',                         // 分娩施設ID OID形式
        facilityName: '',                       // 分娩施設名称
        deliveryWeeks: '',                      // 分娩時週数 ? PnW
        deliveryMethod: '',                     // 分娩方法 ?
        bodyWeight: '',                         // 出生時体重 ?
        bodyHeight: '',                         // 出生時身長 ?
        chestCircumference: '',                 // 出生時胸囲 ?
        headCircumference: '',                  // 出生時頭囲 ?
        memo: ''                                // 出生時メモ ?
    },
    vaccination: []                             // 予防接種情報 ? [vaccinationItem]
};

var vaccinationItem = {
    vaccine: '',                                // 接種ワクチン名
    injected: '',                               // 実施状態．true：ワクチン接種，false：接種せず
    age: '',                                    // 接種時年齢 ? PnYnM 1歳6ヶ月=P1Y6M
    memo: ''                                    // 実施時メモ ?
};

var pastHistory = {
    freeNotes: '',                              // 自由文章表現 choice
    pastHistoryItem: []                         // 時間表現併用 choice
};

var pastHistoryItem = {
    timeExpression: '',                         // 時間表現
    eventExpression: []                         // 時間表現に対応するイベント表現 ? [string]
};
```

##### 経過記録
```javascript
var simpleProgressCource = {
    content: '',
    extRef: []
};
```

##### 手術記録
```javascript
var simpleSurgery = {
    surgeryItem: []                             // [surgeryItem]
};

var surgeryItem = {
    context: {                                  // 手術ヘッダー情報
        type: '',                               // 手術タイプ MML0021
        date: '',                               // 手術施行日 CCYY-MM-DD
        startTime: '',                          // 手術開始時刻 ? hh:mm
        duration: '',                           // 手術時間 ? PTnHnM 5時間25分=PT5H25M
        surgicalDepartmentId: '',               // 手術実施診療科ID ?
        surgicalDepartmentName: '',             // 手術実施診療科名称 ?
        patientDepartmentId: '',                // 手術時に患者の所属していた診療科ID ?
        patientDepartmentName: ''               // 手術時に患者の所属していた診療科名称 ?
    },
    surgicalDiagnosis: [],                      // 外科診断情報 データ形式は simpleDiagnosis
    surgicalProcedure: [],                      // 手術法情報 [procedureItem]
    surgicalStaffs: [],                         // 麻酔を除く手術スタッフの情報 ? [staff]
    anesthesiaProcedure: [],                    // 麻酔法名情報 ? [titleItem]
    anesthesiologists: [],                      // 麻酔医情報 ? [staff]
    anesthesiaDuration: '',                     // 麻酔時間 ? PTnHnM
    operativeNotes: '',                         // 手術記録の自由文章表現 ?
    referenceInfo: {},                          // 手術記録に用いる図や写真を外部参照 ? データ形式はextRef
    memo: ''                                    // 手術に関する追加事項 ?
};

var procedureItem = {
    operation: ''                               // 手術法 choice
    code: '',                                   // 手術法コード
    system: ''                                  // 手術法コード体系名
    // operationElement: [],                    // 手術法の要素分割表記 choice [operationElementItem] Not supported
    procedureMemo: ''                           // 手術法に関する追加事項 ?
};

// var operationElementItem = {
    // values: []                                  // 分割された手術要素名 [title]
// };

var titleItem = {                                       
    title: '',                                  // 分割された手術要素名
    code: '',                                   // 手術法コード 麻酔法名コード
    system: ''                                  // 手術法コード体系名 麻酔法名コード体系名
};

var staff = {
    superiority: '',                            // 序列
    staffClass: '',                             // 手術スタッフ区分 MML0022
    staffInfo: {}                               // スタッフ情報 データ形式 simpleCreator
};
```

##### 臨床サマリ
```javascript
var SummaryModule = {
    context: {                                  // 期間情報
        start: '',                              // サマリー対象期間の開始日 YYYY-MM-DD
        end: '',                                // サマリー対象期間の終了日 YYYY-MM-DD
        outPatient: [],                         // 外来受診歴情報 ? [outPatientItem]
        inPatient: []                           // 入院暦情報 ? [inPatientItem]
    },
    simpleDiagnosis: {},                        // サマリーにおける診断履歴情報 ? データ形式 simpleDiagnosis 解説は* []
    deathInfo: {                                // 死亡関連情報 ?
        info: '',
        date: '',                               // 死亡日時
        autopsy: ''                             // 剖検の有無．true：剖検あり，false：なし
    },
    simpleSurgery: [],                          // サマリーにおける手術記録情報 ? データ形式 simpleSurgery
    chiefComplaints: '',                        // 主訴 ?
    patientProfile: '',                         // 患者プロフィール ?
    history: '',                                // 入院までの経過 ?
    physicalExam: {                             // 入院時理学所見 ?
        value: ''                               // extRef *
    },
    clinicalCourse: [],                         // 経過および治療 ? mmlSm:clinicalRecord
    dischargeFindings: {                        // 退院時所見 ?
        value: ''                               // extRef * （XSD mixed=true）
    },
    medication: {                               // 退院時処方 ? medication
        value: '',                              // mixed=true
        PrescriptionModule: {},                 // PrescriptionModule ?
        extRef: []                              // extRef *
    },
    testResults: [],                            // 退院時検査結果 ? mmlSm:testResult
    plan: {                                     // 退院後治療方針 ? plan
        value: '',                              // extRef *
    },
    remarks: ''                                 // 患者に関する留意事項 ?
};

var outPatientItem = {
    date: '',                                   // 外来受診日 YYYYY-MM-DD
    outPatientCondition: '',                    // 外来受診状態 ?
    first: '',                                  // 初診．true：初診，false：再診
    emergency: '',                              // 救急受診．true：救急，false：通常
    staffs: []                                  // 患者担当スタッフ情報 ? [staffInfo]
};

var inPatientItem = {                           // 個々の入院暦
    admission: {},                              // 入院
    discharge: {},                              // 退院
    staffs: [],                                 // ? [staffInfo]
};

var staffInfo = {                               // 外来担当スタッフ
    PersonalizedInfo: {},                       // mmlPsi:PersonalizedInfo  ToDo PersonalizedInfo
    creatorLicense: []                          // 医療資格 [医療資格]
};

var admission = {                               // 入院
    date: '',                                   // 入院 (転入) 日 YYYY-MM-DD
    admissionCondition: '',                     // 入院時状態 ?
    emergency: '',                              // 緊急入院．true：緊急入院，false：通常
    referFrom: {}                               // 紹介元情報 ? mmlPsi:PersonalizedInfo
};

var discharge = {                               // 退院
    date: '',                                   // 退院 (転出) 日 YYYY-MM-DD
    dischargeCondition: '',                     // 退院時状態 ?
    outcome: '',                                // 退院時転帰 MML0016
    referTo: {}                                 // 紹介先情報 ? mmlPsi:PersonalizedInfo
};

// contains both text and other elements
var clinicalRecord = {
    date: '',                                   // イベント発生日時 YYYY-MM-DD
    recode: '',                                 // 説明
    relatedDoc: [],                             // 関連文書 ?
    extRef: []                                  // 外部参照 ?
};

// contains both text and other elements
var testResult = {                              // 個々の検査結果
    date: '',                                   // 検査実施日 YYYY-MM-DD
    testResult: '',                             // 検査結果
    extRef: [],                                 // 外部参照 ?
    relatedDoc: []                              // 関連文書 ?
};

var relatedDoc = {
    uuid: '',                                   // simpleCompositionのuuid
    relation: ''                                // 文書の関係 MML0008
};
```

##### 検歴情報
```javascript
var simpleTest = {
    context: {                                  // 検査を実施した時の文脈
        issuedId: '',                           // 検査依頼ID
        œ: '',                                  // 受付日時 YYYY-MM-DDTHH:mm:ss 形式
        resultIssued: '',                       // 報告日時 YYYY-MM-DDTHH:mm:ss 形式
        resultStatus: '',                       // 報告状態 最終報告または検査中
        resultStatusCode: '',                   // 報告状態コード  検査中:mid  最終報告:final
        codeSystem: '',                         // 検査コード体系名
        facilityId: '',                         // 検査依頼施設ID
        facilityName: '',                       // 検査依頼施設名称
        laboratory: {                           // 検査実施施設の情報
            id: '',                             // 検査実施施設で発番している代表のID
            kanjiName: '',                      // 検査施設の代表者氏名　 ToDo 代表とは
            license: ''                         // 代表者医療資格 ? MML0026を使用
            facilityId: '',                     // 検査施設のID プロジェクトから指定 OID
            facilityName: '',                   // 検査施設の名称
            facilityZipCode: '',                // 検査施設の郵便番号
            facilityAddress: '',                // 検査施設の住所
            facilityPhone: '',                  // 検査施設の電話
        }
    },
    testItem: []                                // 検査項目と結果値の配列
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
    memo: ''                                    // メモ ?
};
```

##### 報告書
```javascript
var simpleReport = {
    context: {},                                // 報告書ヘッダー情報
    body: {}                                    // 報告書本文情報
};

var context = {
    performTime: '',                            // 検査実施日時
    reportTime: '',                             // 報告日時
    reportStatus: '',                           // 報告状態
    statusCode: '',                             // mid 検査中 final 最終報告 required
    testClass: '',                              // 報告書種別
    testClassCode: '',                          // MML0033 required
    testClassCodeId: '',                        // MML0033 required
    testSubclass: '',                           // 報告書詳細種別 ?
    testSubclassCode: '',
    testSubclassCodeId: '',
    organ: '',                                  // 臓器 ?
    consultFrom: {
        facility: '',                           // 依頼者情報 ?
        facilityCode: '',
        department: '',                         // 依頼診療科 ?
        departmentCode: '',
        ward: '',                               // 依頼病棟 ?
        wardCode: '',
        wardCodeId: '',
        client: '',                             // 依頼者 ?
        clientCode: '',
        clientCodeId: ''
    },
    perform: {                                  // 実施者情報
        facility: '',                           // 実施施設
        facilityCode: '',                       // required
        facilityCodeId: '',                     // required
        department: '',                         // 実施診療科 ?
        departmentCode: '',
        departmentCodeId: '',
        ward: '',                               // 実施病棟 ?
        wardCode: '',
        wardCodeId: '',
        performer: '',                          // 実施者
        performerCode: '',                      // required
        performerCodeId: '',                    // required
        supervisor: '',                         // 監督者 ?
        supervisorCode: '',
        supervisorCodeId: ''
    }
};

var body = {                                    // 報告書本文情報
    chiefComplaints: '',                        // 主訴 ?
    testPurpose: '',                            // 検査目的 ?
    testDx: '',                                 // 検査診断 ?
    testNotes: {                                // 検査所見記載 ?
        value: ''                               // mixed=true extRef * 外部参照図
    },
    testMemo: [],                               // 検査コメント ? [testMemo]
    testMemoF: ''                               // 検査フリーコメント ?
};

var testMemo = {
    memo: '',
    memoCodeName: '',
    memoCode: '',
    memoCodeId: ''
};
```

##### 紹介状
```javascript
var simpleReferral = {
    patient: {},                                // 患者情報
    occupation: '',                             // 職業 ?
    referFrom: {},                              // 紹介者情報を入れる親エレメント mmlPsi:PersonalizedInfo
    title: '',                                  // タイトル
    greeting: '',                               // 挨拶文 ?
    chiefComplaints: '',                        // 主訴
    clinicalDiagnosis: '',                      // 病名 ?
    pastHistory: '',                            // 既往歴
    familyHistory: '',                          // 家族歴
    presentIllness: '',                         // 現病歴
    testResults: '',                            // 検査結果
    clinicalCourse: '',                         // 治療経過 ?
    medication: {},                             // 現在の処方 ?
    referPurpose: '',                           // 紹介目的
    remarks: '',                                // 備考 ?
    referToFacility: {                          // 紹介先医療機関名
        Facility: {},
        Department: {}
    },
    referToPerson: {},                          // 紹介先医師 ? mmlPsi:PersonalizedInfo
    referToUnknownName: ''                      // 医師名を指定しない相手 ?
};

var medication = {
    value: '',                                  // テキストとmmlCm:extRefの混在可
    PrescriptionModule: {},                     // mmlPs:PrescriptionModule
    InjectionModule: {},                        // mmlInj:InjectionModule
    extRef: []
};
```

##### バイタルサイン
```javascript
var simpleVitalSign = {
    context: {                                  // バイタルサインが計測された時のコンテキスト（オプション）
        observer: '',                           // バイタルサインを計測した人（オプション）
    },
    item: [],                                   // バイタルサイン項目の配列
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

##### 体温表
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

##### 処方箋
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
            brandSubstitutionPermitted: false,  // ジェネリック可否 省略時は可とみなす（オプション）
            longTerm: false                     // 長期処方の時true（オプション）
        },
    ]
};
```

##### 注射記録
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

##### 透析記録
　開発中


#### 6. コンポジション

 * 上記情報データをRESTエンドポイントへPOSTする場合は、下記ラッパーオブジェクト simpleCompositionを使用する。
 * コンポジションはコンテキストとコンテントからなる。
 * i.e. コンポジション = コンテキスト + コンテント ＊1)
 * コンテキストは医学イベントの文脈となる情報である。
 * コンテントには上記のデータ形式の内、一つをセットする。
 * POSTするコンポジションにはUUIDを発番し、それをコンテキストのuuidにセットする必要がある。

＊1) コンポジションはMMLやopenEHRのトップ構造である。


```javascript
var simpleComposition = {                       // POSTする simpleComposition
    context: {                                  // context: 確定時の文脈
        uuid: uuid,                             // UUID
        confirmDate: confirmDate,               // 確定日時 YYYY-MM-DDTHH:mm:ss
        patient: simplePatient,                 // 対象患者
        creator: simpleCreator,                 // 責任医師
        accessRight: simpleAccessRight          // この情報へのアクセス権
    },
    content: [simplePrescription etc.]          // content: 臨床データで5のデータ形式うちの一つをセット
};
```

#### 7. POST手順

 * プロジェクトから支給されたConsumer KeyとSecret KeyでHTTP Basic認証を受ける。
 * 認証に成功するとAccess Tokenが発行される。
 * 発行された（受信した）Access TokenをHTTP Headerにセットし、POSTを実行する。
 * Access Token には有効期間が設定されているため、失効したら（POSTのResponseがHTTP status 401）再度認証から行う。

仕様

| 対象 | 仕様 |
| ----- | ----------- |
| 認証とアクセス方法 | RFC6749 Client Credentials Grant flow of the OAuth 2 specification |
| Access Token | RFC7516 JWE (JSON Web Encryption ) |


下記に JavaScript でのサンプルコードを示す。


```javascript
// Access Token
var accessToken = null;

// PostできなかったSimpleCompositionを保存しておくQueue
var queue = [];
//------------------------------------------------------------------
// Client Credentials Grant flow of the OAuth 2 specification
// https://tools.ietf.org/html/rfc6749#section-4.4
// Must use HTTPS endpoints in production
// consumer key and secret below are invalid in production stage
//------------------------------------------------------------------
var getAccessToken = function () {
    var xhr = new XMLHttpRequest();

    // プロジェクトから支給された consumer key（デモ用）
    var consumerKey = '2a1ecdd5-a1ec-4226-aaac-e42b8d602c1e';

    // プロジェクトから支給された secret（デモ用）
    var secret = '5dbe45c15f68209ff401e1e218639c25e86067bb7d11438d9ca343681b1cc141';

    // 上記二つをコロンで連結し base64 でエンコードする
    var base64 = btoa(consumerKey + ':'　+　secret);

    // ポスト先は /mml1/api/v1/oauth2/token
    xhr.open('POST', '/mml/api/v1/oauth2/token', true);

    // Basic認証用の HTTP Header をセットする
    // Basicの後に半角スペースを入れてbase64と結合
    xhr.setRequestHeader('Authorization', 'Basic ' + base64);

    // Content type は application/x-www-form-urlencoded
    xhr.setRequestHeader('Content-type', 'application/x-www-form-urlencoded;charset=utf-8');

    // ポストするデータは grant_type=client_credentials で URL エンコードする
    var postString = encodeURI('grant_type=client_credentials');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {
        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status === 200 ) {
                // HTTP Status が 200 で正常取得できた場合
                // レスポンステキストをパースしてJSONに変換する
                // 結果は {token_type: 'bearer', access_token: 'token', expires_in: ''有効期間秒''}
                var parsed = JSON.parse(xhr.responseText);

                // token_type が 'bearer' であることを確認しaccessTokenへ保存
                if (parsed.token_type === 'bearer' && parsed.hasOwnProperty('access_token')) {

                    accessToken = parsed.access_token;

                    // queueに残っているsimpleCompositionをPOSTする
                    while (queue.length > 0) {
                        var simple = queue.shift(); // 先頭から取り出す
                        post(simple);
                    }

                } else {
                    var e = new Error('Unexpected server response');
                    alert(e);
                }
            } else {
                // status !== 200 の原因
                // consumerKey または secretの誤り
                // Authorization ヘッダーの誤り
                // Content-typeの誤り
                // grant_type=client_credentials がセットされていない
                // 戻り値 {error: invalid_request(400) | invalid_client(401)}
                var err = JSON.parse(xhr.responseText);
                alert(new Error(err.error + ' ' + xhr.status));
            }
        }
    }
    xhr.send(postString);
};
//------------------------------------------------------------------
// simpleCompositionをポストする
// url: ４のAPI一覧のエンドポイント
//------------------------------------------------------------------
var post = function (url, simpleComposition) {
    var xhr = new XMLHttpRequest();

    // ポスト先は４のAPI一覧を参照　例）処方の場合 /mml/api/v1/prescription
    xhr.open('POST', url, true);

    // Authorizationヘッダーを Bearer accessToken にセットする
    // Bearerの後に半角スペースが必要
    xhr.setRequestHeader('Authorization', 'Bearer ' + accessToken);

    // contentType = json
    xhr.setRequestHeader('Content-type', 'application/json');

    // Event listener XMLHttpRequest固有
    xhr.onreadystatechange = function () {
        if (xhr.readyState === 4) {

            // レスポンスを調べる
            if (xhr.status > 199 && xhr.status < 300) {
                // response = 200, responseからJSONを生成する
                var parsed = JSON.parse(xhr.responseText);
                // paresed.mml が結果の MML4.0
                alert(parsed.mml);

            } else if (xhr.status > 399 && xhr.status < 500) {
                // status = 400 | 401 | 403 の原因
                // access tokenが失効しているか不正な場合
                // Authorization に Bearer token がセットされていない
                // ポストするsimpleCompositionを一旦 Queue に保存する
                queue.push(simpleComposition);

                // Tokenを再取得する
                // 成功すると保存した simpleCompositionが再度POSTされる
                getAccessToken();
            } else {
                // simpleCompositionに誤りがある
                alert(new Error(xhr.status));
            }
        }
    }
    xhr.send(JSON.stringify(simpleComposition));
};
```


#### 8. 開発手順

プロジェクトから支給されるもの
 * 開発用のAPIサーバー
 * Consumer Key と Secret Key
 * 質問の受付場所 Git Hub の Issue Tracker（予定）


方針決定
 * API一覧を参考にし、電子カルテからどの情報を千年カルテに送信するかを決定する。
 * 病院/クリニックの方針を聞き、情報の種類毎にアクセス件を設定する。


プログラミング
 * APIのJSONデータ形式を生成できるようにする。
 * POSTするコンポジジョン単位にUUIDを生成しデータベース等で管理する。（次項の修正と削除で必要）
 * POST手順を組み込む。
 * 開発用に提供されたサーバーで生成されたMMLのValidation Checkを行う。


送信した診療データ（コンポジション）が修正された場合  
 * 修正されたデータでコンポジションを再度送信する。
 * その際、コンテキストの UUID は修正前のものを使用する。
 * HTTPメソッドはPOSTとする。（PUTではない、またURLは同じ）


送信した診療データ（コンポジション）を削除する場合
 * コンポジションのコンテント属性は設定しない。（content属性に空白を含めて値をセットしない）
 * コンテキストの UUID に削除対象のものを使用する。
 * HTTPメソッドはDELETEとする。（URLは同じ）   



#### 9. 属性設定

#### 9-1. 患者氏名
 * 人名表現形式としてフルネームを使用する。
 * 全角文字を使用する。
 * 和名、英字とも、区切り文字は『 (全角または半角の空白)』とする。
 * 英字表記名について
  - ファミリーネーム(姓)とギブンネーム(名)は、頭文字を大文字で他は小文字とする。
  - ミドルネームを文化的に記載する場合は頭文字のみとする。
  - 語順は、ギブンネーム(名) ミドルネーム ファミリーネーム(姓)とする。

例）
```javascript
// 日本人名
var patient = {
    ...
    kanjiName: '宮田　奈々',             // 区切り文字は全角または半角の空白
    kanaName: 'ミヤタ　ナナ',            // 全角のカタカナ、区切り文字は同上
    ...
};
// 外国人名
var patient = {
    ...
    kanjiName: 'James F Brown',         // 全角の英字、区切り文字は全角または半角の空白
    kanaName: 'ジェームス エフ ブラウン',   // 全角のカタカナ、区切り文字は同上
    ...
};
```


#### 9-2. 診療科コードと施設コード

| Value | Description |
| ----- | ----------- |
| 診療科コード | 施設で発番されているもの |
| 施設コード | プロジェクトから発番されたOID |


#### 10. MMLテーブル一覧

##### MML0008　Document relation (関連文書との関係)

| Value | Description |
| ----- | ----------- |
| origin | parent文書は原因で，本文書はその結果である |
| oldEdition | parent文書は訂正前文書で，本文書はその訂正後文書である |
| order | parent文書はオーダーで，本文書はそのオーダー結果である |
| consult | parent文書はコンサルト (質問，依頼) で，本文書はその返答である |
| originalDiagnosis | parent文書は変遷前病名で，本文書はその変遷後病名である |
| diagnosis | parent文書は病名で，本文書はその関連情報である |
| surgery | parent文書は手術記録情報で，本文書はその関連情報である |
| patient | parent文書は患者情報で，本文書はその関連情報である |
| healthInsurance | parent文書は健康保険で，本文書はその関連情報である |
| detail | parent文書は詳細情報で，本文書はその要約である |
| simpleLink | parent文書は本文書の参照情報である |

##### MML0010 Sex（性別）

| Value | Description |
| ----- | ----------- |
| female | Female |
| male | Male |
| other | Other |
| unknown | Unknown |


##### MML0011　Marital Status (婚姻状態，HL7table0002準拠)

| Value | Description |
| ----- | ----------- |
| separated | Separated |
| divorced | Divorced |
| married | Married |
| single | Single |
| widowed | Widowed |


##### MML0012　Diagnosis category 1

| Value | Description |
| ----- | ----------- |
| mainDiagnosis | 主病名 |
| complication | 合併 (併存) 症 |
| drg | 診断群名 (DRG) |


##### MML0013　Diagnosis category 2

| Value | Description |
| ----- | ----------- |
| academicDiagnosis | 学術診断名 |
| claimingDiagnosis | 医事病名 |


##### MML0014　Diagnosis category 3

| Value | Description |
| ----- | ----------- |
| clinicalDiagnosis | 臨床診断名 |
| pathologicalDiagnosis | 病理診断名 |
| laboratoryDiagnosis | 検査診断名 |
| operativeDiagnosis | 手術診断名 |
| preOperativeDiagnosis | 術前診断名 |
| intraOperativeDiagnosis | 術中診断名 |
| postOperativeDiagnosis | 術後診断名 |


##### MML0015　Diagnosis category 4

| Value | Description |
| ----- | ----------- |
| confirmedDiagnosis | 確定診断 |
| suspectedDiagnosis | 疑い病名 |


##### MML0016　Outcome (転帰)

| Value | Description |
| ----- | ----------- |
| died | 死亡 |
| worsening | 悪化 |
| unchanged | 不変 |
| recovering | 回復 |
| fullyRecovered | 全治 |
| sequelae | 続発症 (の発生) |
| end | 終了 |
| pause | 中止 |
| continued | 継続 |
| transfer | 転医 |
| transferAcute | 転医(急性病院へ) |
| transferChronic | 転医(慢性病院へ) |
| home | 自宅等へ退院 |
| unknown | 不明 |


##### MML0021　Type of surgery (手術区分)

| Value | Description |
| ----- | ----------- |
| elective | 待期手術 |
| emergent | 緊急手術 |


##### MML0022　Classification of surgical staffs (手術スタッフ区分)

| Value | Description |
| ----- | ----------- |
| operator | 執刀者 |
| assistant | 手術助手 |
| scrubNurse | 器械出し看護師 |
| perfusionist | 体外循環等担当者 |
| other | その他 |


##### MML0023　Classification of anesthesiologists (麻酔医区分)

| Value | Description |
| ----- | ----------- |
| anesthesiologist | 麻酔者 |
| assistant | 麻酔助手 |
| supervisor | 麻酔監督者 |


##### MML0026　Creator license code (記録者分類および医療資格コード)

| Value | Description |
| ----- | ----------- |
| doctor | 医師 |
| dentist | 歯科医師 |
| nurse | 看護師 |
| assistantNurse | 准看護師 |
| lab | 臨床検査技師 |
| rad | レントゲン技師 |
| pharmacist | 薬剤師 |
| pt | 理学療法士 |
| ot | 作業療法士 |
| psy | 精神保険福祉士 |
| cps | 臨床心理技術者 |
| nutritionist | 栄養士 |
| dentalHygienist | 歯科衛生士 |
| dentalTechnician | 歯科技工士 |
| clinicalEngineer | 臨床工学技士 |
| careManager | 介護支援専門員 |
| other | その他の医療従事者 |
| acupuncturist | 鍼灸師 |
| patient | 患者およびその代理人 |


##### MML0032　Pay Ratio Type (負担方法コード)

| Value | Description |
| ----- | ----------- |
| fix | 定額負担 |
| ratio | 割合負担 |
