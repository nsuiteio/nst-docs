---
description: AWS KMS の鍵で署名するためのアプリ（N Wallet または N Suite モバイルアプリ）を用意する手順です。
---

# アプリを用意する

{% hint style="warning" %}
本手順の対象者：\
署名する人
{% endhint %}

AWS KMS の鍵での署名には、N Wallet（Google Chrome の拡張機能）か N Suite モバイルアプリを使います。どちらでも、同じアクセスキーと MFA を使えます。

{% tabs %}
{% tab title="N Wallet" %}
{% hint style="info" %}
本手順は、Google Chromeから行ってください。
{% endhint %}

{% hint style="warning" %}
お使いのGoogle ChromeにMetaMaskがインストールされている場合、N Walletが正しく動作しません。\
MetaMaskがインストールされている場合は、新しくGoogle Chromeのプロファイルを作成し、作成したプロファイルに切り替えて、N Walletをインストールしてください。

**プロファイルの作成手順**

[https://support.google.com/a/users/answer/9310451?hl=ja\&sjid=6087287761052227599-NC#createprofiles](https://support.google.com/a/users/answer/9310451?hl=ja\&sjid=6087287761052227599-NC#createprofiles)
{% endhint %}

① Google Chromeにて、Chrome ウェブストアのN Walletページにアクセス

**N Walletページ**

[https://chrome.google.com/webstore/detail/n-wallet/fmpjabbciljgnieepgfiikeobnakdhcg?hl=ja\&authuser=0](https://chrome.google.com/webstore/detail/n-wallet/fmpjabbciljgnieepgfiikeobnakdhcg?hl=ja\&authuser=0)

② 「Chrome に追加」ボタンをクリック

![](<../../../.gitbook/assets/Screen Shot 2022-02-10 at 14.54.44.png>)

N Wallet は自動で更新されます。すぐに新しい版を使いたい場合は、[N Walletの手動アップデート](update-n-wallet.md)を行ってください。
{% endtab %}

{% tab title="モバイルアプリ" %}
App Store または Google Play から、N Suite アプリをインストールします。

* Apple：[https://apps.apple.com/us/app/n-suite-app/id6451965451](https://apps.apple.com/us/app/n-suite-app/id6451965451)
* Android：[https://play.google.com/store/apps/details?id=io.nsuite.app](https://play.google.com/store/apps/details?id=io.nsuite.app)

MFA を使うには、v1.4.9 以降が必要です。インストール済みの場合は、ストアから最新版に更新してください。ログイン方法などは、[スマートフォンアプリについて](../../../mobile/mobile-app.md)を見てください。
{% endtab %}
{% endtabs %}
