共通形式

```javascript
// Id
var Id = {
   value: '',
   attr: {
      type: '',                                       // ID の種類コード (個人用ID:MML0024 施設ID:MML0027 診療科ID:MML0029 を使用)
      tableId: '',                                    // 上記 ID の種類コードを規定するテーブル名．施設固有の個人 ID の場合に限り，施設 ID を記載することができる
      checkDigit: '',                                 // チェックディジット
      checkDigitSchema: ''                            // チェックディジット方式
   }
};

// ex. 個人用IDの場合-1
var personId = {
   value: '12345',
   attr: {
      type: 'facility',                               // MML0024 (全国統一ID:national 地域ID:local 施設内ID:facility)
      tableId: 'MML0024'
   }
};

// ex. 個人用IDの場合-2 [施設ID + 施設固有個人ID] で記載
var personId = {
   value: '12345',                                   // 施設で発番されたID
   attr: {
      type: 'facility',
      tableId: 'JPN012345678901'                     // tableIdに施設のID=JPN012345678901を記載
   }
};

// ex. 施設IDの場合
var facilityId = {
   value: '12345',
   attr: {
      type: 'insurance',                             // MML0027 (認証局:ca 保険医療機関コード:insurance 文科省大学付属病院施設区分:monbusyo 日本医師会総合政策研究コード:JMARI)
      tableId: 'MML0027'
   }
};

// ex. 診療科ID
var departmentId = {
   value: '01',                                      // medicalの場合はMML0028 dentalの場合はMML0030を参照
   attr: {
      type: 'medical',                               // MML0029 (医科診療科コード:medical 歯科診療科コード:dental 施設内ユーザー定義診療科コード:facility)
      tableId: 'MML0029'
   }
};

// 人名
var Name = {
   attr: {
      repCode: '',                                    // 表記法 (漢字:I カナ:P ローマ字:A)
      tableId: 'MML0025'                              // 表記法を規定するテーブル名 MML0025
   },
   family: '',                                        // 姓
   given: '',                                         // 名
   middle: '',                                        // ミドルネーム
   fullname: '',                                      // フルネーム
   prefix: '',                                        // 肩書きなど
   degree: ''                                         // 学位
};

// 住所
var Address = {
   attr: {
      repCode: '',                                    // 表記法 (漢字:I カナ:P ローマ字:A)
      addressClass: '',                               // 住所の種類コード MML0002 を使用
      tableId: 'MML0025'                              // 上記の表記法を規定するテーブル名 MML0025
   },
   full: '',                                          // 一連住所
   prefecture: '',                                    // 都道府県
   city: '',                                          // 市，区，郡
   town: '',                                          // 町，村
   homeNumber: '',                                    // 番地，丁目，マンション名，部屋番号など残りすべて
   zip: '',                                           // 郵便番号
   countryCode: ''                                    // 国コード．ISO 3166 A3 コード使用
};

// 電子メールアドレス
var email = '';

// 電話番号
var Phone = {
   attr: {
      telEquipType: ''                                // 装置の種類コード MML0003から使用
   },
   area: '',                                          // 市外局番
   city: '',                                          // 局番
   number: '',                                        // 加入番号
   extension: '',                                     // 内線番号
   full: '',                                          // 一連電話番号
   country: '',                                       // 国番号
   memo: ''                                           // 使用時間帯などを記載
};

// 外部参照
var extRef = {
   attr: {
      contentType: '',                                // MIME Type
      medicalRole: '',                                // MML0033を使用
      title: '',                                      // タイトル
      href: ''                                        // 外部参照の所在
   }
};

// 作成者情報
var CreatorInfo = {
   PersonalizedInfo: {},                              // 個人情報形式 PersonalizedInfo
   creatorLicense: []                                 // 生成者の資格 creatorLicenseの配列
};

// 個人情報
var PersonalizedInfo = {
   Id: {},                                            // ID情報
   personName: [],                                    // 人名 Name の配列
   Facility: {},                                      // 施設情報 Facility
   Department: {},                                    // 診療科情報 Department
   addresses: [],                                     // 住所 Address の配列
   emailAddresses: [],                                // 電子メールアドレス email の配列
   phones: []                                         // 電話番号表 Phone の配列
};

// 施設情報
var Facility = {
   name: [],                                         // 施設名 Name の配列
   Id: {}                                             // 施設ID
};

// 診療科情報
var Department = {
   name: [],                                         // 診療科名 Name の配列
   Id: {}                                             // 診療科ID
};

// 施設及び診療科の名称
var name = {
   value: '',
   attr: {
      repCode: '',                                    // 表記法 (漢字:I カナ:P ローマ字:A)
      tableId: 'MML0025'                              // MML0025
   }
};

// 医療資格
var creatorLicense = {
   value: '',                                         // 生成者の資格 MML0026を使用
   attr: {
      tableId: 'MML0026'                              // 生成者の資格を規定するテーブル名 MML0026
   }
};
```
