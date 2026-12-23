---
description: AWS KMS
---

# AWS KMS

AWS KMS で管理する秘密鍵を、N Wallet（Chrome 拡張）や N Suite モバイルアプリから使って署名できます。アプリには、署名の権限を持つ IAM ユーザーのアクセスキーを登録します。

## MFA（多要素認証）

N Wallet に登録するアクセスキー（N Cloud Key）ごとに、任意で MFA を設定できます。MFA を設定した N Cloud Key では、署名の前にスマホの認証アプリに表示される6桁のコードを入力します。

さらに、インフラ担当が KMS の許可に MFA の条件を付けると、**アクセスキーが単体で漏れても、それだけでは署名できなくなります**。N Wallet の登録画面でも、MFA を使うことを標準にしています。

* 使える認証方式は、認証アプリ（Google Authenticator、Microsoft Authenticator、1Password など）の時刻ベースのコード（TOTP）だけです。物理キーやパスキーは使えません（AWS の仕様で、MFA で保護した API の利用は U2F セキュリティキーに対応していないため）。
* 正しいコードを入力すると、その後およそ1時間はコードなしで署名できます。
* MFA を設定しない N Cloud Key の動きは、これまでと変わりません。
* MFA は、N Wallet（Chrome 拡張）と N Suite モバイルアプリ（v1.4.9 以降）で使えます。

### MFA の状態

MFA は、署名する人の設定と、インフラ担当の AWS の設定がそろって初めて効きます。

| 状態 | 表示 | アクセスキーだけが漏れたとき | 次にやること |
| --- | --- | --- | --- |
| MFA を設定していない | 「MFA なしで署名できます」 | 署名される | 署名する人が[MFA を設定する](signer/n-wallet-mfa-settings.md)を行う |
| N Wallet だけで設定した | 「MFA 設定済み」と「MFA なしで署名できます」 | 署名される | インフラ担当が MFA なしの署名を塞ぐ（[IAMポリシーの作成](infra/create-iam-policy-for-signing.md)の「2. MFA なしで署名できる経路が無いか確かめる」） |
| AWS でも MFA を必須にした | 「MFA 設定済み」だけ | 署名されない | なし |

表示は、N Wallet では「N Cloud Key 管理」、モバイルアプリでは「秘密鍵管理」の「その他」タブに出ます（モバイルアプリでは、1行目は「MFA 未設定」とも表示されます）。

{% hint style="warning" %}
この MFA は、N Board へのログインに使う[二要素認証(2FA)](../../setup/admin/two-factor-authentication.md)とは別のものです。N Board の 2FA を有効にしていても、アクセスキーでの署名は保護されません。
{% endhint %}

## 読む人ごとのページ

### インフラ担当（AWS の管理者）

秘密鍵を作り、署名に使う IAM ユーザーとアクセスキーを発行します。[インフラ担当の設定](infra/README.md)の順番で行ってください。

### 署名する人

アプリにアクセスキーを登録し、署名します。[署名する人の操作](signer/README.md)の順番で行ってください。

{% hint style="info" %}
**これまで MFA なしで使っていて、MFA に切り替える場合**\
[MFA なしで使っている場合の MFA への切り替え](enable-mfa-for-existing-users.md)の順番で行ってください。
{% endhint %}

### 困ったとき

表示されたメッセージや、スマホの機種変更・人が抜けたときなどの対応は、[MFA のよくある質問・困ったとき](mfa-faq.md)にまとめています。
