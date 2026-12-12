---
description: 署名者の IAM ユーザーを MFA 必須で発行し、MFA なしで署名できる経路が残っていないかを確かめるツール（kms-mfa）の使い方です。
---

# MFA の設定をツールで行う（kms-mfa）

{% hint style="warning" %}
本手順の対象者：\
IAMユーザーとアクセスキーを発行するAWSの管理者（インフラ担当）
{% endhint %}

[IAMポリシーの作成](create-iam-policy-for-signing.md)と[IAMユーザーの作成](create-iam-user-for-signing.md)で AWS コンソールから行う設定を、コマンドでまとめて行えます。MFA は条件が1つ抜けているだけで効かなくなるため、設定した後の確認にも使ってください。

| コマンド | できること |
| --- | --- |
| `onboard` | 署名者の IAM ユーザーを、KMS の署名に MFA を必須にした状態で発行する |
| `extend-registration` | MFA 登録用ポリシーの期限を延ばす |
| `check` | MFA なしで署名できる経路が残っていないかを確かめる（読み取り専用） |

* AWS CloudShell で動きます。必要なのは Python 3.9 以上と AWS CLI v2 だけで、どちらも CloudShell に入っています。インストールは要りません
* 変更を伴うコマンドは、`--dry-run` を付けると、作るもの・変えるものを表示するだけで終わります
* 何度実行しても同じ結果になります。既にあるものは作り直しません

## 1. ツールを取得する

1. AWS コンソールに IAM を管理できる権限でサインインし、CloudShell を開く
2. [Releases](https://github.com/nsuiteio/nsuite-aws-setup/releases) から使う版（タグ `kms-mfa-v<版>`）を選び、次を実行する

   ```bash
   TAG=kms-mfa-v1.0.0
   curl -fsSLO "https://github.com/nsuiteio/nsuite-aws-setup/releases/download/$TAG/nsuite_kms_mfa.py"
   ```
3. 次を実行し、表示された値が[公開している SHA-256](https://github.com/nsuiteio/nsuite-aws-setup/blob/main/kms-mfa/README.md#公開している-sha-256)の表の、その版の値と一致することを確かめる

   ```bash
   sha256sum nsuite_kms_mfa.py
   ```
4. 次を実行し、版が表示されることを確かめる

   ```bash
   python3 nsuite_kms_mfa.py --version
   ```

{% hint style="danger" %}
手順3の値が一致しない場合は、実行せずに中止し、N Suite のサポートに連絡してください。ファイルが差し替えられているおそれがあります。
{% endhint %}

{% hint style="info" %}
* CloudShell からインターネットに出られない場合は、手元で取得したファイルを CloudShell の「アクション」→「ファイルのアップロード」で置いてください（その場合も手順3で確かめます）。
* CloudShell 以外で実行する場合は、`--profile <プロファイル名>` をサブコマンドの前に付けます（例: `python3 nsuite_kms_mfa.py --profile admin check ...`）。
{% endhint %}

## 2. 新しい署名者を発行する（onboard）

KMS の鍵は、先に[AWS KMSの秘密鍵の作成](create-aws-kms-private-key-macos.md)で作っておきます。

1. 作るものを確かめる

   ```bash
   python3 nsuite_kms_mfa.py onboard --user <ユーザー名> --key-arn <KMS 鍵の ARN> --dry-run
   ```
2. N Wallet を使う人が MFA をすぐ登録できるタイミングで、実行する（確認のプロンプトで `y` を入力します）

   ```bash
   python3 nsuite_kms_mfa.py onboard --user <ユーザー名> --key-arn <KMS 鍵の ARN> --registration-hours 1
   ```
3. 最後に表示される内容（アクセスキー、MFA の登録期限、N Wallet での登録手順）を、N Wallet を使う人に渡す

`onboard` は、次のうち無いものだけを作ります。

| 作るもの | 内容 |
| --- | --- |
| IAM ユーザー | `--path /部署/` を付けると、パス付きで作ります |
| インラインポリシー `NsuiteKmsSign` | 署名に必要な KMS の許可を、MFA の条件付きで付けます。既にある場合は、ほかの鍵の許可を残したまま、指定した鍵を足します |
| インラインポリシー `NsuiteMfaRegistration` | MFA 登録用のポリシーを、今から `--registration-hours` 時間後までの期限付きで付けます。MFA デバイスが既にあるユーザーには付けません |
| アクセスキー | ユーザーにアクセスキーが1本も無いときだけ作ります |

{% hint style="danger" %}
アクセスキーのシークレットは、このときに1回だけ表示されます。メールやチャットに貼らず、別の安全な経路で渡してください。
{% endhint %}

{% hint style="info" %}
* `--key-arn` は複数指定できます（`--key-arn <ARN1> --key-arn <ARN2>`）。
* 既にアクセスキーがあるユーザーには、新しいアクセスキーを作りません。本人に渡したアクセスキーが分からない場合は、`aws iam delete-access-key` で削除してから実行し直してください。
* 鍵の許可を外すときは、IAM コンソールで `NsuiteKmsSign` を編集してください（ツールでは外せません）。
* 複数人で使う場合は、一人ずつ `onboard` するのがおすすめです（[複数人で N Wallet を使う場合](multiple-signers.md)）。
{% endhint %}

N Wallet を使う人は、期限内に [N Walletの初期設定](register-aws-kms-address-in-n-wallet.md)で、QR コードで MFA を登録します。

## 3. MFA の登録期限を延ばす（extend-registration）

N Wallet を使う人から「MFA デバイスを登録する権限がありません。」と連絡があり、期限が切れていた場合に使います。MFA 登録用ポリシー `NsuiteMfaRegistration` の期限を、今から `--hours` 時間後にします（ポリシーが無ければ付けます）。

```bash
python3 nsuite_kms_mfa.py extend-registration --user <ユーザー名> --hours 1
```

{% hint style="info" %}
そのユーザーに MFA デバイスが既にある場合は、期限を延ばしません。2台目以降は N Wallet の QR コードでは登録できないため、IAM コンソールで登録し、N Wallet では「ARN を入力」で設定します（[複数人で N Wallet を使う場合](multiple-signers.md)）。
{% endhint %}

## 4. MFA が効いているか確かめる（check）

署名者に MFA の条件を付けた後に実行します。読み取り専用で、何も変更しません。

```bash
python3 nsuite_kms_mfa.py check --user <ユーザー名> --key-arn <KMS 鍵の ARN>
```

次の3つの場合に、署名などの操作が許可されるかを並べて表示します。

* **長期キー**: アクセスキーだけで呼んだ場合
* **MFA なしのセッション**: MFA なしで取得した一時認証情報で呼んだ場合
* **MFA あり**: 認証アプリのコードで取得した一時認証情報（1時間以内）で呼んだ場合

表示の例（MFA が効いている場合）:

```
鍵: arn:aws:kms:ap-northeast-1:123456789012:key/...
  操作                長期キー        MFA なしのセッション  MFA あり（1時間以内）
  kms:Sign          拒否（暗黙）      拒否（暗黙）        許可
  kms:GetPublicKey  拒否（暗黙）      拒否（暗黙）        許可
  kms:CreateGrant   拒否（暗黙）      拒否（暗黙）        拒否（暗黙）
  kms:PutKeyPolicy  拒否（暗黙）      拒否（暗黙）        拒否（暗黙）
  ✓ IAM: MFA なしは拒否、MFA ありは許可
```

MFA なしで「許可」になっている操作があるか、`!` や `✗` で始まる注意が表示された場合は、その内容に従って設定を直し、もう一度 `check` を実行してください。主な注意は次のとおりです。

| 注意の内容 | 対応 |
| --- | --- |
| KMS の鍵ポリシーで、MFA の条件なしに署名などを許可している | 鍵ポリシーの該当する文に MFA の条件を付けるか、文を外す |
| そのユーザーに署名を許すグラントがある | グラントには MFA の条件を付けられないため、不要なら取り消す |
| 判定に使えていない条件キーがある | 表示された条件キー（`kms:ResourceAliases` など）を使っている IAM ポリシーの文に、MFA の条件が付いているかを IAM コンソールで確かめる |
| MFA デバイスの登録が済んでいるのに、登録用ポリシーが期限内 | 表示された `aws iam delete-user-policy` のコマンドで外す（期限までは、アクセスキーだけで別の MFA デバイスを追加できるため） |

終了コードは、問題が無ければ 0、それ以外は 1 です。最後の確認として、N Wallet を使う人の「N Cloud Key 管理」に「MFA なしで署名できます」の警告が出ていないことも確かめてください（[MFA 設定と「MFA なしで署名できます」の警告](n-wallet-mfa-settings.md)）。

{% hint style="warning" %}
`check` は、IAM 全般の権限昇格（自分のポリシーを書き換える、MFA の無いロールに切り替える、など）までは確かめません。署名者には、署名に必要なもの以外の IAM の権限を付けないでください。
{% endhint %}

## MFA なしで使っている署名者に MFA を付ける場合

[MFA なしで使っている場合の MFA への切り替え](enable-mfa-for-existing-users.md)の順番で行います。ツールは次の手順で使えます。

* 手順2（MFA 登録用ポリシーを付ける）: `extend-registration` で付けられます
* 手順5（MFA の条件を付けた後の確認）: `check` で確かめます

{% hint style="info" %}
`check` が確かめる MFA 登録用ポリシーは、ツールが付ける `NsuiteMfaRegistration` だけです。[IAMユーザーの作成](create-iam-user-for-signing.md)の手順4で手作業で付けた `NWalletMfaRegistration` は確かめないため、MFA の登録が済んだら IAM コンソールで外してください。
{% endhint %}

{% hint style="danger" %}
既に使っている署名者に `onboard` を実行すると、`NsuiteKmsSign` で MFA の条件付きの許可を足します。ただし、それまで使っていた MFA の条件が無い許可は残るため、MFA なしでも署名できる状態のままです。MFA の条件が無い許可は、N Wallet を使う人全員が MFA を設定した後に、IAM コンソールで外すか、条件を付けてください。
{% endhint %}

## 実行に必要な権限

| コマンド | 権限 |
| --- | --- |
| `check` | `iam:GetUser`、`iam:ListMFADevices`、`iam:GetUserPolicy`、`iam:SimulatePrincipalPolicy`、`kms:GetKeyPolicy`、`kms:ListGrants` |
| `onboard` | `kms:DescribeKey`、`iam:GetUser`、`iam:CreateUser`、`iam:GetUserPolicy`、`iam:PutUserPolicy`、`iam:ListMFADevices`、`iam:ListAccessKeys`、`iam:CreateAccessKey` |
| `extend-registration` | `iam:GetUser`、`iam:ListMFADevices`、`iam:PutUserPolicy` |
