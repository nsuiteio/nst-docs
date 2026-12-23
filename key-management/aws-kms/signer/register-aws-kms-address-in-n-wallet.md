---
description: AWS KMS のアクセスキー（N Cloud Key）を N Wallet または N Suite モバイルアプリに登録し、AWS KMS の鍵のアドレスを取得する手順です。
---

# アクセスキーを登録する

{% hint style="warning" %}
本手順の対象者：\
署名する人（N Wallet・N Suite モバイルアプリ）
{% endhint %}

{% hint style="info" %}
本手順を行う前に、AWSで秘密鍵の作成を行うご担当者（インフラ担当）から、AWSの認証情報（`Access Key ID` と`Secret Access Key` ）を受け取ってください。詳細は秘密鍵の管理者向け手順を確認してください。

MFA を使う場合は、あわせて次のどちらかが必要です。

* MFA デバイスを新しく登録する場合: インフラ担当が、その IAM ユーザーに[期限付きの MFA 登録用ポリシー](../infra/create-iam-user-for-signing.md)を付けていること。**その期限内に**本手順を行ってください（アクセスキーを受け取るときに、インフラ担当と時間を合わせてください）
* すでに MFA デバイスがある場合: その MFA デバイスの ARN（インフラ担当に確認してください）
{% endhint %}

{% hint style="info" %}
ほかの環境で使っている N Wallet・モバイルアプリから移す場合は、[別の環境で使う](use-on-another-pc.md)の手順で登録してください。
{% endhint %}

## ① 登録画面を開く

{% tabs %}
{% tab title="N Wallet" %}
初期設定の「秘密鍵管理サービス」で「Amazon Web Service」を選択します。初期設定が済んでいる場合は、[アドレスを追加・更新する](add-address-to-n-wallet.md)の手順で「N Cloud Key 追加」から開きます。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-initial-service-select.png" alt="初期設定の秘密鍵管理サービスの選択。Amazon Web Service とハードウェアウォレット" width="357"><figcaption><p>秘密鍵管理サービスの選択</p></figcaption></figure>
{% endtab %}

{% tab title="モバイルアプリ" %}
v1.4.9 以降のモバイルアプリで、ドロワーの「秘密鍵管理」→「その他」タブ →「AWS アクセスキーを追加」をタップします。
{% endtab %}
{% endtabs %}

## ② 認証情報を入力し、MFA の使い方を選ぶ

AWSの認証情報（`Access Key ID` と `Secret Access Key`）を入力し、「MFA」で使い方を3つから選びます。**MFA を使うことをおすすめします**（最初は「新しく登録する」が選ばれています）。

| その IAM ユーザーの状態 | 選ぶもの | 次の手順 |
| --- | --- | --- |
| MFA デバイスがまだ無い | 新しく登録する | ③-A |
| MFA デバイスがある（ほかの環境で使っている、2人目以降、IAM コンソールで登録済み） | ARN を入力（N Wallet では「ほかの PC・ブラウザで使っている」、モバイルアプリでは「ほかの端末で使っている」） | ③-B |
| MFA を使わない | MFA を使わない | ④ |

{% tabs %}
{% tab title="N Wallet" %}
「名前」は任意です（入力しない場合は「N Cloud Key 1」のような名前になります）。選んだら「登録」をクリックします。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-register-form-mfa-qr.png" alt="初期設定の登録フォーム。MFA は新しく登録する（QR コード）が選ばれている" width="357"><figcaption><p>「新しく登録する（QR コード）」を選んだとき</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/n-wallet-kms-register-form-mfa-arn.png" alt="初期設定の登録フォーム。MFA はほかの PC・ブラウザで使っている（ARN を入力）が選ばれている" width="357"><figcaption><p>「ほかの PC・ブラウザで使っている（ARN を入力）」を選んだとき</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/n-wallet-kms-register-form-mfa-none.png" alt="初期設定の登録フォーム。MFA を使わないを選ぶと赤い注意が表示される" width="357"><figcaption><p>「MFA を使わない」を選んだとき</p></figcaption></figure>
{% endtab %}

{% tab title="モバイルアプリ" %}
「アクセスキー」と「シークレットアクセスキー」を入力し、選んだら「追加」をタップします。

<figure><img src="../../../.gitbook/assets/mobile-kms-mfa-add-key-mode.png" alt="アクセスキー追加の画面。MFA は新しく登録する、ほかの端末で使っている（ARN を入力）、MFA を使わないの3つ" width="300"><figcaption><p>「アクセスキー追加」</p></figcaption></figure>
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
「MFA を使わない」を選ぶと、アクセスキーが盗まれたときに、それだけで署名されるおそれがあります。また、AWS のポリシーで KMS の利用に MFA を必須にしている場合は登録できません。
{% endhint %}

## ③-A MFA デバイスを新しく登録する（「新しく登録する」を選んだ場合）

続けて表示される画面で、MFA デバイスを登録します。N Wallet は QR コード、モバイルアプリはセットアップキーを認証アプリに入力します。

{% tabs %}
{% tab title="N Wallet" %}
1. 表示された QR コードを、**自分のスマホの認証アプリ**（Google Authenticator、Microsoft Authenticator、1Password など）で読み取ります
2. 認証アプリに表示されているコードを「今のコード」に入力します。次のコードに切り替わるまでの秒数が表示されます
3. 認証アプリのコードが次に切り替わったら（30秒ごと）、新しいコードを「次のコード」に入力し、「登録」をクリックします

<figure><img src="../../../.gitbook/assets/n-wallet-mfa-qr-registration.png" alt="MFA の QR コードと、今のコード・次のコードの入力欄" width="357"><figcaption><p>QR コードの画面（画像の QR コードはダミーです）</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/n-wallet-mfa-qr-registration-first-code.png" alt="今のコードを入力すると、次のコードに切り替わるまでの秒数が表示される" width="357"><figcaption><p>今のコードを入力したところ</p></figcaption></figure>

「次のコード」に「今のコード」と同じものを入力すると、「今のコードと同じです。」と表示されます。コードが切り替わるのを待って、新しいコードを入力してください。

<figure><img src="../../../.gitbook/assets/n-wallet-mfa-qr-registration-same-code.png" alt="同じコードを2回入力したときの案内" width="357"><figcaption><p>同じコードを2回入力したとき</p></figcaption></figure>
{% endtab %}

{% tab title="モバイルアプリ" %}
1. 認証アプリで「セットアップキーを入力」を選び、「1. 認証アプリのセットアップ」のアカウント名・セットアップキーを「コピー」して貼り付け、鍵の種類は「時間ベース」を選びます
2. 「2. コード入力」の「今のコード」と、次に切り替わったコードを「次のコード」に入力し、「登録」をタップします
3. 「MFA デバイスを登録しました。」と表示されたら、「閉じる」をタップします

画面の詳細は、[MFA を設定する](n-wallet-mfa-settings.md)の「新しく登録する」を見てください。
{% endtab %}
{% endtabs %}

MFA デバイスの ARN は自動で保存され、④に移ります。

{% hint style="danger" %}
QR コードとセットアップキーは MFA の秘密情報そのものです。アクセスキーやパスワードと同じように扱い、ほかの人に見せたり、撮影したりしないでください（アプリは保存しません）。
{% endhint %}

{% hint style="info" %}
* 「MFA デバイスを登録する権限がありません。」と表示された場合は、MFA 登録用のポリシーが付いていないか、期限が切れています。インフラ担当に付け直してもらい、期限内に登録してください。
* 新しく登録できるのは、その IAM ユーザーの1台目の MFA デバイスだけです。すでに MFA デバイスがある場合は、「ARN を入力」を選んでください。
* 登録せずにやめた場合は、有効化されていない MFA デバイスが AWS に残ります。インフラ担当に、IAM コンソールで削除してもらってください。
{% endhint %}

## ③-B MFA デバイスの ARN を入力する（「ARN を入力」を選んだ場合）

「MFA デバイスの ARN」に、ARN（`arn:aws:iam::…:mfa/…`）を入力します。ARN は、インフラ担当に確認してください（IAM コンソールのユーザーの「セキュリティ認証情報」（Security credentials）で確認できます）。認証アプリのコードは、この後の④で入力します。

{% tabs %}
{% tab title="N Wallet" %}
「登録」の後の画面で ARN を入力し、「登録」をクリックします。

<figure><img src="../../../.gitbook/assets/n-wallet-mfa-arn-input.png" alt="MFA デバイスの ARN の入力画面" width="357"><figcaption><p>MFA デバイスの ARN を入力する画面</p></figcaption></figure>
{% endtab %}

{% tab title="モバイルアプリ" %}
「ほかの端末で使っている（ARN を入力）」を選ぶと表示される「MFA デバイスの ARN」に入力してから、「追加」をタップします。
{% endtab %}
{% endtabs %}

## ④ アドレスを取得する

登録した直後は、まだアドレスがありません。「アドレスを取得」を押します。MFA を設定した場合は、MFA のコードを求められるので、認証アプリに表示されている6桁のコードを入力します。

{% hint style="warning" %}
③-A で新しく登録した場合は、登録に使ったコードは使えません（一度使ったコードは、AWS が再度の利用を認めません）。**認証アプリのコードが次に切り替わってから**、新しいコードを入力してください。
{% endhint %}

{% tabs %}
{% tab title="N Wallet" %}
「鍵を選択」画面の中央の「アドレスを取得」をクリックします。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-key-selection-empty.png" alt="鍵を選択画面。まだアドレスを取得していませんと、アドレスを取得ボタン" width="357"><figcaption><p>登録直後の「鍵を選択」画面</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/n-wallet-kms-get-addresses-mfa-code.png" alt="アドレスを取得するための MFA コードの入力" width="357"><figcaption><p>アドレスの取得で MFA のコードを求められる</p></figcaption></figure>

AWS KMS の鍵が一覧で表示されます（鍵の名前、アドレス、リージョン）。最初はすべての鍵が選ばれています。N Wallet で使わない鍵があれば選択を外し、「登録」をクリックします。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-key-selection-list.png" alt="鍵を選択画面。取得した鍵の一覧と登録ボタン" width="357"><figcaption><p>アドレスを取得した後の「鍵を選択」画面（画像のアドレスは架空の値です）</p></figcaption></figure>

「アドレスを取得」をクリックする前に画面を閉じても、次に N Wallet を開いたときに「鍵を選択」画面から再開できます。
{% endtab %}

{% tab title="モバイルアプリ" %}
「追加」の後に開く鍵の画面（「アドレス」）で、「まだアドレスを取得していません」の下の「アドレスを取得」をタップします。取得したアドレスが一覧に表示されれば完了です。
{% endtab %}
{% endtabs %}

以上で登録は完了です。MFA を設定したアクセスキーでは、次の署名から認証アプリのコードを求められます（[MFA のコードを入力して署名する](sign-with-mfa.md)）。

## うまくいかないとき

**「アドレスが見つかりませんでした」と表示される**

そのアクセスキーで使える AWS KMS の鍵がありません。インフラ担当に、AWS の鍵と権限を確認してもらい、「アドレスを取得」を押し直してください。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-key-selection-zero.png" alt="アドレスが見つかりませんでした" width="357"><figcaption><p>使えるアドレスが無いとき（N Wallet）</p></figcaption></figure>

**「アドレスを取得できませんでした」と表示される**

アクセスキーと通信状況を確認して、「アドレスを取得」を押し直してください。AWS のポリシーで KMS の利用に MFA を必須にしている場合は、MFA を設定してから取得し直してください（[MFA を設定する](n-wallet-mfa-settings.md)）。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-key-selection-error.png" alt="アドレスを取得できませんでした" width="357"><figcaption><p>取得に失敗したとき（N Wallet）</p></figcaption></figure>

**「MFA のコードを入力しましたが、AWS にアドレスの取得を拒否されました。」と表示される**

インフラ担当に、KMS の許可（`aws:MultiFactorAuthAge` など）を確認してもらってください（[IAMポリシーの作成](../infra/create-iam-policy-for-signing.md)の「1. ポリシーを作る」）。
