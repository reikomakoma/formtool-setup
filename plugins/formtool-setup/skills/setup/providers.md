# サーバー会社ごとの進め方

確認日：2026-12-07〜09。料金・受付状況・画面の名前は変わります。**作る直前に、AIが公式の一覧（API・CLI・MCP）で取り直し、お客さんにも公式の料金ページを見てもらってください。** ここに書いた値は目安です。

## 比較表（お客さんにそのまま見せてよい）

| 会社 | AIがサーバーまで作れるか | お客さんが手でやること | メモリ4GBの月額の目安 | 拠点 | いまの注意 |
|---|---|---|---|---|---|
| **DigitalOcean**（おすすめ①） | できる（公式のAI接続口＝MCP。ログインして「許可」を押すだけ。鍵の作成なし） | 登録・支払い方法の登録・「許可」ボタン | 約24ドル（4GB・2CPU） | 日本の拠点は一覧で要確認。無ければシンガポール | 料金はドル建て |
| **Vultr**（おすすめ②） | できる（公式のコマンド道具＝CLI） | 登録・支払い方法の登録・鍵（APIキー）の作成 | 約20ドル（4GB・2CPU） | 東京・大阪あり | 料金はドル建て |
| ConoHa VPS（国内） | 公式のAI接続口あり | 登録・支払い・API用の利用者の作成 | 約2,200〜3,600円 | 国内 | 2026-12-07 時点で新規申し込みを停止中と表示。いま開いているか要確認 |
| エックスサーバーの VPS（国内） | 公式のAPI・CLIあり | 登録・前払い残高のチャージ・鍵の作成 | 約2,000〜2,600円 | 国内 | 2026-12-07 時点で4GB以上は申し込み停止中と表示。いま開いているか要確認 |
| そのほか（さくらのVPS など） | AIからは作れない会社が多い | 申し込み画面でサーバー作成まで | 会社による | ― | 「手で作る道」（この文書の最後）で進める |

条件はどの会社でも同じです：**メモリ4GB以上・Ubuntu Server 24.04・お客さんの会社（または本人）の名義**。

---

## DigitalOcean

### お客さんが手でやること（手順3）
1. ブラウザで DigitalOcean の公式サイト（digitalocean.com）を開き、右上の「Sign up」を押す。
2. メールアドレス（または Google アカウントなど）で登録し、届いた確認メールのリンクを押す。
3. 画面の案内に沿って、支払い方法（クレジットカードなど）を登録する。本人確認を求められたら画面どおりに進める。
4. 終わったら、AIに「登録できました」と返事をする。
- AIはカード番号・パスワード・確認コードを聞きません。

### AIとつなぐ（手順4）— おすすめ：公式のAI接続口（MCP）
1. AIが、まだ登録されていないことを確かめる：`claude mcp list`
2. AIが追加する（お客さんのPCの Claude Code の設定に1行足すだけ）：
   ```
   claude mcp add --transport http digitalocean --scope user https://mcp.digitalocean.com/mcp
   ```
3. お客さんの操作：Claude Code の入力欄に `/mcp` と打って Enter →「digitalocean」を選ぶ →「Authenticate（認証）」を選ぶ → ブラウザが開くので、DigitalOcean にログインして「許可（Authorize）」を押す。
   - 追加した直後に一覧に出ないときは、Claude Code をいったん閉じて開き直し、「続きから」と言ってもらう。
4. AIが、読み取りだけの操作（拠点やサーバーの一覧）でつながったことを確かめる。
- 鍵（トークン）は作らず、チャットにも出ません。接続はブラウザでの「許可」だけで、DigitalOcean 側でいつでも取り消せます。

### 別の道：公式のコマンド道具 doctl
MCPがうまく使えないときだけ。
1. AIが doctl を入れる（Mac：`brew install doctl`。Windows：DigitalOcean 公式の doctl の入れ方のページに従う）。
2. お客さんの操作：DigitalOcean の画面の左メニュー「API」→「Generate New Token」→ 名前に `formtool-setup`、権限は書き込み可（Full Access またはサーバーとSSH鍵の書き込み）→「Generate Token」→ 出た文字列をコピー（**チャットには貼らない**）。
3. お客さんの操作：**別にターミナルを開いて**（Mac：Launchpad →「ターミナル」）、`doctl auth init` と打って Enter →「Enter your access token」と出たら、コピーした文字列を貼って Enter（文字は見えません）。
4. AIが `doctl account get` でつながったことを確かめる。

### サーバーを作る（手順6）
- 作る前に一覧で確かめる：拠点（日本が無ければ `sgp1` シンガポール）、大きさ（目安 `s-2vcpu-4gb`＝4GB・2CPU）、OS（目安 `ubuntu-24-04-x64`）、いまの月額。
- 公開側の鍵（手順5の `.pub`）を登録してから、その鍵を付けてサーバーを作る。名前は `formtool`。
  - MCP：AIは使える操作の一覧を見て、SSH鍵の登録とサーバー作成の操作を使う。SSH鍵を登録する操作が見当たらなければ、お客さんに「左メニュー『Settings』→『Security』→『Add SSH Key』に、AIが見せた1行（.pub の中身）を貼って、名前を formtool にして『Add SSH Key』」を押してもらう。
  - doctl：
    ```
    doctl compute ssh-key import formtool --public-key-file ~/.ssh/formtool_ed25519.pub
    doctl compute droplet create formtool --region sgp1 --size s-2vcpu-4gb --image ubuntu-24-04-x64 --ssh-keys <上で出た鍵の番号> --wait
    ```
- できたら IPアドレス（public IPv4）を控える。

---

## Vultr

### お客さんが手でやること（手順3）
1. ブラウザで Vultr の公式サイト（vultr.com）を開き、「Sign up」を押す。
2. メールアドレスとパスワードで登録し、届いた確認メールのリンクを押す。
3. 画面の案内に沿って、支払い方法を登録する（「Billing」の画面）。
4. 終わったら「登録できました」と返事をする。

### AIとつなぐ（手順4）
1. お客さんの操作：Vultr の画面の右上の自分の名前 →「API」→「Enable API」（または「Personal Access Token」の作成）→ 出た鍵の文字列をコピー（**チャットには貼らない**）。
   - 「Access Control」で接続元を制限できる場合、最初は「Allow All IPv4」のままでよい。設置が終わったら鍵を削除してよい（サーバーは消えない）。
2. AIが vultr-cli を入れる（Mac：`brew install vultr/vultr-cli/vultr-cli`。Windows：Vultr 公式の vultr-cli のページに従う）。
3. お客さんの操作：**別にターミナルを開いて**、次の1行を貼って Enter → 何も表示されないまま待つので、コピーした鍵を貼って Enter（文字は見えません）：
   ```
   mkdir -p ~/.config/formtool-setup && read -rs k && printf 'api-key: %s\n' "$k" > ~/.config/formtool-setup/vultr.yaml && chmod 600 ~/.config/formtool-setup/vultr.yaml && unset k && echo 保存しました
   ```
   「保存しました」と出たら、そのターミナルは閉じてよい。
4. AIは、以後すべての vultr-cli に `--config ~/.config/formtool-setup/vultr.yaml` を付ける。このファイルの中身は表示しない（`cat` しない）。
5. AIが `vultr-cli account --config ~/.config/formtool-setup/vultr.yaml` でつながったことを確かめる。

### サーバーを作る（手順6）
- 作る前に、鍵なしで見られる公式の一覧で確かめる：
  - 拠点：`curl -s https://api.vultr.com/v2/regions`（東京 `nrt`、大阪 `itm`）
  - プラン：`curl -s 'https://api.vultr.com/v2/plans?type=vc2'`（目安 `vc2-2c-4gb`＝4GB・2CPU、2026-12-09 時点で月20ドル）
  - OS：`curl -s https://api.vultr.com/v2/os`（目安 `2284` = Ubuntu 24.04 LTS x64）
- 指定の書き方は版で変わるので、先に `vultr-cli ssh-key create --help` と `vultr-cli instance create --help` を見てから使う。
- 公開側の鍵を登録 → その鍵の番号を付けてサーバーを作る。名前（label・host）は `formtool`。
- できあがりを `vultr-cli instance get <番号> --config …` で見て、`main_ip`（IPアドレス）と状態が active になるのを待つ。

---

## ConoHa VPS ／ エックスサーバーの VPS（国内）

2026-12-07 の確認では、ConoHa VPS は「新規お申し込み受付を停止」、エックスサーバーの VPS は「4GB以上のプランはお申し込みを停止」と公式サイトに出ていました。
- お客さんに、各社の公式サイトの申し込み画面がいま開いているかを見てもらう。
- 開いていれば、お客さんが申し込み画面で「メモリ4GB以上・Ubuntu 24.04」のサーバーを作り（下の「手で作る道」）、IPアドレスをAIに伝える。各社の公式のAI接続口・APIで作る方法もありますが、この案内ではまだ試していません。

---

## 手で作る道（どの会社でも）

1. お客さんの操作：サーバー会社の申し込み画面で、次の条件でサーバーを作る。
   - OS：**Ubuntu Server 24.04**（「Ubuntu 24.04 LTS」と書かれていることもある）
   - メモリ：**4GB以上**
   - ログイン方法：「SSH鍵」を選び、AIが見せた1行（手順5の `.pub` の中身）を貼る。名前は `formtool`。
     - SSH鍵を貼る欄が無く、rootのパスワードだけの会社では、お客さんがパスワードを決めて控える（**AIには伝えない**）。そのあと、お客さんが別に開いたターミナルで `ssh-copy-id -i ~/.ssh/formtool_ed25519.pub root@<IPアドレス>` を打ち、パスワードを自分で入れてもらう。
   - 「ファイアウォール」「パケットフィルタ」などの設定がある会社では、22番（SSH）・80番・443番（Web）を開けておく。
2. できたら、サーバーの IPアドレスだけをAIに伝えてもらう。
3. ここからはAIが手順6の5（入れるかの確認）から続ける。
