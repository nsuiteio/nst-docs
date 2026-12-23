---
description: AWS KMS の秘密鍵を作り、署名に使う IAM ユーザーとアクセスキーを発行する、インフラ担当向けの手順です。
---

# インフラ担当の設定

{% hint style="warning" %}
本手順の対象者：\
秘密鍵を作成するAWSの管理者\
情報システム部門の管理者、エンジニアなど
{% endhint %}

事前に、AWS KMS を使える AWS アカウントを用意してください（[https://aws.amazon.com/jp/kms/](https://aws.amazon.com/jp/kms/)）。

1. [AWS KMS の秘密鍵の作成（ツール kms-key）](kms-key-tool.md)（AWS CloudShell でコマンドを1つ実行します。手元の PC で作る場合は [macOS](create-aws-kms-private-key-macos.md) / [Windows](create-aws-kms-private-key-windows.md) の手順もあります）
2. [IAMポリシーの作成](create-iam-policy-for-signing.md)（MFA の条件を含む）
3. [IAMユーザーの作成](create-iam-user-for-signing.md)（MFA 登録用のポリシーを含む）
4. [複数人で使う場合](multiple-signers.md)

{% hint style="info" %}
手順2・3は、AWS CloudShell でコマンドを実行してまとめて行うこともできます。設定した後に、MFA なしで署名できる経路が残っていないかも確かめられます（[MFA の設定をツールで行う（kms-signer）](kms-signer-tool.md)）。IAM を Terraform で管理している場合は、署名者を Terraform のモジュールで宣言することもできます（同じページの「Terraform で署名者を管理する場合」）。
{% endhint %}
