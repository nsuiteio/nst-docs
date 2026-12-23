---
description: MFA なしで AWS KMS の N Wallet を使っている組織が、MFA を使うように切り替える手順です。
---

# MFA なしで使っている場合の MFA への切り替え

{% hint style="warning" %}
本手順の対象者：\
MFA なしで AWS KMS の N Wallet を使っている組織の、インフラ担当と 署名する人（N Board の二要素認証(2FA)を使っていても対象です）
{% endhint %}

次の順番で行ってください。各手順の詳しい操作は、リンク先のページにあります。

## 手順

1. **署名する人**: N Wallet を最新版に更新する（[N Walletの手動アップデート](signer/update-n-wallet.md)）。同じアクセスキーを N Suite モバイルアプリでも使っている場合は、モバイルアプリも v1.4.9 以降に更新する
2. **インフラ担当**: 各 IAM ユーザーに、期限付きの MFA 登録用ポリシーを付ける（[IAMユーザーの作成](infra/create-iam-user-for-signing.md)の手順4、またはツールの [`allow-mfa-registration`](infra/kms-signer-tool.md)）
3. **署名する人**: 期限内に、アクセスキーのメニューの「MFA 設定」で MFA を設定する（[MFA を設定する](signer/n-wallet-mfa-settings.md)）
   * 同じ IAM ユーザーを複数人で使っている場合、2人目以降は、インフラ担当が IAM コンソールで MFA デバイスを登録し、本人が「ARN を入力」で設定する（[複数人で使う場合](infra/multiple-signers.md)）
   * ほかの PC・ブラウザやモバイルアプリでも同じアクセスキーを使っている場合は、そちらでも「ARN を入力」で同じ ARN を設定する
4. **インフラ担当**: IAM コンソールで、各 IAM ユーザーの「Security credentials」に MFA デバイスが登録されたことを確認する
5. **インフラ担当**: 各 IAM ユーザーに、MFA なしの署名をすべての鍵で拒否するインラインポリシー `NsuiteRequireMfa` を付ける（ツールの [`require-mfa`](infra/kms-signer-tool.md)、または手作業で[IAMポリシーの作成](infra/create-iam-policy-for-signing.md)の「すでに MFA なしで N Wallet を使っている場合」の JSON を貼る。どちらでも同じポリシーが付きます）。Terraform のモジュールで管理している場合は、`require_mfa = true` にして `terraform apply` する（[MFA の設定をツールで行う](infra/kms-signer-tool.md)の「Terraform で署名者を管理する場合」）
   * 先に、署名する人に、N Wallet とモバイルアプリ以外の署名で同じ IAM ユーザーのアクセスキーを使っていないか確かめる。使っている場合は、先に IAM ユーザーを分ける（MFA が必要かは IAM ユーザーごとに決まるため、同じ IAM ユーザーで N Wallet だけ MFA 必須にすることはできません）
6. **署名する人**: ブラウザ（モバイルアプリ）を開き直し、認証アプリのコードを入力して署名できることを確認する（[MFA のコードを入力して署名する](signer/sign-with-mfa.md)）

{% hint style="danger" %}
署名する人全員が MFA を設定する前に手順5を行うと、MFA を設定していない人は署名できなくなります。手順5のあとは、その IAM ユーザーはどの鍵でも MFA なしでは署名できません。MFA を設定していないモバイルアプリ、v1.4.9 より前のモバイルアプリ、ほかの署名で同じ IAM ユーザーのアクセスキーを使っていると、それも署名できなくなります。
{% endhint %}

{% hint style="info" %}
IAM コンソールで MFA デバイスを登録し、「ARN を入力」で設定してもらった場合は、設定し終えたことを本人に確認してから手順5を行ってください。
{% endhint %}

## 完了の確認

署名する人全員のアクセスキーの一覧（N Wallet では「N Cloud Key 管理」、モバイルアプリでは「秘密鍵管理」の「その他」タブ）で、すべてのアクセスキーに「MFA 設定済み」が表示され、「MFA なしで署名できます」が表示されていなければ完了です。

{% hint style="info" %}
「MFA 設定済み」なのに「MFA なしで署名できます」が残る場合は、手順5が済んでいないか、MFA なしで署名できる経路が残っています（[MFA を設定する](signer/n-wallet-mfa-settings.md)）。
{% endhint %}
