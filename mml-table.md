### 8. MMLテーブル一覧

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
