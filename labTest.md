検歴モジュール

```javascript
// 検歴情報モジュール
var TestModule = {
   information: information,              // 検歴ヘッダー情報
   laboTest: []                           // 検体検査結果情報
};

// 検歴ヘッダー情報
var information = {
   attr: {
      registId: '',                       // 依頼ID 同じ検査依頼から出た検査中報告と最終報告は，同じ依頼 ID とする．
      sampleTime: 'YYYY-MM-DDTHH:mm:ss',  // 採取日時
      registTime: 'YYYY-MM-DDTHH:mm:ss',  // 受付日時
      reportTime: 'YYYY-MM-DDTHH:mm:ss'   // 報告日時
   },
   reportStatus: {
      value: '',                          // 報告状態
      attr: {
         statusCode: '',                  // mid 検査中 final 最終報告
         statusCodeId: ''                 // mmlLb0001 と入力
      }
   },
   set: {
      value: '',                          // セット名
      attr {
         setCode: '',                     // ユーザー指定
         setCodeId: ''                    // 用いたテーブル名を入力
      }
   },
   facility: {
      value: '',                          // 依頼施設
      attr: {
         facilityCode: '',                // 依頼施設コード
         facilityCodeId: ''               // 用いたコード体系の名称を記載
      }
   },
   department: {
      value: '',                          // 依頼診療科
      attr: {
         depCode: '',
         depCodeId: ''                    // MML0028
      }
   },
   ward: {
      value: '',                          // 依頼病棟
      attr: {
         wardCode: '',
         wardCodeId: ''                   // 用いたテーブル名を入力
      }
   },
   client: {
      value: '',                          // 依頼者
      attr: {
         clientCode: '',                  // ユーザー指定
         clientCodeId: ''                 // 用いたコード体系の名称を記載
      }
   },
   laboratoryCenter: {
      value: '',                          // 検査実施施設
      attr: {
         centerCode: '',                  // ユーザー指定
         centerCodeId: ''                 // 用いたテーブル名を入力
      }
   },
   technician: {
      value: '',                          // 検査実施者
      attr: {
         techCode: '',                    // ユーザー指定
         techCodeId: ''                   // 用いたテーブル名を入力
      }
   },
   repMemo: [],                           // 報告コメント repMemo 配列
   repMemoF: ''                           // 報告フリーコメント
};

// 報告コメント
var repMemo = {
   value: '',                             // 報告コメント
   attr: {
      repCodeName: '',
      repCode: '',                        // ユーザー指定
      repCodeId: ''                       // 用いたテーブル名を入力
   }
};

// 検体検査結果情報
var laboTest = {
   specimen: {                            // 検体情報
      specimenName: {
         value: '',                       // 検体材料
         attr: {
            spCode: '',                   // ユーザー指定
            spCodeId: ''                  // 用いたテーブル名を入力
         }
      },
      spcMemo: [],                        // 検体コメント spcMemoの配列
      spcMemoF: ''                        // 検体フリーコメント
   },
   item: []                               // 項目情報の配列
};

// 検体コメント
var spcMemo = {
   value: '',                             // 検体コメント
   attr: {
      smCodeName: '',
      smCode: '',                         // ユーザー指定
      smCodeId: ''                        // 用いたテーブル名を入力
   }
};

// 項目情報
var item = {
   itemName: {
      value: '',                          // 項目名
      attr: {
         itCode: '',                      // 施設固有コード
         itCodeId: '',                    // 施設固有コード体系名 用いたテーブル名を入力
         Acode: '',                       // JLAC10の分析物コード
         Icode: '',                       // JLAC10の識別コード
         Scode: '',                       // JLAC10の材料コード
         Mcode: '',                       // JLAC10の測定法コード
         Rcode: ''                        // JLAC10の結果識別コード
      }
   },
   value: '',                             // 値．表示用の文字列の値．必須とする
   numValue: {                            // 数値データの場合のみ設定
      value: '',                          // 値
      attr: {
         up: '',                          // 上限値
         low: '',                         // 下限値
         normal: '',                      // 基準値
         out: ''                          // 異常値フラグ H=上限値越え N=基準値範囲内 L=下限値未満 A=異常
      }
   },
   unit: {
      value: '',                          // 単位
      attr: {
         uCode: '',                       // ユーザー指定
         uCodeId: ''                      // 用いたテーブル名を入力
      }
   },
   referenceInfo: {                       // 外部参照情報
      extRef: []                          // extRef array
   },
   itemMemo: [],                         // 項目コメント itemMemo array
   itemMemoF: ''                          // 項目フリーコメント
};

// 外部参照
var extRef = {
   attr: {
      contentType: '',
      medicalRole: '',
      title: '',
      href: ''
   }
};

// 項目コメント
var itemMemo = {
   value: '',                             // 項目コメント値
   attr: {
      imCodeName: '',                     // 項目コメント名称
      imCode: '',                         // ユーザー指定
      imCodeId: ''                        // 用いたテーブル名を入力
   }
};
```
