処方せんモジュール

```javascript
// 処方せんモジュール
var PrescriptionModule = {
   issuedTo: '',                          // 院外、院内処方箋の別。院外処方の場合にはexternal、院内処方の場合にはinternalと記載する。
   medication: [],                        // 処方箋に記載する薬剤と用量、用法の組み合わせ medicationの配列
   narcoticPrescriptionLicenseNumber: '', // 麻薬施用者番号  麻薬処方箋の場合には麻薬施用者番号及び患者住所を記載する必要がある。
   comment: ''                            // コメント  処方についてのその他コメント
};

// medication
var medication = {
   medicine: {                            // 薬剤名称と対応するコードのセット
      name: '',                           // 薬剤名称
      code: []                            // 薬剤コード medicineCode の配列
   },
   dose: 0,                               // 用量
   doseUnit: '',                          // 用量の単位
   frequencyPerDay: 0,                    // 一日の内服回数  総量のみが記載される外用剤などの場合には省略可
   startDate: 'YYYY-MM-DD',               // 服薬開始日
   duration: 0,                           // 服薬期間（日数） 総量のみが記載される外用剤などの場合には省略可
   instruction: '',                       // 用法指示
   PRN: false,                            // 頓用指示  頓用処方であればtrue, そうでなければfalse
   route: '',                             // 投与経路  経口、経皮、座剤などの別を記載する
   form: '',                              // 剤形  錠剤、散剤、液剤などの別を記載する
   batchNo: 0,                            // 処方番号  処方番号を記載する。これにより用法が共通する薬剤をまとめて一つの処方単位とすることができる。
   brandSubstitutionPermitted: true,      // ジェネリック医薬品への代替可  ジェネリック使用可の場合にはtrue，使用不可の場合にはfalse。省略時にはtrueとみなす
   longTerm: false,                       // 長期処方可  長期処方であればtrue，短期であればfalse
   additionalInstruction: ''              // 追加指示，コメント  用法，用量に関する追加指示。必要に応じて記載する。
};

// 薬剤コード
var medicineCode = {
   value: '',                             // 薬剤コード
   attr: {
      system: ''                          // 用いたコード体系の名称を記載
   }
};
```
