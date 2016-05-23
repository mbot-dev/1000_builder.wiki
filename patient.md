患者情報

```javascript
// 患者情報モジュール
var PatientModule = {
   uniqueInfo: {                                   // ID 情報
      masterId: {                                  // 主 ID．MmlHeader の masterId と必ず一致すること
         Id: {}                                    // 共通形式 (Id 形式)
      },
      otherId: []                                  // その他のID otherId の配列
   },
   personName: [],                                 // 氏名情報  人名 Name の配列
   birthday: 'YYYY-MM-DD',                         // 生年月日
   sex: '',                                        // 性別．テーブル MML0010 を使用する (femail mail unknown)
   nationality: {
      value: '',                                   // 国籍コード．ISO 3166 A3 コード使用．日本 JPN
      attr: {
         subtype: ''                               // 第2国籍コード．ISO 3166 A3コード使用
      }
   },
   race: {
      value: '',                                   // 人種，民族
      attr: {
         raceCode: '',                             // コード
         raceCodeId: ''                            // 使用したテーブル名を記載
      }
   },
   marital: '',                                    // 婚姻状態．テーブル MML0011 を使用する(separated divorced married single widowed)
   addresses: [],                                  // Address の配列
   emailAddresses: [],                             // email の配列
   phones: [],                                     // Phone の配列
   accountNumber: '',                              // 会計番号
   socialIdentification: '',                       // 社会番号
   death: {
      value: false                                 // 死亡フラグ
      attr: {
         date: 'YYYY-MM-DD'
      }
   }
};

var otherId = {
   attr: {
      type: ''                                     // MML0009
   },
   Id: {}
};
```
