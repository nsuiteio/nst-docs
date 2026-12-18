---
description: MFA なしで AWS KMS の N Wallet を使っている組織が、MFA を使うように切り替える手順です。
---

# MFA なしで使っている場合の MFA への切り替え

{% hint style="warning" %}
本手順の対象者：\
MFA なしで AWS KMS の N Wallet を使っている組織の、インフラ担当と N Wallet を使う人（N Board の二要素認証(2FA)を使っていても対象です）
{% endhint %}

次の順番で行ってください。各手順の詳しい操作は、リンク先のページにあります。

## 手順

1. **N Wallet を使う人**: N Wallet を最新版に更新する（[N Walletの手動アップデート](update-n-wallet.md)）。同じアクセスキーを N Suite モバイルアプリでも使っている場合は、モバイルアプリも v1.4.9 以降に更新する
2. **インフラ担当**: 各 IAM ユーザーに、期限付きの MFA 登録用ポリシーを付ける（[IAMユーザーの作成](create-iam-user-for-signing.md)の手順4、またはツールの [`allow-mfa-registration`](kms-mfa-tool.md)）
3. **N Wallet を使う人**: 期限内に、「N Cloud Key 管理」→ 鍵のメニュー →「MFA 設定」で MFA を設定する（[MFA 設定](n-wallet-mfa-settings.md)）
   * 同じ IAM ユーザーを複数人で使っている場合、2人目以降は、インフラ担当が IAM コンソールで MFA デバイスを登録し、本人が「ARN を入力」で設定する（[複数人で N Wallet を使う場合](multiple-signers.md)）
   * ほかの PC・ブラウザやモバイルアプリでも同じアクセスキーを使っている場合は、そちらでも「ARN を入力」で同じ ARN を設定する（モバイルアプリの操作は[MFA 設定](n-wallet-mfa-settings.md)の「モバイルアプリの場合」）
4. **インフラ担当**: IAM コンソールで、各 IAM ユーザーの「Security credentials」に MFA デバイスが登録されたことを確認する
5. **インフラ担当**: 各 IAM ユーザーに、MFA なしの署名をすべての鍵で拒否するインラインポリシー `NsuiteRequireMfa` を付ける（ツールの [`require-mfa`](kms-mfa-tool.md)、または手作業で[IAMポリシーの作成](create-iam-policy-for-signing.md)の「すでに MFA なしで N Wallet を使っている場合」の JSON を貼る。どちらでも同じポリシーが付きます）
   * 先に、N Wallet を使う人に、N Wallet とモバイルアプリ以外の署名で同じ IAM ユーザーのアクセスキーを使っていないか確かめる。使っている場合は、先に IAM ユーザーを分ける（MFA が必要かは IAM ユーザーごとに決まるため、同じ IAM ユーザーで N Wallet だけ MFA 必須にすることはできません）
6. **N Wallet を使う人**: ブラウザ（モバイルアプリ）を開き直し、認証アプリのコードを入力して署名できることを確認する（[MFA を設定した N Cloud Key で署名する](sign-with-mfa.md)）

{% hint style="danger" %}
N Wallet を使う人全員が MFA を設定する前に手順5を行うと、MFA を設定していない人は署名できなくなります。手順5のあとは、その IAM ユーザーはどの鍵でも MFA なしでは署名できません。MFA を設定していないモバイルアプリ、v1.4.9 より前のモバイルアプリ、ほかの署名で同じ IAM ユーザーのアクセスキーを使っていると、それも署名できなくなります。
{% endhint %}

{% hint style="info" %}
IAM コンソールで MFA デバイスを登録し、「ARN を入力」で設定してもらった場合は、設定し終えたことを本人に確認してから手順5を行ってください。
{% endhint %}

## 完了の確認

N Wallet を使う人全員の「N Cloud Key 管理」（モバイルアプリではアクセスキーの一覧）で、すべての N Cloud Key に「MFA 設定済み」が表示され、「MFA なしで署名できます」が表示されていなければ完了です。

{% hint style="info" %}
「MFA 設定済み」なのに「MFA なしで署名できます」が残る場合は、手順5が済んでいないか、MFA なしで署名できる経路が残っています（[MFA 設定と「MFA なしで署名できます」の警告](n-wallet-mfa-settings.md)）。
{% endhint %}
