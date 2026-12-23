---
description: 署名者の IAM ユーザーを MFA 必須で発行し、既に使っている署名者を MFA 必須に切り替え、MFA なしで署名できる経路が残っていないかを確かめるツール（kms-signer）の使い方です。
---

# MFA の設定をツールで行う（kms-signer）

{% hint style="warning" %}
本手順の対象者：\
IAMユーザーとアクセスキーを発行するAWSの管理者（インフラ担当）
{% endhint %}

[IAMポリシーの作成](create-iam-policy-for-signing.md)と[IAMユーザーの作成](create-iam-user-for-signing.md)で AWS コンソールから行う設定を、コマンドでまとめて行えます。MFA は条件が1つ抜けているだけで効かなくなるため、設定した後の確認にも使ってください。

| コマンド | できること |
| --- | --- |
| `onboard` | 署名者の IAM ユーザーを、KMS の署名に MFA を必須にした状態で発行する |
| `allow-mfa-registration` | 署名する人が MFA を登録できるように、MFA 登録用ポリシーを期限付きで付ける |
| `require-mfa` | 既に使っている署名者を、MFA なしでは署名できないようにする |
| `check` | MFA なしで署名できる経路が残っていないかを確かめる（読み取り専用） |

* AWS CloudShell でも、手元の PC でも動きます。必要なのは Python 3.9 以上と AWS CLI v2 だけで、どちらも CloudShell に入っています。インストールは要りません
* 変更を伴うコマンドは、`--dry-run` を付けると、作るもの・変えるものを表示するだけで終わります
* 何度実行しても同じ結果になります。既にあるものは作り直しません
* IAM を Terraform で管理している場合は、署名者を Terraform のモジュールで宣言することもできます（下記「Terraform で署名者を管理する場合」）

## 1. ツールを取得する

1. AWS コンソールに IAM を管理できる権限でサインインし、画面上部の CloudShell のアイコンを押して開く

   <figure><img src="../../../.gitbook/assets/kms-mfa-01-open-cloudshell.png" alt="AWS コンソール上部の CloudShell のアイコン"><figcaption></figcaption></figure>

2. [Releases](https://github.com/nsuiteio/nsuite-aws-setup/releases) から使う版（タグ `kms-signer-v<版>`）を選び、次を実行する

   ```bash
   TAG=kms-signer-v3.0.1
   curl -fsSLO "https://github.com/nsuiteio/nsuite-aws-setup/releases/download/$TAG/nsuite_kms_signer.py"
   ```
3. 次を実行し、版が表示されることを確かめる

   ```bash
   python3 nsuite_kms_signer.py --version
   ```

{% hint style="info" %}
* CloudShell からインターネットに出られない場合は、手元で取得したファイルを CloudShell の「アクション」→「ファイルのアップロード」で置いてください。アップロードしたファイルはホームディレクトリに置かれます。

<figure><img src="../../../.gitbook/assets/kms-mfa-02-upload-file.png" alt="CloudShell の「アクション」メニューの「ファイルのアップロード」"><figcaption></figcaption></figure>

* 手元の PC で実行する場合は、下記「手元の PC で使う場合」を見てください。
{% endhint %}

## 2. 新しい署名者を発行する（onboard）

KMS の鍵は、先に[AWS KMS の秘密鍵の作成（ツール kms-key）](kms-key-tool.md)（または[手元の PC で作る手順（nsuite-kmscli）](create-aws-kms-private-key-nsuite-kmscli.md)）で作っておきます。

### 鍵の指定のしかた

鍵は、次のどれかで指定します（複数指定できます）。ARN をコンソールで探さなくても、鍵を作ったときに表示されたアドレスで指定できます。どれも付けなければ、一覧から番号で選べます（下記）。

| オプション | 指定するもの |
| --- | --- |
| `--key-address` | 鍵のアドレス（kms-key の `create` や `nsuite-kmscli new` が表示する `0x…`。大文字小文字は問いません） |
| `--key-alias` | 鍵の別名（`alias/` は省略できます） |
| `--key-arn` | 鍵の ARN |

アドレスと別名は、いまのリージョン（CloudShell なら開いているリージョン）で探し、`鍵: <指定したもの> → <ARN>` と表示してから使います。見つからない場合は、CloudShell のリージョンが鍵を作ったリージョンと合っているかを確かめてください。

#### 一覧から選ぶ

鍵のオプションを付けずに実行すると、いまのリージョンにある N Suite の鍵（署名用で有効なもの）が新しい順に表示されます。使う鍵の番号を入力します。

```
このリージョンにある N Suite の鍵（署名用・有効なもの。新しい順）:
  1) 0x8385AE71BC9aA60EbFA288C2128b41743e160817  作成: 2026-11-02
     タグ: 用途=出金
     別名: sales-demo
使う鍵の番号を入力してください（複数はカンマ区切り、空で中止）:
```

* 複数の鍵を使う場合は `1,3` のようにカンマで区切ります。何も入力せずに Enter を押すと中止します。
* 説明欄・タグ・ほかの別名は、ある場合だけ表示されます。鍵が多い場合は、鍵にタグを付けておくと見分けやすくなります（[kms-key](kms-key-tool.md) の `create --tag` か `add-tags`）。
* 同じアドレスの別名が複数の鍵にある場合は、注意と ARN が表示されます。ARN を確かめてから選んでください。
* `--yes` を付けたときと、対話できないとき（AI のエージェントから実行した場合など）は、鍵を選ばずに候補を `--key-address <アドレス>` の形で表示して止まります。使う鍵を指定して実行し直してください。

### オプション

`onboard` に指定するオプションは次のとおりです。

| オプション | 内容 |
| --- | --- |
| `--user` | 署名する人の IAM ユーザー名（必須） |
| `--key-address`・`--key-alias`・`--key-arn` | 署名に使ってよい KMS の鍵（複数指定できます。付けなければ一覧から選びます。上記「鍵の指定のしかた」） |
| `--secret-file` | アクセスキーのシークレットを書き出すファイル（新しいアクセスキーを作るときは必須） |
| `--registration-hours` | 署名する人が MFA を登録できる期限。今から何時間かを指定します（省略すると1時間、最長168時間 = 7日） |
| `--path` | 新しく作る IAM ユーザーのパス（例: `/sales/`。省略可） |
| `--dry-run` | 作るもの・変えるものを表示するだけで、何も変更しません |

### MFA の登録期限（`--registration-hours`）の決め方

期限内は、アクセスキーだけで MFA デバイスを登録できます。期限が長いほど、アクセスキーが漏れたときに第三者が先に MFA を登録できる時間も長くなるため、必要なだけにしてください。

| 場面 | 期限の目安 |
| --- | --- |
| 社内の署名する人に、その場で登録してもらう | 1時間（省略時） |
| 他社に N Wallet のテスト用のアクセスキーを渡し、先方の都合で登録してもらう | 先方が登録できる日までの日数（最長7日 = `--registration-hours 168`） |

* 期限を過ぎても、「3. MFA の登録を許可する」で許可し直せます。
* 期限を長くした場合は、登録が済んだら「4. MFA が効いているか確かめる」を実行し、表示されるコマンドで MFA 登録用ポリシーを外してください。外さないと、期限まではアクセスキーだけで別の MFA デバイスを追加できます。

### 手順

1. 作るものを確かめる

   ```bash
   python3 nsuite_kms_signer.py onboard --user <ユーザー名> --key-address <鍵のアドレス 0x…> --secret-file ~/nsuite-<ユーザー名>-access-key.txt --dry-run
   ```

   最後に「次はこれを貼って実行してください」と、`--dry-run` を外した実行用のコマンド（鍵は ARN に直したもの）が表示されます。
2. 実行する（確認のプロンプトで `y` を入力します）。手順1で表示されたコマンドをそのまま貼れます。期限は実行した時刻から数えるので、署名する人が登録できるタイミングに合わせて実行します

   ```bash
   python3 nsuite_kms_signer.py onboard --user <ユーザー名> --key-address <鍵のアドレス 0x…> --secret-file ~/nsuite-<ユーザー名>-access-key.txt --registration-hours 1
   ```

   他社に渡して7日以内に登録してもらう場合は、`--registration-hours 168` にします。
3. アクセスキーのシークレットは、画面には表示されず、`--secret-file` に指定したファイルにだけ書き出されます。CloudShell の「アクション」→「ファイルのダウンロード」でファイルを取り出し、最後に表示される内容（アクセスキー ID、MFA の登録期限、N Wallet での登録手順）と一緒に、署名する人に渡す
4. 渡し終えたら、ファイルを削除する（CloudShell のホームディレクトリのファイルは、削除するまで残ります）

   ```bash
   rm ~/nsuite-<ユーザー名>-access-key.txt
   ```

`onboard` は、次のうち無いものだけを作ります。

| 作るもの | 内容 |
| --- | --- |
| IAM ユーザー | `--path /部署/` を付けると、パス付きで作ります |
| インラインポリシー `NsuiteKmsSign` | 署名に必要な KMS の許可を、MFA の条件付きで付けます。既にある場合は、ほかの鍵の許可を残したまま、指定した鍵を足します |
| インラインポリシー `NsuiteMfaRegistration` | MFA 登録用のポリシーを、今から `--registration-hours` 時間後までの期限付きで付けます。MFA デバイスが既にあるユーザーには付けません |
| アクセスキー | ユーザーにアクセスキーが1本も無いときだけ作ります |

{% hint style="danger" %}
アクセスキーのシークレットは、`--secret-file` のファイルにだけ書き出されます（本人だけが読めるパーミッション 600）。`cat` などで画面に表示せず、メールやチャットに貼らずに、パスワード管理ツールなど別の安全な経路で渡してください。
{% endhint %}

{% hint style="info" %}
* 鍵は複数指定できます（`--key-address <アドレス1> --key-address <アドレス2>`。`--key-arn` などと混ぜても構いません）。
* 実行し終えると、署名する人が MFA を登録した後に流す `check` のコマンドが表示されます。
* 新しいアクセスキーを作るときは `--secret-file` が必須です。付けていないと、何も変更せずに止まります。指定したファイルが既にある場合も、上書きせずに止まります。
* AI のエージェント（Claude Code など）に実行させても、シークレットはエージェントの会話には残りません。ただしエージェントはファイルを読めるため、ファイルを読めない設定（サンドボックスなど）にしていない場合は、`--dry-run` を外した実行は管理者が自分で行ってください。
* 既にアクセスキーがあるユーザーには、新しいアクセスキーを作りません。本人に渡したアクセスキーが分からない場合は、`aws iam delete-access-key` で削除してから実行し直してください。
* 鍵の許可を外すときは、IAM コンソールで `NsuiteKmsSign` を編集してください（ツールでは外せません）。
* `kms-signer-v3.0.0` までの版で `onboard` した署名者は、N Suite モバイルアプリでアドレスを取得できません（`NsuiteKmsSign` に `kms:ListKeyPolicies` がありません）。`kms-signer-v3.0.1` 以降で、同じ鍵を指定して `onboard` を実行し直すと足されます。Terraform のモジュールで管理している署名者は、`ref` を `kms-signer-v3.0.1` 以降に上げて `terraform apply` してください。
* 複数人で使う場合は、一人ずつ `onboard` するのがおすすめです（[複数人で使う場合](multiple-signers.md)）。
* 既に MFA なしで署名できるユーザーに実行すると、`!` で始まる注意と `require-mfa` のコマンドが表示されます。`onboard` は許可を足すだけなので、これだけでは MFA は必須になりません（下記「5. 既に使っている署名者を MFA 必須に切り替える」）。
* Terraform のモジュールで管理している署名者に、ほかの鍵を足そうとすると、何も変更せずに止まります。鍵は Terraform の `key_arns` で足してください（下記「Terraform で署名者を管理する場合」）。
{% endhint %}

署名する人は、期限内に [アクセスキーを登録する](../signer/register-aws-kms-address-in-n-wallet.md)で、MFA を新しく登録します。登録が済んだら、「4. MFA が効いているか確かめる」を実行してください（MFA 登録用ポリシーが期限内なら、外すコマンドが表示されます）。

## 3. MFA の登録を許可する（allow-mfa-registration）

署名する人が MFA を新しく登録できるように、MFA 登録用ポリシー `NsuiteMfaRegistration` を、今から `--hours` 時間後（省略すると1時間、最長168時間 = 7日）までの期限付きで付けます（既にあれば期限を書き換えます）。期限の決め方は「2. 新しい署名者を発行する」と同じです。次の場合に使います。

* 既に使っている署名者を MFA 必須に切り替えるとき（下記「MFA なしで使っている署名者に MFA を付ける場合」の手順2）
* 署名する人から「MFA デバイスを登録する権限がありません。」と連絡があり、`onboard` で付けた期限が切れていたとき

```bash
python3 nsuite_kms_signer.py allow-mfa-registration --user <ユーザー名> --hours 1
```

{% hint style="info" %}
そのユーザーに MFA デバイスが既にある場合は、登録用ポリシーを付けません。2台目以降はアプリで新しく登録できないため、IAM コンソールで登録し、アプリでは「ARN を入力」で設定します（[複数人で使う場合](multiple-signers.md)）。
{% endhint %}

## 4. MFA が効いているか確かめる（check）

署名者に MFA の条件を付けた後に実行します。読み取り専用で、何も変更しません。

```bash
python3 nsuite_kms_signer.py check --user <ユーザー名> --key-address <鍵のアドレス 0x…>
```

指定した鍵だけを確かめます（複数指定できます。指定のしかたは「2. 新しい署名者を発行する」の「鍵の指定のしかた」と同じです）。N Wallet で使う鍵はすべて指定してください（N Wallet の警告は1つ目の鍵でしか確かめないため、ほかの鍵で MFA なしで署名できても警告が出ません。移行用のコードは、すべての鍵で確かめてから作ります）。`require-mfa` の後は拒否がすべての鍵に掛かるので、指定した鍵の結果がほかの鍵にも当てはまります。

次の3つの場合に、署名などの操作が許可されるかを並べて表示します。

* **長期キー**: アクセスキーだけで呼んだ場合
* **ＭＦＡなし**: MFA なしで取得した一時認証情報で呼んだ場合
* **ＭＦＡあり**: 認証アプリのコードで取得した一時認証情報（1時間以内）で呼んだ場合

表示の例（MFA が効いている場合）:

```
鍵: arn:aws:kms:ap-northeast-1:123456789012:key/...
                    長期キー　　  ＭＦＡなし　  ＭＦＡあり（1時間以内）
  kms:Sign          拒否（暗黙）  拒否（暗黙）  許可
  kms:GetPublicKey  拒否（暗黙）  拒否（暗黙）  許可
  kms:CreateGrant   拒否（暗黙）  拒否（暗黙）  拒否（暗黙）
  kms:PutKeyPolicy  拒否（暗黙）  拒否（暗黙）  拒否（暗黙）
  ✓ IAM: MFA なしは拒否、MFA ありは許可
```

MFA なしで「許可」になっている操作があるか、`!` や `✗` で始まる注意が表示された場合は、その内容に従って設定を直し、もう一度 `check` を実行してください。主な注意は次のとおりです。

| 注意の内容 | 対応 |
| --- | --- |
| MFA なしで署名できる（表示された `require-mfa` のコマンドを含む） | 署名する人全員が MFA を設定した後に、表示された `require-mfa` を実行する（下記「5.」） |
| KMS の鍵ポリシーで、MFA の条件なしに署名などを許可している | `require-mfa` で塞ぐか、鍵ポリシーの該当する文に MFA の条件を付けるか、文を外す |
| そのユーザーに署名を許すグラントがある | `require-mfa` で塞ぐか、不要なら取り消す（グラントには MFA の条件を付けられない） |
| 判定に使えていない条件キーがある | 表示された条件キー（`kms:ResourceAliases` など）を使っている IAM ポリシーの文に、MFA の条件が付いているかを IAM コンソールで確かめる |
| MFA デバイスの登録が済んでいるのに、登録用ポリシーが期限内 | 表示された `aws iam delete-user-policy` のコマンドで外す（期限までは、アクセスキーだけで別の MFA デバイスを追加できるため） |

次のように `-` で始まる行は注意ではありません。

| 表示の内容 | 意味 |
| --- | --- |
| 鍵ポリシーやグラントの許可に「IAM の明示的な拒否が優先されるため、MFA なしでは使えません」と続く | `require-mfa` の拒否で塞がっています。そのままで問題ありません |
| MFA ありの許可は鍵側（キーポリシー／グラント）にあります | MFA ありで署名できる許可が、IAM ポリシーではなく鍵ポリシーかグラントにあります。表の「MFA あり」は「拒否（暗黙）」と出ますが、問題ありません |

終了コードは、問題が無ければ 0、それ以外は 1 です。最後の確認として、署名する人のアクセスキーの一覧に「MFA なしで署名できます」の警告が出ていないことも確かめてください（[MFA を設定する](../signer/n-wallet-mfa-settings.md)）。

{% hint style="warning" %}
`check` は、IAM 全般の権限昇格（自分のポリシーを書き換える、MFA の無いロールに切り替える、など）までは確かめません。署名者には、署名に必要なもの以外の IAM の権限を付けないでください。
{% endhint %}

## 5. 既に使っている署名者を MFA 必須に切り替える（require-mfa）

署名する人全員が MFA を設定した後に、MFA なしでは署名できないようにします。

1. 適用する前と後の判定を確かめる（何も変更しません）

   ```bash
   python3 nsuite_kms_signer.py require-mfa --user <ユーザー名> --key-address <鍵のアドレス 0x…> --dry-run
   ```

   <figure><img src="../../../.gitbook/assets/kms-mfa-04-require-mfa-dry-run.png" alt="require-mfa --dry-run の表示。いまと適用後の判定が並ぶ"><figcaption></figcaption></figure>

   「適用後」の行で、長期キーと ＭＦＡなし の `kms:Sign` が「拒否（明示）」、ＭＦＡあり が「許可」になっていることを確かめます。
2. 実行する（確認のプロンプトで `y` を入力します）

   ```bash
   python3 nsuite_kms_signer.py require-mfa --user <ユーザー名> --key-address <鍵のアドレス 0x…>
   ```

   <figure><img src="../../../.gitbook/assets/kms-mfa-05-require-mfa-apply.png" alt="require-mfa を実行した表示。元に戻すコマンドと check のコマンドが出る"><figcaption></figcaption></figure>
3. 1分ほど待ってから、表示された `check` のコマンドで確かめる

IAM コンソールでは、IAM ユーザーの「許可」（Permissions）タブに `NsuiteRequireMfa` が表示されます。

<figure><img src="../../../.gitbook/assets/kms-mfa-06-iam-inline-policies.png" alt="IAM ユーザーの「許可」タブ。NsuiteRequireMfa がインラインポリシーとして並ぶ"><figcaption></figcaption></figure>

表示の例（`--dry-run`）:

```
鍵: arn:aws:kms:ap-northeast-1:123456789012:key/...
                    　　　  長期キー　　  ＭＦＡなし　  ＭＦＡあり（1時間以内）
  kms:Sign          いま　  許可　　　　  許可　　　　  許可
                    適用後  拒否（明示）  拒否（明示）  許可
  ...

実行内容:（--dry-run のため変更しません）
  + NsuiteRequireMfa（MFA が無い・1時間を超えた署名を、すべての鍵で拒否）を付ける
```

`require-mfa` は、そのユーザーにインラインポリシー `NsuiteRequireMfa` を付けます。MFA が無いとき（または MFA から1時間を超えたとき）に、**すべての鍵**での署名（`kms:Sign`）と、MFA を迂回できる操作（`kms:CreateGrant`・`kms:PutKeyPolicy`）を拒否します。付けるポリシーは、[IAMポリシーの作成](create-iam-policy-for-signing.md)の「すでに MFA なしで N Wallet を使っている場合」で手作業で貼る JSON と同じです。指定した鍵は、適用前後の判定の表示と、適用すると署名できなくなる場合に止めるための確認に使います。

* 今まで使っていた許可は書き換えません。拒否は、許可が IAM ポリシー・鍵ポリシー・グラントのどこにあっても優先されるため、許可を探して直す必要がありません
* 公開鍵の取得（`kms:GetPublicKey`）は拒否しません。MFA を設定していない N Wallet でも、アドレスは表示されます
* 拒否はすべての鍵に掛かります。同じ IAM ユーザーで、N Suite モバイルアプリの署名や、N Wallet とモバイルアプリ以外の KMS の署名、KMS のグラントの作成・鍵ポリシーの変更（暗号化した EBS ボリュームの作成など）も MFA なしではできなくなります。モバイルアプリでは先に MFA を設定し、ほかの用途にも使っている IAM ユーザーは先に分けてください
* MFA 登録用ポリシー（`NsuiteMfaRegistration`、以前の手作業の手順で付けた `NWalletMfaRegistration`）が残っていれば、外します

次の場合は、何も変更せずに止まります。

| 止まる場合 | 対応 |
| --- | --- |
| ユーザーに MFA デバイスが無い（FIDO セキュリティキーだけの場合も含む） | `allow-mfa-registration` で登録を許可し、署名する人に MFA を設定してもらってから実行し直す |
| 適用すると、MFA ありでも署名できなくなる | 先に `onboard` で MFA 条件付きの許可を付ける |
| Terraform のモジュールで管理している署名者に、`NsuiteRequireMfa` が無い（または文面が違う） | Terraform で `require_mfa = true` にして `terraform apply` してから実行し直す（文面が違う場合は、モジュールの `ref` をこのツールと同じ版にそろえる）。判定の表示までは行います |

AWS に MFA デバイスが登録されているかは、IAM コンソールで IAM ユーザーを開き、「セキュリティ認証情報」（Security credentials）タブの「多要素認証 (MFA)」で確かめられます。タイプが「仮想」のデバイスがあれば、`require-mfa` を実行できます。

<figure><img src="../../../.gitbook/assets/kms-mfa-07-iam-mfa-device.png" alt="IAM ユーザーの「セキュリティ認証情報」タブの「多要素認証 (MFA)」。仮想 MFA デバイスが1台ある"><figcaption></figcaption></figure>

{% hint style="danger" %}
ツールが確かめられるのは、AWS に MFA デバイスが登録されていることまでです。N Wallet やモバイルアプリで MFA を設定したかは確かめられません。同じアクセスキーを使うすべての PC・ブラウザの「N Cloud Key 管理」と、モバイルアプリのアクセスキーの一覧で、各鍵に「MFA 設定済み」と出ていることを確かめてから実行してください。設定していない N Wallet・モバイルアプリと、v1.4.9 より前のモバイルアプリでは署名できなくなります。
{% endhint %}

{% hint style="info" %}
元に戻すときは、実行後に表示される次のコマンドで `NsuiteRequireMfa` を外します。

```bash
aws iam delete-user-policy --user-name <ユーザー名> --policy-name NsuiteRequireMfa
```
{% endhint %}

## MFA なしで使っている署名者に MFA を付ける場合

[MFA なしで使っている場合の MFA への切り替え](../enable-mfa-for-existing-users.md)の順番で行います。ツールは次の手順で使えます。

* 手順2（MFA 登録用ポリシーを付ける）: `allow-mfa-registration` で付けられます
* 手順5（MFA なしで署名できないようにする）: `require-mfa` で行い、`check` で確かめます

{% hint style="danger" %}
既に使っている署名者に `onboard` を実行しても、MFA は必須になりません。`onboard` は MFA の条件付きの許可を足すだけで、それまで使っていた MFA の条件が無い許可は残るためです（実行すると注意が表示されます）。MFA を必須にするには `require-mfa` を使ってください。
{% endhint %}

## Terraform で署名者を管理する場合（任意）

IAM を Terraform で管理している場合は、署名者（IAM ユーザー・使ってよい鍵・MFA 必須か）を Terraform のモジュールで宣言できます。誰にどの鍵の署名を許しているかを、別の台帳ではなく git で管理できます。使わない場合は、ここまでの手順のままで構いません。

```hcl
module "nsuite_signers" {
  source = "git::https://github.com/nsuiteio/nsuite-aws-setup.git//kms-signer/terraform?ref=kms-signer-v3.0.1"

  signers = {
    "signer-a" = {
      key_arns = ["arn:aws:kms:ap-northeast-1:123456789012:key/..."]
    }
  }
}
```

| 何を | どこで |
| --- | --- |
| IAM ユーザー、`NsuiteKmsSign`、`NsuiteRequireMfa` | Terraform のモジュール |
| アクセスキーの発行、MFA 登録用ポリシー、確認 | このツール（`onboard`・`allow-mfa-registration`・`check`） |

アクセスキーは Terraform では作りません。シークレットが Terraform の state に残るためです。

| やること | 手順 |
| --- | --- |
| 署名者を発行する | `signers` に足して `terraform apply` し、出力 `onboard_commands` のコマンドで `onboard` を実行する（IAM ユーザーと `NsuiteKmsSign` は「変更なし」になり、アクセスキーと MFA 登録用ポリシーだけが作られます。シークレットは `--secret-file` のファイルに書き出されます） |
| 鍵を足す・外す | `key_arns` を書き換えて `terraform apply` |
| MFA 必須に切り替える | [MFA への切り替え](../enable-mfa-for-existing-users.md)の手順4まで済ませ、`require-mfa --dry-run` で判定を確かめる。`require_mfa = true` にして `terraform apply` し、`require-mfa` を実行し直す（MFA 登録用ポリシーを外し、判定を確かめます） |
| 署名者を外す | `signers` から消して `terraform apply` |

{% hint style="danger" %}
`signers` から消すと、IAM ユーザーと一緒に、アクセスキー・MFA デバイス・ほかのインラインポリシーも削除されます。`terraform plan` にはユーザーの削除しか表示されません。
{% endhint %}

{% hint style="info" %}
* `ref` の版（`kms-signer-v<版>`）は、使うツールの版と同じにしてください。違うとポリシーの文面が食い違い、ツールが止まります。
* Terraform 1.3 以上、AWS プロバイダー（`hashicorp/aws`）5.44 以上が必要です。
* 既に使っている署名者を Terraform に取り込む方法など、詳しくは[モジュールの説明](https://github.com/nsuiteio/nsuite-aws-setup/blob/main/kms-signer/terraform/README.md)を見てください。
{% endhint %}

## 手元の PC で使う場合

手元の PC では、AWS CLI のプロファイルを `--profile` で指定します。プロファイルを取り違えると別のアカウントに IAM ユーザーやアクセスキーを作ってしまうため、`--account-id` も付けてください。

```bash
python3 nsuite_kms_signer.py --profile <プロファイル名> --account-id <12桁のアカウント ID> --region ap-northeast-1 check --user <ユーザー名> --key-address <アドレス>
```

| オプション | 意味 |
| --- | --- |
| `--profile` | 使う AWS CLI のプロファイル |
| `--account-id` | 接続先のアカウント ID。プロファイルの接続先が違うアカウントだったときは、何も変えずに止まります |
| `--region` | アドレス・別名で鍵を探すリージョンと、一覧から選ぶときのリージョン。ARN で指定した鍵は ARN のリージョンを使います。付けなければ AWS CLI の既定のリージョンです |

* この3つは、サブコマンドの前にも後にも書けます。`--dry-run` の後に表示される「次に実行するコマンド」にも引き継がれます。
* CloudShell でも同じオプションを使えます。

### AI のエージェントに実行させる場合

AI のエージェント（Claude Code など）に実行させることもできます。対話できないときは、確認が要る操作は `--yes` が無ければ何も変えずに止まります。

* まず `--dry-run` を付けて実行させ、表示された内容を人が確かめてから、`--yes` を付けて実行させてください。
* 新しいアクセスキーを作る `onboard` の本実行（`--dry-run` を外した実行）は、エージェントがシークレットのファイルを読めない設定にしていない限り、管理者が自分で実行してください（上記「2. 新しい署名者を発行する」）。
* 手順と注意は `python3 nsuite_kms_signer.py --help` にも書いてあります。

## 実行に必要な権限

| コマンド | 権限 |
| --- | --- |
| `check` | `iam:GetUser`、`iam:ListMFADevices`、`iam:GetUserPolicy`、`iam:SimulatePrincipalPolicy`、`kms:GetKeyPolicy`、`kms:ListGrants` |
| `onboard` | `kms:DescribeKey`、`iam:GetUser`、`iam:CreateUser`、`iam:GetUserPolicy`、`iam:PutUserPolicy`、`iam:ListMFADevices`、`iam:ListAccessKeys`、`iam:CreateAccessKey`。MFA なしで署名できる経路を調べるのに `iam:SimulatePrincipalPolicy`、`kms:GetKeyPolicy`、`kms:ListGrants`（無くても発行はできます） |
| `allow-mfa-registration` | `iam:GetUser`、`iam:ListMFADevices`、`iam:PutUserPolicy` |
| `require-mfa` | `kms:DescribeKey`、`iam:GetUser`、`iam:ListMFADevices`、`iam:GetUserPolicy`、`iam:PutUserPolicy`、`iam:DeleteUserPolicy`、`iam:SimulatePrincipalPolicy`、`kms:GetKeyPolicy`、`kms:ListGrants` |

鍵を `--key-address` で指定する場合は `kms:ListAliases` と `kms:DescribeKey`、`--key-alias` で指定する場合は `kms:DescribeKey` も必要です。一覧から選ぶ場合は `kms:ListAliases` と `kms:DescribeKey`、タグの表示に `kms:ListResourceTags` が必要です（タグを読めなくても選べます）。
