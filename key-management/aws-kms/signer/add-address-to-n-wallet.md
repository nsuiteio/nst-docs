---
description: 登録済みの N Wallet・N Suite モバイルアプリに AWS KMS のアクセスキー（N Cloud Key）を追加する方法と、登録済みのアクセスキーのアドレスを更新する方法です。
---

# アドレスを追加・更新する

{% hint style="warning" %}
本手順の対象者：\
署名する人（N Wallet・N Suite モバイルアプリ）
{% endhint %}

## アクセスキー（N Cloud Key）を追加する

{% tabs %}
{% tab title="N Wallet" %}
**① アカウント一覧を開く**

ホーム画面の右上のアイコンをクリックすると、②のようにアカウント一覧が表示されます。

<figure><img src="../../../.gitbook/assets/n-wallet-home-mfa-warning.png" alt="ホーム画面の上部。右上にアカウントのアイコンがある" width="357"><figcaption><p>ホーム画面の上部（MFA なしで署名できる N Cloud Key があると、このように警告が表示されます）</p></figcaption></figure>

**②「N Cloud Key 管理」をクリック**

<figure><img src="../../../.gitbook/assets/n-wallet-accounts-list.png" alt="アカウント一覧" width="357"><figcaption><p>アカウント一覧（画像のアドレスは架空の値です）</p></figcaption></figure>

**③「N Cloud Key 追加」をクリック**

<figure><img src="../../../.gitbook/assets/n-wallet-n-cloud-key-list-mfa-status.png" alt="N Cloud Key 管理の一覧と N Cloud Key 追加" width="357"><figcaption><p>「N Cloud Key 管理」</p></figcaption></figure>

**④「Amazon Web Services」を選択する**

<figure><img src="../../../.gitbook/assets/n-wallet-n-cloud-key-add-type-select.png" alt="タイプ選択。Amazon Web Services とハードウェアウォレット" width="357"><figcaption><p>「タイプ選択」</p></figcaption></figure>
{% endtab %}

{% tab title="モバイルアプリ" %}
ドロワーの「秘密鍵管理」→「その他」タブ →「AWS アクセスキーを追加」をタップします。

<figure><img src="../../../.gitbook/assets/mobile-kms-mfa-key-list-status.png" alt="秘密鍵管理のその他タブ。アクセスキーの一覧と AWS アクセスキーを追加" width="300"><figcaption><p>「秘密鍵管理」の「その他」タブ</p></figcaption></figure>
{% endtab %}
{% endtabs %}

この後の、AWSの認証情報の入力、MFA の使い方の選択、「アドレスを取得」は、[アクセスキーを登録する](register-aws-kms-address-in-n-wallet.md)の②以降と同じです。

## 登録済みのアクセスキーのアドレスを更新する

AWS KMS に鍵を追加した場合などは、アクセスキーごとにアドレスを取得し直します。MFA を設定したアクセスキーで、コードの入力から時間がたっている場合は、MFA のコードを求められます。認証アプリに表示されている6桁のコードを入力してください。

{% tabs %}
{% tab title="N Wallet" %}
**①「N Cloud Key 管理」で、更新する N Cloud Key の右側の「･･･」から「アドレスのリストを更新」を選択**

<figure><img src="../../../.gitbook/assets/n-wallet-n-cloud-key-menu.png" alt="N Cloud Key のメニュー。アドレスのリストを更新、名前設定、MFA 設定、別の環境で使う、削除" width="357"><figcaption><p>N Cloud Key のメニュー</p></figcaption></figure>

**②「鍵を選択」画面で「アドレスを取得」をクリック**

その N Cloud Key だけの「鍵を選択」画面が開きます。

<figure><img src="../../../.gitbook/assets/n-wallet-kms-key-selection-refresh.png" alt="アドレスのリストを更新で開く鍵を選択画面" width="357"><figcaption><p>「アドレスのリストを更新」で開く「鍵を選択」画面</p></figcaption></figure>

**③ 使う鍵を選んで「保存」をクリック**

登録済みの鍵は選ばれた状態で、新しく見つかった鍵は選ばれていない状態で表示されます。追加する鍵を選んで、「保存」をクリックします。「アドレスのリストを更新しました。」と表示されれば完了です。

{% hint style="warning" %}
登録済みの鍵の選択を外して保存すると、そのアドレスは N Wallet のアカウント一覧から外れます（AWS KMS の鍵は削除されません）。
{% endhint %}

{% hint style="info" %}
以前のアカウント一覧にあった「リストを更新」ボタンは無くなりました。MFA を設定した N Cloud Key ごとにコードが必要なため、アドレスは N Cloud Key ごとに更新します。
{% endhint %}
{% endtab %}

{% tab title="モバイルアプリ" %}
「秘密鍵管理」→「その他」タブで、更新するアクセスキーの「N addresses」をタップして鍵の画面（「アドレス」）を開き、「リストを更新」をタップします。
{% endtab %}
{% endtabs %}
