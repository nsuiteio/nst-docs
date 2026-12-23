---
description: AWS KMS の鍵で署名する人の IAM ユーザーとアクセスキーを作り、MFA を登録できるようにする手順です。
---

# IAMユーザーの作成

{% hint style="warning" %}
本手順の対象者：\
IAMユーザーとアクセスキーを発行するAWSの管理者（インフラ担当）
{% endhint %}

署名する人の IAM ユーザーを作り、[IAMポリシーの作成](create-iam-policy-for-signing.md)で作ったポリシーを付けて、N Wallet・モバイルアプリに登録するアクセスキーを発行します。

{% hint style="info" %}
このページの手順1〜4と[IAMポリシーの作成](create-iam-policy-for-signing.md)は、AWS CloudShell でコマンドを1つ実行してまとめて行うこともできます（[MFA の設定をツールで行う（kms-signer）](kms-signer-tool.md)の `onboard`）。IAM を Terraform で管理している場合は、Terraform のモジュールで宣言することもできます（同じページの「Terraform で署名者を管理する場合」）。
{% endhint %}

## 1. IAM ユーザーを作成する

1. AWS マネジメントコンソールの IAM で、「Users」→「Create user」をクリックする
2. 「Specify user details」の「User name」に名前（例: `nsuite-suzuki`）を入力し、「Next」をクリックする
3. 「Set Permissions」では何も選ばずに「Next」をクリックし、「Create user」をクリックする

{% hint style="info" %}
AWS コンソールへのサインインは要りません。コンソールへのアクセスを許可する項目があっても、オンにしないでください。
{% endhint %}

## 2. IAM ユーザーに IAM ポリシーを付ける

1. 「Users」で、作成した IAM ユーザーを開く
2. 「Permissions」タブで「Add permissions」→「Add permissions」を選ぶ
3. 「Attach policies directly」を選び、[IAMポリシーの作成](create-iam-policy-for-signing.md)で作ったポリシーを選ぶ
4. 「Next」→「Add permissions」をクリックする

## 3. IAMユーザーに対する認証情報を発行する

1. 作成した IAM ユーザーの「Security credentials」タブを開き、「Access keys」の「Create access key」をクリックする
2. 「Access key best practices & alternatives」で「Other」を選び、「Next」をクリックする
3. 説明のタグは任意です。「Create access key」をクリックする
4. 表示された「Access key」と「Secret access key」（「Show」で表示）を、パスワード管理ツールなど安全な場所に控える。手順5で署名する人に渡します

{% hint style="danger" %}
この画面を閉じると `Secret access key` は二度と確認できません。忘れずに控えてください。
{% endhint %}

## 4. MFA 登録用のポリシーを期限付きで付ける

署名する人が、すぐに MFA を登録できるタイミングで行います（期限は1時間程度）。

1. 作成した IAM ユーザーを開き、「Permissions」→「Add permissions」→「Create inline policy」をクリック
2. 「JSON」に切り替え、中身をすべて消して次を貼り付ける

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowCreateMfaDeviceUntilDeadline",
         "Effect": "Allow",
         "Action": "iam:CreateVirtualMFADevice",
         "Resource": "arn:aws:iam::*:mfa/*",
         "Condition": { "DateLessThan": { "aws:CurrentTime": "__DEADLINE__" } }
       },
       {
         "Sid": "AllowEnableOwnMfaUntilDeadline",
         "Effect": "Allow",
         "Action": ["iam:EnableMFADevice", "iam:ListMFADevices"],
         "Resource": "arn:aws:iam::*:user/${aws:username}",
         "Condition": { "DateLessThan": { "aws:CurrentTime": "__DEADLINE__" } }
       }
     ]
   }
   ```
3. `__DEADLINE__` の2か所を、期限の日時（**UTC**。日本時間から9時間引く）に書き換える

   例: 日本時間 2026-10-27 15:00 から1時間なら `2026-10-27T07:00:00Z`

   1時間後の日時は、CloudShell で次を実行すると表示されます。

   ```bash
   date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ
   ```
4. ポリシー名に `NsuiteMfaRegistration` を入力し、「Create policy」をクリック

{% hint style="warning" %}
**期限は必ず付けてください。** 登録前にアクセスキーが盗まれると、盗んだ人が先に自分の MFA デバイスを登録できてしまいます。期限は短いほど安全です。
{% endhint %}

{% hint style="info" %}
これで、署名する人が N Wallet・モバイルアプリで、自分の MFA デバイスを登録できます。ユーザーごとに期限が違うため、グループには付けないでください。登録が済んだら、このポリシーは外して構いません。
{% endhint %}

### CLI で付ける場合

上の JSON を `nsuite-mfa-registration.json` として保存し、次を実行します（期限は1時間後）。

```bash
DEADLINE=$(date -u -v+1H +%Y-%m-%dT%H:%M:%SZ)   # Linux: date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ
sed "s/__DEADLINE__/$DEADLINE/g" nsuite-mfa-registration.json > /tmp/nsuite-mfa-registration.json
aws iam put-user-policy --user-name <ユーザー名> \
  --policy-name NsuiteMfaRegistration \
  --policy-document file:///tmp/nsuite-mfa-registration.json
```

### 「MFA デバイスを登録する権限がありません。」と連絡があったとき

原因に合わせて対応してください。

* 期限切れ: 期限を延ばして付け直す（同じ名前で上書きされます）
* パス付きの IAM ユーザー（`user/部署/名前`）: 2つ目の `Resource` を、そのユーザーの ARN に書き換える
* すでに MFA デバイスがある: 2台目以降はアプリから登録できません。「Security credentials」→「Assign MFA device」で登録し、ARN を署名する人に伝える
* SCP やアクセス許可の境界: 組織の管理者に確認する

{% hint style="danger" %}
新しいユーザーなのに、期限内でもこのエラーになる場合は、誰かが先に MFA デバイスを登録した（アクセスキーが盗まれた）おそれがあります。身に覚えのない MFA デバイスがあれば、アクセスキーを無効化して作り直してください。
{% endhint %}

## 5. 署名する人にアクセスキーを渡す

署名する人に、期限内に [アクセスキーを登録する](../signer/register-aws-kms-address-in-n-wallet.md)を行ってもらいます。

{% hint style="info" %}
複数人で使う場合は、一人ずつ IAM ユーザーを作るのがおすすめです（[複数人で使う場合](multiple-signers.md)）。
{% endhint %}

## アクセスキーを止める・作り直す

署名する人が抜けたとき、PC をなくしたとき、アクセスキーや移行用のコード（[別の環境で使う](../signer/use-on-another-pc.md)）が漏れたおそれがあるときに行います。

### その人専用の IAM ユーザーの場合

1. IAM ユーザーを開き、「Security credentials」→「Access keys」で、そのアクセスキーの「Actions」→「Deactivate」をクリックする
2. 抜ける人の場合は、「Multi-factor authentication (MFA)」の MFA デバイスも「Remove」で外す
3. 引き続き使う場合（PC をなくしたなど）は、手順3で新しいアクセスキーを作って渡す。署名する人は、新しい PC で[アクセスキーを登録する](../signer/register-aws-kms-address-in-n-wallet.md)を行い、MFA は「ほかの PC・ブラウザで使っている（ARN を入力）」を選ぶ

### 同じ IAM ユーザーを複数人で共有している場合

1. 手順3で、新しいアクセスキーを作る
2. 抜ける人の MFA デバイスを、「Multi-factor authentication (MFA)」から「Remove」で外す
3. 残る人に、新しいアクセスキーを渡す。残る人は、N Wallet・モバイルアプリで古いアクセスキーを削除し、新しいアクセスキーで追加する（MFA は「ARN を入力」を選び、自分の ARN を入力）
4. 全員が登録し直したら、古いアクセスキーを「Deactivate」で止める

{% hint style="warning" %}
アクセスキーを止めると、そのアクセスキーを登録したすべての PC・ブラウザで署名できなくなります。共有している場合は、残る人が新しいアクセスキーで登録し直してから止めてください（漏えいのおそれがある場合は、先に止めて構いません）。
{% endhint %}

{% hint style="info" %}
止めたアクセスキーで問題が無いことを確かめてから、「Delete」で削除してください。1つの IAM ユーザーが持てるアクセスキーは2本までです。
{% endhint %}
