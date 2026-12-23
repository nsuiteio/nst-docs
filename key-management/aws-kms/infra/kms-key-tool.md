---
description: N Suite で署名に使う AWS KMS の秘密鍵を、AWS CloudShell や手元の PC からコマンド1つで作るツール（kms-key）の使い方です。
---

# AWS KMS の秘密鍵の作成（ツール kms-key）

{% hint style="warning" %}
本手順の対象者：\
AWS KMS の鍵を作る AWS の管理者（インフラ担当）
{% endhint %}

N Suite で署名に使う AWS KMS の秘密鍵を、コマンド1つで作れます。鍵を作り、鍵のアドレスを名前にした別名を付けるところまでを行います。[macOS 向け](create-aws-kms-private-key-macos.md)・[Windows 向け](create-aws-kms-private-key-windows.md)の手順（nsuite-kmscli）と同じ鍵ができ、どちらで作った鍵も同じように使えます。

| コマンド | できること |
| --- | --- |
| `create` | 鍵を作り、アドレスの別名を付ける |
| `list` | N Suite の鍵を一覧する。`--verify` で、別名が本当にその鍵のアドレスかを確かめる（読み取り専用） |
| `show-address` | 鍵のアドレスを表示する（読み取り専用） |
| `set-alias` | 別名の付いていない鍵に、アドレスの別名を付ける |
| `add-tags` | 鍵にタグを付ける |

* AWS CloudShell でも、手元の PC でも動きます。必要なのは Python 3.9 以上と AWS CLI v2 だけで、どちらも CloudShell に入っています。インストールは要りません
* CloudShell なら、AWS CLI のインストール、鍵を作るための IAM ユーザーとアクセスキーの発行、`aws configure` は要りません
* `--dry-run` を付けると、作る鍵を表示するだけで終わります
* 扱うのは公開鍵・アドレス・鍵 ID だけで、秘密の情報は表示されません（KMS の秘密鍵は KMS の外に出せません）

## 1. ツールを取得する

1. AWS コンソールに、KMS の鍵を作れる権限でサインインする
2. **画面右上のリージョンを、鍵を作るリージョンにする**（特に指定がなければ「アジアパシフィック (東京) ap-northeast-1」）。CloudShell は、開いたときのリージョンに鍵を作ります
3. 画面上部の CloudShell のアイコンを押して開く

   <figure><img src="../../../.gitbook/assets/kms-mfa-01-open-cloudshell.png" alt="AWS コンソール上部の CloudShell のアイコン"><figcaption></figcaption></figure>

4. 次を実行する

   ```bash
   TAG=kms-key-v1.0.1
   rm -f nsuite_kms_key.py
   curl -fsSLO "https://github.com/nsuiteio/nsuite-aws-setup/releases/download/$TAG/nsuite_kms_key.py"
   ```
5. 次を実行し、版が表示されることを確かめる

   ```bash
   python3 nsuite_kms_key.py --version
   ```

{% hint style="info" %}
CloudShell からインターネットに出られない場合は、手元で取得したファイルを CloudShell の「アクション」→「ファイルのアップロード」で置いてください。同じ名前のファイルが既にあるとアップロードできないので、先に `rm ~/nsuite_kms_key.py` で消してください。

<figure><img src="../../../.gitbook/assets/kms-mfa-02-upload-file.png" alt="CloudShell の「アクション」メニューの「ファイルのアップロード」"><figcaption></figcaption></figure>
{% endhint %}

## 2. 鍵を作る（create）

1. 次を実行し、表示されたアカウントとリージョンが、鍵を作りたいものと合っているかを確かめる（まだ何も作りません）

   ```bash
   python3 nsuite_kms_key.py create --dry-run
   ```
2. 次を実行し、確認に `y` と答える

   ```bash
   python3 nsuite_kms_key.py create
   ```
3. 表示されたアドレスと鍵 ARN を控える

   ```
   鍵を作りました
     アドレス: 0x7E5F4552091A69125d5DfCb7b8C2659029395Bdf
     鍵 ID:   1234abcd-12ab-34cd-56ef-1234567890ab
     鍵 ARN:  arn:aws:kms:ap-northeast-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab
   ```

鍵に用途などのタグを付けたい場合は、`--tag 名前:値` を付けます（例: `python3 nsuite_kms_key.py create --tag 用途:出金`）。

{% hint style="warning" %}
* AWS KMS の鍵は、1本ごとに月額の料金がかかります（[AWS KMS の料金](https://aws.amazon.com/kms/pricing/)）。`create` は、実行するたびに鍵を1本作ります
* 「鍵は作りましたが、別名を付けられませんでした」と表示された場合は、`create` をやり直さないでください（鍵がもう1本増えます）。表示された理由（権限の不足など）を直してから、表示された `set-alias` のコマンドを実行してください
{% endhint %}

作った鍵は、次のコマンドで一覧できます。

```bash
python3 nsuite_kms_key.py list --verify
```

## 3. 次にやること

1. 署名する人の IAM ユーザーを発行する: [MFA の設定をツールで行う（kms-signer）](kms-signer-tool.md)の `onboard` で、鍵に `create` が表示したアドレス（`--key-address`）または鍵 ARN（`--key-arn`）を指定します。AWS コンソールで行う場合は、[IAMポリシーの作成](create-iam-policy-for-signing.md)と[IAMユーザーの作成](create-iam-user-for-signing.md)に進みます
2. 署名する人が、N Wallet にアクセスキーを登録し、アドレスを追加する（[アクセスキーを登録する](../signer/register-aws-kms-address-in-n-wallet.md)）

## 手元の PC で使う場合

AWS CLI v2 と Python 3.9 以上が必要です。鍵を作るためだけに長期のアクセスキーを作らず、AWS IAM Identity Center（SSO）など、既にある一時的な認証情報のプロファイルを使ってください。

```bash
aws sso login --profile <プロファイル名>
python3 nsuite_kms_key.py --profile <プロファイル名> --account-id <12桁のアカウント ID> --region ap-northeast-1 create --dry-run
python3 nsuite_kms_key.py --profile <プロファイル名> --account-id <12桁のアカウント ID> --region ap-northeast-1 create
```

`--account-id` を付けると、プロファイルの接続先が違うアカウントだったときに、何も作らずに止まります。

AI のエージェント（Claude Code など）に実行させることもできます。`--json` を付けると結果を JSON で出し、確認に答えられないときは `--yes` が無ければ何も作らずに止まります。エージェントには、`--json create --dry-run` の結果を見せてもらってから、`--json create --yes` を実行させてください。手順と注意は `python3 nsuite_kms_key.py --help` にも書いてあります。

## 必要な権限

| コマンド | 権限 |
| --- | --- |
| `create` | `kms:CreateKey`、`kms:GetPublicKey`、`kms:CreateAlias`（`--tag` を使うときは `kms:TagResource`） |
| `list` | `kms:ListAliases`（`--verify` で `kms:GetPublicKey`、`--tags` で `kms:ListResourceTags`） |
| `show-address` | `kms:GetPublicKey` |
| `set-alias` | `kms:DescribeKey`、`kms:GetPublicKey`、`kms:ListAliases`、`kms:CreateAlias` |
| `add-tags` | `kms:TagResource` |

AWS が用意しているポリシーなら、`AWSKeyManagementServicePowerUser` で足ります。

ほかのオプションや出力の詳細は、[ツールの README](https://github.com/nsuiteio/nsuite-aws-setup/blob/main/kms-key/README.md) を参照してください。
