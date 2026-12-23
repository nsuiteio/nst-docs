---
description: AWS KMS の鍵で署名するための IAM ポリシーを、MFA の条件付きで作る手順です。
---

# IAMポリシーの作成

{% hint style="warning" %}
本手順の対象者：\
IAMユーザーとアクセスキーを発行するAWSの管理者（インフラ担当）
{% endhint %}

署名する人の IAM ユーザーに付ける、KMS の鍵で署名するための許可を作ります。

{% hint style="info" %}
このページと[IAMユーザーの作成](create-iam-user-for-signing.md)の手順1〜4は、AWS CloudShell でコマンドを実行してまとめて行うこともできます（[MFA の設定をツールで行う（kms-signer）](kms-signer-tool.md)の `onboard`）。
{% endhint %}

## 1. ポリシーを作る

{% hint style="danger" %}
すでに MFA なしで N Wallet を使っている場合は、先に[MFA なしで使っている場合の MFA への切り替え](../enable-mfa-for-existing-users.md)を確認してください。このポリシーに切り替えると、MFA を設定していない人は署名できなくなります。
{% endhint %}

{% hint style="danger" %}
同じ IAM ユーザーのアクセスキーを N Suite モバイルアプリでも使っている場合は、先にモバイルアプリを v1.4.9 以降に更新し、モバイルアプリでも MFA を設定してください。古い版のモバイルアプリは MFA に対応しておらず、署名もアドレスの取得もできなくなります。
{% endhint %}

1. AWS マネジメントコンソールの IAM で、「Policies」→「Create policy」をクリックする
2. 「Policy editor」で「JSON」を選び、中身をすべて消して次を貼り付ける

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "NsuiteListKeysAndAliases",
         "Effect": "Allow",
         "Action": ["kms:ListAliases", "kms:ListKeys"],
         "Resource": "*",
         "Condition": {
           "Bool": { "aws:MultiFactorAuthPresent": "true" },
           "NumericLessThanEquals": { "aws:MultiFactorAuthAge": "3600" }
         }
       },
       {
         "Sid": "NsuiteUseKeys",
         "Effect": "Allow",
         "Action": ["kms:DescribeKey", "kms:GetPublicKey", "kms:ListKeyPolicies", "kms:Sign"],
         "Resource": ["<鍵の ARN>"],
         "Condition": {
           "Bool": { "aws:MultiFactorAuthPresent": "true" },
           "NumericLessThanEquals": { "aws:MultiFactorAuthAge": "3600" }
         }
       }
     ]
   }
   ```
3. `<鍵の ARN>` を、署名に使う鍵の ARN に書き換える。鍵が複数ある場合は、`"arn:…:key/…", "arn:…:key/…"` のようにカンマで並べる
4. 「Next」をクリックし、「Review and create」で「Policy name」に名前（例: `NsuiteKmsSign`）を入力して、「Create policy」をクリックする

作ったポリシーは、[IAMユーザーの作成](create-iam-user-for-signing.md)の手順2で IAM ユーザーに付けます。

{% hint style="info" %}
* 鍵の ARN は、[kms-key](kms-key-tool.md) の `create` や `list` の表示か、KMS の「Customer managed keys」で鍵を開くと確認できます。
* 作ったすべての鍵で署名できるようにする場合は、`"Resource": ["<鍵の ARN>"]` を `"Resource": "*"` にします。
* `kms:ListKeyPolicies` は、N Suite モバイルアプリがアドレスを取得するときに使います。
{% endhint %}

{% hint style="warning" %}
`aws:MultiFactorAuthAge` は **3600 以上**にしてください。N Wallet は1時間有効な認証情報で署名するため、短いと途中で署名が拒否されます。
{% endhint %}

{% hint style="info" %}
組織で、MFA が無いときにすべての操作を拒否するポリシーを使っている場合は、次を `NotAction` で除外してください。除外しないと N Wallet が MFA の認証や、QR コードでの MFA デバイスの登録を行えません。

* `sts:GetSessionToken`
* `iam:CreateVirtualMFADevice`
* `iam:EnableMFADevice`
* `iam:ListMFADevices`
{% endhint %}

## 2. MFA なしで署名できる経路が無いか確かめる

次のどれかで署名を許可していると、MFA なしでも署名できてしまいます。

* そのユーザーに付いている、ほかのポリシー
* そのユーザーが所属するグループのポリシー
* KMS の鍵ポリシー（ユーザーを直接許可していないか）

{% hint style="info" %}
これらは、[MFA の設定をツールで行う（kms-signer）](kms-signer-tool.md)の `check` でまとめて確かめられます。
{% endhint %}

見つかった許可を直せない場合（ほかの用途と共用のポリシー、AWS 管理ポリシー、鍵ポリシー、グラントなど）は、下の「すでに MFA なしで N Wallet を使っている場合」の `NsuiteRequireMfa` を付けてください。どこで許可していても、MFA なしの署名を拒否できます。

{% hint style="info" %}
N Wallet は MFA が効いているかを確かめるため、MFA なしの署名を試します（実際には署名しません）。MFA が効いていると CloudTrail に `kms:Sign` の `AccessDenied` が記録されるので、監視している場合は担当者に伝えてください。
{% endhint %}

## すでに MFA なしで N Wallet を使っている場合

[MFA なしで使っている場合の MFA への切り替え](../enable-mfa-for-existing-users.md)の順番で行います。その手順5では、今までの許可を書き換えるかわりに、MFA なしの署名を拒否するポリシーを IAM ユーザーに付けます。[ツールの `require-mfa`](kms-signer-tool.md) が付けるポリシーと同じものです。

1. IAM ユーザーを開き、「Permissions」→「Add permissions」→「Create inline policy」をクリック
2. 「JSON」に切り替え、中身をすべて消して次を貼り付ける

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "NsuiteDenyWithoutMfa",
         "Effect": "Deny",
         "Action": ["kms:Sign", "kms:CreateGrant", "kms:PutKeyPolicy"],
         "Resource": "*",
         "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
       },
       {
         "Sid": "NsuiteDenyOldMfa",
         "Effect": "Deny",
         "Action": ["kms:Sign", "kms:CreateGrant", "kms:PutKeyPolicy"],
         "Resource": "*",
         "Condition": { "NumericGreaterThan": { "aws:MultiFactorAuthAge": "3600" } }
       }
     ]
   }
   ```
3. ポリシー名に `NsuiteRequireMfa` を入力し、「Create policy」をクリック
4. MFA 登録用ポリシー（`NsuiteMfaRegistration`、以前の手順で付けた場合は `NWalletMfaRegistration`）が残っていれば外す

{% hint style="danger" %}
このポリシーは、MFA が無いとき（または MFA から1時間を超えたとき）に、**すべての鍵**で署名（`kms:Sign`）と、MFA を迂回できる操作（`kms:CreateGrant`・`kms:PutKeyPolicy`）を拒否します。拒否は、許可が IAM ポリシー・鍵ポリシー・グラントのどこにあっても優先されます。そのため、同じ IAM ユーザーで次も MFA なしではできなくなります。

* N Suite モバイルアプリでの署名。先にモバイルアプリでも MFA を設定してください
* N Wallet とモバイルアプリ以外の KMS の署名。使っている場合は、先に IAM ユーザーを分けてください
* KMS のグラントの作成と鍵ポリシーの変更（暗号化した EBS ボリュームの作成など、AWS のサービスが代わりにグラントを作る操作を含む）
{% endhint %}

{% hint style="info" %}
公開鍵の取得（`kms:GetPublicKey`）は拒否しません。MFA を設定していない N Wallet でも、アドレスは表示されます。元に戻すときは、IAM ユーザーの「Permissions」で `NsuiteRequireMfa` を削除します。
{% endhint %}
