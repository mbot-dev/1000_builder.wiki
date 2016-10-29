### 2. API一覧

| 情報の種類 | データ形式 | エンドポイント |
| -------- | --------- | ----------- |
| 患者情報 | simplePatient | /mml/api/v1/patientInfo |
| 健康保険情報 | simpleHealthInsurance | /mml/api/v1/healthInsurance |
| 診断履歴 | simpleRegisteredDiagnosis | /mml/api/v1/registeredDiagnosis |
| 生活習慣 | simpleLifestyle | /mml/api/v1/lifestyle |
| 基礎的診療情報 | simpleBaseClinic | /mml/api/v1/baseClinic |
| 初診時特有情報 | simpleFirstClinic | /mml/api/v1/firstClinic |
| 経過記録 | simpleProgressCourse | /mml/api/v1/progressCourse |
| 手術記録 | simpleSurgery | /mml/api/v1/surgery |
| 臨床サマリー | simpleSummary | /mml/api/v1/summary |
| 検歴情報 | simpleTest | /mml/api/v1/test |
| 報告書 | simpleReport | /mml/api/v1/report |
| 紹介状 | simpleReferral | /mml/api/v1/referral |
| バイタルサイン | simpleVitalSign | /mml/api/v1/vitalsign |
| 体温表 | simpleFlowSheet | /mml/api/v1/flowsheet |
| 処方箋 | simplePrescription | /mml/api/v1/prescription |
| 注射記録 | simpleInjection | /mml/api/v1/injection |
| 透析記録 | simpleHemodialysis | /mml/api/v1/hemodialysis |


上記以外の重要なデータ形式

| 情報の種類 | データ形式 |
| -------- | --------- |
| 記載者（責任医師等） | simpleCreator |
| 外部参照 | extRef |
| アクセス件 | simpleRight |
| 情報コンテナ | simpleComposition |  


HTTP メソッド

| 用途 | メソッド | 備考  |
| -------- | --------- | ----------- |
| 生成 | POST | 　|
| 修正 | POST | 8節参照　|
| 削除 | DELETE | 8節参照　|
