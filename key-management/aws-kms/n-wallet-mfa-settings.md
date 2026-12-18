---
description: 登録済みの AWS KMS の N Cloud Key に、N Wallet とモバイルアプリで MFA を設定する手順と、「MFA なしで署名できます」の警告が出たときの対応です。
---

# MFA 設定と「MFA なしで署名できます」の警告

{% hint style="warning" %}
本手順の対象者：\
N Wallet・N Suite モバイルアプリを使う人
{% endhint %}

MFA を使わずに登録した N Cloud Key にも、後から MFA を設定できます。「N Cloud Key 管理」で、対象の N Cloud Key の右側の「･･･」から「MFA 設定」を選択します。

<figure><img src="../../.gitbook/assets/n-wallet-n-cloud-key-menu.png" alt="N Cloud Key のメニュー。アドレスのリストを更新、名前設定、MFA 設定、別の環境で使う、削除" width="357"><figcaption><p>N Cloud Key のメニュー</p></figcaption></figure>

「MFA 設定」には、「QR コードで登録」と「ARN を入力」の2つのタブがあります。

| その IAM ユーザーの状態 | 使うタブ |
| --- | --- |
| MFA デバイスがまだ無い | QR コードで登録 |
| MFA デバイスがある（ほかの PC・ブラウザで使っている、2人目以降、IAM コンソールで登録済み） | ARN を入力 |

## QR コードで登録する

{% hint style="info" %}
事前に、インフラ担当がその IAM ユーザーに[期限付きの MFA 登録用ポリシー](create-iam-user-for-signing.md)を付けている必要があります。その期限内に登録してください。
{% endhint %}

1. 「QR コードで登録」タブで「QR コードを作成」をクリックします
2. 表示された QR コードを、**自分のスマホの認証アプリ**（Google Authenticator、Microsoft Authenticator、1Password など）で読み取ります
3. 認証アプリに表示されるコードを「今のコード」に、次に切り替わったコード（30秒ごと）を「次のコード」に入力し、「登録」をクリックします。切り替わりまでの秒数は画面に表示されます

MFA デバイスの ARN は自動で保存されます。「MFA デバイスを登録しました。次の署名から、認証アプリのコードを求めます。」と表示されれば完了です。

<figure><img src="../../.gitbook/assets/n-wallet-mfa-settings-qr-tab.png" alt="MFA 設定の QR コードで登録タブ" width="357"><figcaption><p>「QR コードで登録」タブ</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/n-wallet-mfa-settings-qr-shown.png" alt="QR コードと、今のコード・次のコードの入力欄。次のコードに切り替わるまでの秒数が出ている" width="357"><figcaption><p>QR コードを作成したところ（画像の QR コードはダミーです）</p></figcaption></figure>

{% hint style="danger" %}
QR コードは MFA の秘密情報そのものです。アクセスキーやパスワードと同じように扱い、ほかの人に見せたり、撮影したりしないでください（N Wallet は QR コードを保存せず、登録の後や画面を閉じたときに破棄します）。
{% endhint %}

{% hint style="info" %}
* **N Wallet の QR コードで登録できるのは、その IAM ユーザーの1台目の MFA デバイスだけです。** AWS の仕様で、2台目以降は既存の MFA デバイスで認証しないと有効化できないためです。2台目以降は、インフラ担当に IAM コンソールで登録してもらい、「ARN を入力」で設定してください。
* 「MFA デバイスを登録する権限がありません。」と表示された場合は、MFA 登録用のポリシーが付いていないか、期限が切れています。インフラ担当に付け直してもらい、期限内に登録してください。
* N Wallet が作る MFA デバイスの名前は `nwallet-<IAM ユーザー名>-<UTC の日時>` です。IAM コンソールで、N Wallet が作ったものと分かります。
* QR コードを作成した後、登録せずにやめた場合は、有効化されていない MFA デバイスが AWS に残ります。インフラ担当に、IAM コンソールで削除してもらってください。
{% endhint %}

## ARN を入力する

1. 「ARN を入力」タブを開きます
2. 「MFA デバイスの ARN」に、ARN（`arn:aws:iam::…:mfa/…`）を入力します。ARN は、IAM コンソールのユーザーの「セキュリティ認証情報」（Security credentials）で確認できます（分からない場合は、インフラ担当に確認してください）
3. 「MFA コード」に、認証アプリに表示されている6桁のコードを入力し、「保存」をクリックします

<figure><img src="../../.gitbook/assets/n-wallet-mfa-settings-arn-tab.png" alt="MFA 設定の ARN を入力タブ" width="357"><figcaption><p>「ARN を入力」タブ（画像の ARN は例の値です）</p></figcaption></figure>

MFA を設定した N Cloud Key は、「N Cloud Key 管理」の一覧に「MFA 設定済み」と表示されます。

## モバイルアプリの場合

ドロワーの「秘密鍵管理」→「その他」タブで、対象のアクセスキーの右側の「・・・」から「MFA 設定」を選択します。タブは「新しく登録」と「ARN を入力」です。

<figure><img src="../../.gitbook/assets/mobile-kms-mfa-key-menu.png" alt="アクセスキーのメニュー。別の環境で使う、MFA 設定、削除" width="300"><figcaption><p>アクセスキーのメニュー</p></figcaption></figure>

### 新しく登録する

モバイルアプリでは、QR コードのかわりにセットアップキーを認証アプリに入力します。

1. 「新しく登録」タブで「セットアップキーを作成」をタップします
2. 認証アプリで「セットアップキーを入力」を選び、「1. 認証アプリのセットアップ」のアカウント名・セットアップキーを「コピー」して貼り付け、鍵の種類は「時間ベース」を選びます
3. 「2. コード入力」の「今のコード」と、次に切り替わったコードを「次のコード」に入力し、「登録」をタップします

<figure><img src="../../.gitbook/assets/mobile-kms-mfa-setup-key.png" alt="1. 認証アプリのセットアップ。アカウント名、セットアップキー、鍵の種類" width="300"><figcaption><p>「1. 認証アプリのセットアップ」（画像のセットアップキーはダミーです）</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/mobile-kms-mfa-setup-codes.png" alt="2. コード入力。今のコードと次のコード" width="300"><figcaption><p>「2. コード入力」</p></figcaption></figure>

{% hint style="danger" %}
セットアップキーは MFA の秘密情報です。ほかの人に見せたり、撮影したりしないでください。
{% endhint %}

### ARN を入力する

「ARN を入力」タブで、「MFA デバイスの ARN」と認証アプリの6桁のコードを入力し、「保存」をタップします。

<figure><img src="../../.gitbook/assets/mobile-kms-mfa-arn.png" alt="ARN を入力のタブ。MFA デバイスの ARN と MFA コード" width="300"><figcaption><p>「ARN を入力」（画像の ARN は例の値です）</p></figcaption></figure>

### 一覧の表示

一覧のアクセスキーの行に、「MFA 設定済み」または「MFA 未設定」と、MFA なしで署名できる場合は「MFA なしで署名できます」が表示されます。N Wallet のホーム画面のような上部の警告はありません。

<figure><img src="../../.gitbook/assets/mobile-kms-mfa-key-list-status.png" alt="秘密鍵管理のその他タブ。MFA 設定済みの鍵と、MFA 未設定で MFA なしで署名できますの鍵" width="300"><figcaption><p>「秘密鍵管理」の「その他」タブ</p></figcaption></figure>

## 「MFA なしで署名できます」の警告

MFA なしで署名できる N Cloud Key があると、N Wallet は次の2か所に警告を表示します。

* **ホーム画面の上部**: 「MFA なしで署名できる N Cloud Key があります（N Cloud Key の名前）。」と「N Cloud Key 管理を開く」
* **「N Cloud Key 管理」の N Cloud Key の行**: 「MFA なしで署名できます」

<figure><img src="../../.gitbook/assets/n-wallet-home-mfa-warning.png" alt="ホーム画面の上部の警告。MFA なしで署名できる N Cloud Key があります" width="357"><figcaption><p>ホーム画面の上部の警告</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/n-wallet-n-cloud-key-list-mfa-status.png" alt="N Cloud Key 管理の一覧。MFA なしで署名できますの警告と MFA 設定済みの表示" width="357"><figcaption><p>「N Cloud Key 管理」の一覧（画像の N Cloud Key の名前は撮影用です）</p></figcaption></figure>

警告が出る理由と対応は、次の2つです。

| 「N Cloud Key 管理」の表示 | 理由 | 対応 |
| --- | --- | --- |
| 「MFA 設定済み」が無い | MFA を設定していません | 鍵のメニューの「MFA 設定」で MFA を設定してください（このページの手順） |
| 「MFA 設定済み」がある | N Wallet では MFA を設定していますが、AWS の設定で MFA なしでも署名できる状態です | インフラ担当に、MFA なしの署名を塞いでもらってください（[IAMポリシーの作成](create-iam-policy-for-signing.md)の手順9・10。原因はツールの [`check`](kms-mfa-tool.md) で分かります） |

{% hint style="info" %}
N Wallet は、ホーム画面や「N Cloud Key 管理」を開いたときなどに、MFA なしでの署名が AWS に拒否されるかを確かめています（実際には署名しません）。インフラ担当が AWS の設定を直した後は、次に画面を開いたときに、確かめ直した結果が表示されます。
{% endhint %}

## スマホを替えた・なくしたとき

認証アプリのコードを新しいスマホに移せた場合（認証アプリの移行機能や、1Password などの同期）は、N Wallet では何もしなくて構いません。MFA デバイスの ARN は変わりません。

移せない場合（スマホをなくした、移さずに初期化した）は、MFA デバイスを登録し直します。

1. **N Wallet を使う人**: インフラ担当に連絡する
2. **インフラ担当**: IAM コンソールで、その IAM ユーザーの「Security credentials」→「Multi-factor authentication (MFA)」から、使えなくなった MFA デバイスを選んで「Remove」をクリックする
3. **インフラ担当**: 次のどちらかを行う
   * その IAM ユーザーの MFA デバイスが0台になった: [期限付きの MFA 登録用ポリシー](create-iam-user-for-signing.md)を付け直す（ツールなら [`allow-mfa-registration`](kms-mfa-tool.md)）
   * ほかの人の MFA デバイスが残っている: 「Assign MFA device」で新しいスマホを登録し、ARN を伝える（[複数人で N Wallet を使う場合](multiple-signers.md)）
4. **N Wallet を使う人**: 「MFA 設定」で、手順3の1つ目なら「QR コードで登録」（モバイルアプリでは「新しく登録」）、2つ目なら「ARN を入力」で設定する。ほかの PC・ブラウザやモバイルアプリでも同じアクセスキーを使っている場合は、そちらでも「ARN を入力」で新しい ARN を設定する

{% hint style="warning" %}
AWS で MFA を必須にしている場合、手順2から手順4が終わるまでは署名できません。
{% endhint %}

{% hint style="info" %}
スマホだけをなくした場合、アクセスキーが漏れていなければ、拾った人は署名できません。PC もなくした場合は、アクセスキーも止めてください（[IAMユーザーの作成](create-iam-user-for-signing.md)の「アクセスキーを止める・作り直す」）。
{% endhint %}
