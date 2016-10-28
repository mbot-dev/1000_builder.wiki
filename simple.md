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

1. [API 使用手順](https://github.com/mbot-dev/1000_builder/wiki/simple/usage)
2. [API 一覧](https://github.com/mbot-dev/1000_builder/wiki/simple/api-list)
3. [アクセス・トークン](https://github.com/mbot-dev/1000_builder/wiki/simple/token)
4. [開発の手順](https://github.com/mbot-dev/1000_builder/wiki/simple/development)
5. サンプルコード
 1. [共通操作（アクセス・トークン取得、コンポジションPOST）](https://github.com/mbot-dev/1000_builder/wiki/simple/sample-common)
 2. 患者情報
 3. 健康保険情報
 4. 診断履歴
 5. 生活習慣
 6. 基礎的診療情報
 7. 初診時特有情報
 8. 経過記録
 9. 手術記録
 10. 臨床サマリー
 11. 検歴情報
 12. 報告書
 13. 紹介状
 14. バイタルサイン
 15. 体温表
 16. 処方箋
 17. 注射記録
 18. 透析記録
6. [データ形式一覧](https://github.com/mbot-dev/1000_builder/wiki/simple/data-format)
7. [注意を要する属性設定](https://github.com/mbot-dev/1000_builder/wiki/simple/attribute-setting)
8. [MML テーブル一覧](https://github.com/mbot-dev/1000_builder/wiki/simple/mml-table)
