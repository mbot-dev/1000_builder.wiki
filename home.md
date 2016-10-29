### MML 4 アップコンバータとは

電子カルテなどの医療情報システムに簡単なAPIを提供し、千年カルテが必要とするMML4.0形式のデータを生成するAPIサーバー。  

### API を使用するメリット

 * MMLを直接サポートする場合に比べ、開発の時間を大幅に短縮できる。
 * 千年カルテに固有なデータ設定が隠蔽されているため、医療情報自体に集中できる。
 * MML/openEHR の理解に役立つ（APIはMMLのXMLスキーマから導出されたものである）。

### API の特長

 * 医療情報システムの種類（業務の種類やプログラムの実装言語）に依存しない。
 * 病院の規模を問わず、大病院からクリニックまでカバーできる。
 * 安全に運用できる。


### API の概要

 * APIのスタイルとしてはREST、データ形式としてはJSONを使用。
 * APIは情報の種類に応じて17種類が定義されている。
 * APIは保護されており、コールするにはアクセス・トークンの取得が必要である。


### コンテンツ

1. [API 使用手順](https://github.com/mbot-dev/1000_builder/wiki/usage-guide)
2. [API 一覧](https://github.com/mbot-dev/1000_builder/wiki/api-list)
3. [アクセス・トークン](https://github.com/mbot-dev/1000_builder/wiki/token)
4. [開発の手順](https://github.com/mbot-dev/1000_builder/wiki/development-guide)
5. サンプルコード
 - [共通操作（アクセス・トークン取得、コンポジションPOST）](https://github.com/mbot-dev/1000_builder/wiki/sample-00-common)
 - [患者情報](https://github.com/mbot-dev/1000_builder/wiki/sample-01-patientInfo)
 - [健康保険情報](https://github.com/mbot-dev/1000_builder/wiki/sample-02-healthinsurance)
 - [診断履歴](https://github.com/mbot-dev/1000_builder/wiki/sample-03-registeredDiagnosis)
 - [生活習慣](https://github.com/mbot-dev/1000_builder/wiki/sample-04-lifestyle)
 - [基礎的診療情報](https://github.com/mbot-dev/1000_builder/wiki/sample-05-baseClinic)
 - [初診時特有情報](https://github.com/mbot-dev/1000_builder/wiki/sample-06-firstClinic)
 - [経過記録](https://github.com/mbot-dev/1000_builder/wiki/sample-07-progressCourse)
 - [手術記録](https://github.com/mbot-dev/1000_builder/wiki/sample-08-surgery)
 - [臨床サマリー](https://github.com/mbot-dev/1000_builder/wiki/sample-09-summary)
 - [検歴情報](https://github.com/mbot-dev/1000_builder/wiki/sample-10-test)
 - [報告書](https://github.com/mbot-dev/1000_builder/wiki/sample-11-report)
 - [紹介状](https://github.com/mbot-dev/1000_builder/wiki/sample-12-referral)
 - [バイタルサイン](https://github.com/mbot-dev/1000_builder/wiki/sample-13-vitalsign)
 - [体温表](https://github.com/mbot-dev/1000_builder/wiki/sample-14-flowsheet)
 - [処方箋](https://github.com/mbot-dev/1000_builder/wiki/sample-15-prescription)
 - [注射記録](https://github.com/mbot-dev/1000_builder/wiki/sample-16-injection)
 - [透析記録](https://github.com/mbot-dev/1000_builder/wiki/sample-17-hemodialysis)
6. [データ形式一覧](https://github.com/mbot-dev/1000_builder/wiki/data-format)
7. [注意を要する属性設定](https://github.com/mbot-dev/1000_builder/wiki/attribute-setting)
8. [MML テーブル一覧](https://github.com/mbot-dev/1000_builder/wiki/mml-table)
