# IAM

### ルートユーザー
<img width="410" alt="image" src="https://user-images.githubusercontent.com/74193070/215274554-236cb871-a3d4-4c8a-b69d-9fd9251f5632.png">

### IAMの用語
<img width="420" alt="image" src="https://user-images.githubusercontent.com/74193070/215274633-c5e24d0c-66b5-42c6-8174-51b711404e16.png">

### IAMポリシー
管理ポリシー（作って管理するポリシー）とインラインポリシー（その場で各エンティティに付与するポリシー、つかいまわしできない）とがある
<img width="426" alt="image" src="https://user-images.githubusercontent.com/74193070/215274919-aeee286d-4cbf-400e-b8f8-61a3188aa2c3.png">

管理ポリシー

<img width="416" alt="image" src="https://user-images.githubusercontent.com/74193070/215274959-463e2d31-dcf8-49f1-b28e-b5bf21b77e6e.png">

インラインポリシー

<img width="423" alt="image" src="https://user-images.githubusercontent.com/74193070/215275101-8f57b066-298a-4469-8615-f0a483c1d883.png">

ポリシーのタイプ
- アイデンティティベースのポリシー
  - ユーザーやロールに付与するポリシー
- リソースベースのポリシー
  - S3とか、リソースに付与するポリシー

ポリシーの効果
- 許可ポリシー
  - アクセス許可・拒否を設定、通常のIAMポリシー
- 信頼ポリシー
  - よく艇のユーザーやリソースへのアクセスを許可するための前提となる信頼を形成するためのポリシー
  - 信頼ポリシーが付与されているロールに基づいて権限を委譲できる？
  - 第三者の監査とかの時に、信頼ポリシーを使う、

### IAM のベストプラクティス
<img width="428" alt="image" src="https://user-images.githubusercontent.com/74193070/215275545-2a566ec9-bfa0-44e4-a5b1-7355c5ea9e02.png">

## IAM設計
1. IAMユーザー or IAMグループ
  - 基本的にグループ（将来的なことを考えて）がよい
2. グループ設計
  - 利用者の洗い出し→グループ分け→各グループに最低限の権限を付与

## AWS Organizations

<img width="439" alt="image" src="https://user-images.githubusercontent.com/74193070/231500525-fc4ac1e6-422f-4471-beaf-0742b22a0d2b.png">

<img width="434" alt="image" src="https://user-images.githubusercontent.com/74193070/231500593-02ccaf6a-6f9d-4783-b92d-705f561cc03e.png">

<img width="438" alt="image" src="https://user-images.githubusercontent.com/74193070/231500792-aedadae1-0371-4a6a-91b7-06ef7f8634ae.png">

<img width="448" alt="image" src="https://user-images.githubusercontent.com/74193070/231501096-fe138342-f303-4904-9e01-33ea7e89b364.png">

<img width="441" alt="image" src="https://user-images.githubusercontent.com/74193070/231501322-9650d49b-2037-47ff-85c7-0d7059f0ca6c.png">

IAMロール ... AWSリソースがほかのAWSリソースにアクセスするときに使用する許可権限
ロール設計の際は、まずシステム設計からAWSサービス間の連携箇所を特定し、各連携箇所で必要な権限を割り出す、という流れ

- よくわからん単語・課題
  - フェデレイデットユーザー
  - IAMロールって本質的になんなんだ、、、
  - 信頼ポリシー？？？
