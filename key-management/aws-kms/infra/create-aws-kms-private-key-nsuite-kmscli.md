---
description: N Suite で署名に使う AWS KMS の秘密鍵を、手元の PC（macOS・Windows）で nsuite-kmscli を使って作る手順です。
---

# AWS KMS の秘密鍵の作成（手元の PC・nsuite-kmscli）

{% hint style="warning" %}
本手順の対象者：\
AWS KMS の鍵を作る AWS の管理者（インフラ担当）
{% endhint %}

{% hint style="info" %}
AWS CloudShell が使える場合は、[AWS KMS の秘密鍵の作成（ツール kms-key）](kms-key-tool.md)のほうが簡単です。AWS CLI のインストール、鍵を作るための IAM ユーザーとアクセスキーの発行が要りません。どちらで作った鍵も同じように使えます。
{% endhint %}

{% hint style="info" %}
2本目以降の鍵を作る場合（AWS CLI と nsuite-kmscli が入っている場合）は、「2. 鍵を作るためのアクセスキーを作る」の④から行ってください。
{% endhint %}

## 1. AWS CLI をインストールする

{% tabs %}
{% tab title="macOS" %}
1. [AWSCLIV2.pkg](https://awscli.amazonaws.com/AWSCLIV2.pkg) をダウンロードする
2. ダウンロードしたファイルをダブルクリックし、画面の指示に従ってインストールする
{% endtab %}

{% tab title="Windows" %}
1. [AWSCLIV2.msi](https://awscli.amazonaws.com/AWSCLIV2.msi) をダウンロードする
2. ダウンロードしたファイルをダブルクリックし、画面の指示に従ってインストールする
{% endtab %}
{% endtabs %}

## 2. 鍵を作るためのアクセスキーを作る

AWS マネジメントコンソールの IAM の画面で行います。

① 「Users」→「Create user」をクリックし、「User name」に名前（例: `kms-key-creator`）を入力して「Next」をクリック

<figure><img src="../../../.gitbook/assets/image (7).png" alt="Specify user details の画面。User name を入力し Next をクリック"><figcaption></figcaption></figure>

② 「Attach policies directly」を選び、`AWSKeyManagementServicePowerUser` にチェックを入れて「Next」をクリック

<figure><img src="../../../.gitbook/assets/image (8).png" alt="Set permissions の画面。AWSKeyManagementServicePowerUser にチェック"><figcaption><p>「power」で検索すると見つけやすくなります</p></figcaption></figure>

③ 「Create user」をクリック

<figure><img src="../../../.gitbook/assets/image (9).png" alt="Review and create の画面。Create user をクリック"><figcaption></figcaption></figure>

④ ユーザーの一覧で、作った IAM ユーザーを開く

<figure><img src="../../../.gitbook/assets/image (10).png" alt="IAM ユーザーの一覧"><figcaption></figcaption></figure>

⑤ 「Security credentials」タブを開き、「Access keys」の「Create access key」をクリック

<figure><img src="../../../.gitbook/assets/image (11).png" alt="Security credentials タブ"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (12).png" alt="Access keys の Create access key"><figcaption></figcaption></figure>

⑥ 「Application running outside AWS」を選んで「Next」、続けて「Create access key」をクリック

<figure><img src="../../../.gitbook/assets/image (13).png" alt="Application running outside AWS を選ぶ"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (14).png" alt="Create access key をクリック"><figcaption></figcaption></figure>

⑦ 表示された「Access key」と「Secret access key」を控える

<figure><img src="../../../.gitbook/assets/image (15).png" alt="Access key created の画面"><figcaption></figcaption></figure>

{% hint style="warning" %}
この画面を閉じると、`Secret access key` は二度と表示されません。
{% endhint %}

## 3. AWS CLI を設定する

ターミナルを開きます。

{% tabs %}
{% tab title="macOS" %}
「アプリケーション」→「ユーティリティ」→「ターミナル」を開きます。
{% endtab %}

{% tab title="Windows" %}
スタートメニューで「cmd」と検索し、「コマンドプロンプト」を開きます。
{% endtab %}
{% endtabs %}

次を実行し、聞かれた値を入力します。

```bash
aws configure
```

| 項目 | 入力する値 |
| --- | --- |
| AWS Access Key ID | 2章⑦で控えた「Access key」 |
| AWS Secret Access Key | 2章⑦で控えた「Secret access key」 |
| Default region name | 鍵を作るリージョン（特に指定がなければ `ap-northeast-1`） |
| Default output format | 何も入力せずに Enter |

{% hint style="warning" %}
リージョンは、AWS マネジメントコンソールの右上で選んでいるリージョンと合わせてください。違うリージョンに作った鍵は、コンソールの一覧に表示されません。

![](<../../../.gitbook/assets/image (16).png>)
{% endhint %}

## 4. nsuite-kmscli を取得する

[nsuite-kmscli の最新リリース](https://github.com/nsuiteio/nsuite-kmscli/releases/latest)を開き、OS に合うファイルをダウンロードします。

{% tabs %}
{% tab title="macOS" %}
1. 「nsuite-kmscli-macOS.tar.gz」をクリックしてダウンロードする

   <figure><img src="../../../.gitbook/assets/スクリーンショット 2024-03-19 18.09.55.png" alt="リリースの Assets の nsuite-kmscli-macOS.tar.gz"><figcaption></figcaption></figure>
2. ダウンロードしたファイルをダブルクリックして解凍する（「ダウンロード」フォルダに `nsuite-kmscli` ができます）
3. ターミナルで次を実行する

   ```bash
   cd ~/Downloads
   chmod +x nsuite-kmscli
   xattr -d com.apple.quarantine nsuite-kmscli
   ```

{% hint style="info" %}
`xattr` は、macOS がダウンロードしたファイルの実行を止めないようにするためのものです。実行せずに進めて「"nsuite-kmscli" は開いていません」と表示された場合は、「完了」をクリックし、`xattr` の行を実行してからやり直してください。

![](<../../../.gitbook/assets/スクリーンショット 2026-12-03 10.58.00.png>)
{% endhint %}
{% endtab %}

{% tab title="Windows" %}
1. 「nsuite-kmscli-Windows.tar.gz」をクリックしてダウンロードする

   <figure><img src="../../../.gitbook/assets/スクリーンショット 2024-03-19 18.09.55 2.png" alt="リリースの Assets の nsuite-kmscli-Windows.tar.gz"><figcaption></figcaption></figure>
2. ダウンロードしたファイルを解凍し、`nsuite-kmscli.exe` を「ダウンロード」フォルダに置く
{% endtab %}
{% endtabs %}

## 5. 秘密鍵を作る

ターミナル（コマンドプロンプト）で次を実行します。`ap-northeast-1` は、3章で入力したリージョンに合わせてください。

{% tabs %}
{% tab title="macOS" %}
```bash
cd ~/Downloads
export AWS_REGION=ap-northeast-1
export AWS_PROFILE=default
./nsuite-kmscli new
```

作った鍵は、同じターミナルで次を実行すると一覧できます。

```bash
./nsuite-kmscli list
```
{% endtab %}

{% tab title="Windows" %}
```bat
cd %USERPROFILE%\Downloads
set AWS_REGION=ap-northeast-1
set AWS_PROFILE=default
nsuite-kmscli.exe new
```

作った鍵は、同じコマンドプロンプトで次を実行すると一覧できます。

```bat
nsuite-kmscli.exe list
```
{% endtab %}
{% endtabs %}

`new` は鍵を作り、鍵のアドレス（`0x…`）を別名として付けます。`list` には鍵のアドレスが表示されます（秘密鍵そのものは表示されません）。

{% hint style="info" %}
`export`・`set` で指定したリージョンとプロファイルは、そのターミナルを閉じると消えます。ターミナルを開き直した場合は、`new`・`list` の前にもう一度実行してください。
{% endhint %}

{% hint style="warning" %}
AWS KMS の鍵は、1本ごとに月額の料金がかかります（[AWS KMS の料金](https://aws.amazon.com/kms/pricing/)）。`new` は、実行するたびに鍵を1本作ります。
{% endhint %}

## 6. 鍵を作るためのアクセスキーを止める

鍵を作り終えたら、2章で作ったアクセスキーを止めます。

1. IAM の画面で、2章で作った IAM ユーザーを開く
2. 「Security credentials」→「Access keys」で、アクセスキーの「Actions」→「Deactivate」をクリックする
3. 続けて「Actions」→「Delete」で削除する

{% hint style="warning" %}
このアクセスキーには、KMS の鍵の作成や設定の変更ができる強い権限があります。使わない間に残しておくと、漏れたときに悪用されるおそれがあります。次に鍵を作るときは、2章の④から新しいアクセスキーを作ってください。
{% endhint %}

## 7. 次にやること

1. 署名する人の IAM ユーザーを発行する: [MFA の設定をツールで行う（kms-signer）](kms-signer-tool.md)の `onboard` で、5章で表示されたアドレスを `--key-address` に指定します。AWS コンソールで行う場合は、[IAMポリシーの作成](create-iam-policy-for-signing.md)と[IAMユーザーの作成](create-iam-user-for-signing.md)に進みます
2. 署名する人が、N Wallet にアクセスキーを登録し、アドレスを追加する（[アクセスキーを登録する](../signer/register-aws-kms-address-in-n-wallet.md)）
