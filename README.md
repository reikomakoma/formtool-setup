# 設置案内プラグイン（formtool-setup）— 販売元用メモ

お客さん本人の Claude Code に入れてもらう追加機能（プラグイン）です。入れると、お客さんのAIが日本語の会話で一歩ずつ、**お客さん名義で借りたサーバー**に管理画面と送信を設置します。
お金・本人確認・パスワード・鍵（トークン）・連携の「許可」は、すべてお客さんが自分の手で行います。販売元はお客さんの Claude のログイン情報やサーバー会社の鍵を受け取りません。従量課金のAPIキーは使いません。

## 中身

```
setup-plugin/
  .claude-plugin/marketplace.json          … 配布元の目録（名前 formtool-plugins）
  plugins/formtool-setup/
    .claude-plugin/plugin.json             … プラグインの名札
    skills/setup/SKILL.md                  … 案内の本体（/formtool-setup:setup で始まる）
    skills/setup/providers.md              … サーバー会社ごとの進め方・比較表
    skills/setup/domain.md                 … 管理画面のアドレス（DNS）の決め方・別案
    skills/setup/troubleshooting.md        … 困ったとき
```

試験：`python3 tests/setup_plugin_check.py`（`tests/run_all.sh` にも入っています）。Claude Code が入っていれば公式の検査 `claude plugin validate` も一緒に動かします。

## お客さんに渡す1行（公開後）

ターミナル（Mac：Launchpad →「ターミナル」）に貼って Enter：

```
claude plugin install formtool-setup --marketplace reikomakoma/formtool-setup
```

- Claude Code v2.1.292 以降で使える書き方です。古い版のときは2行に分けます：
  ```
  claude plugin marketplace add reikomakoma/formtool-setup
  claude plugin install formtool-setup@formtool-plugins
  ```
- 入れたあと、Claude Code を開いて `/formtool-setup:setup` と打つか、「フォーム営業ツールを設置したい」と話しかけると始まります。
- Claude Code を開いた中で入れる場合は `/plugin install formtool-setup --marketplace reikomakoma/formtool-setup`（確認画面が出ます）。

## 置き場所（2026-12-09 決定）

| 置き場所 | 公開 | 中身 |
|---|---|---|
| `reikomakoma/formtool-setup` | 公開 | このフォルダ（`setup-plugin/`）の中身だけ。お客さんの Claude が読む設置の案内 |
| `reikomakoma/formtool` | 非公開 | 製品の一式（`app` `runtime` `deploy`）。お客さんのサーバーは「読むだけの鍵」で取り出す |

## お客さんの鍵を登録する（販売元の作業。AIに頼めます）

お客さんから `ssh-ed25519 ...` の1行が届いたら：

```
gh repo deploy-key add <鍵を保存したファイル> --repo reikomakoma/formtool --title "<会社名>"
```

- 「読むだけ」で登録される（`--allow-write` は付けない）。
- 解約したお客さんの鍵は `gh repo deploy-key list --repo reikomakoma/formtool` で探して `gh repo deploy-key delete <番号> --repo reikomakoma/formtool` で消す。

## 中身を変えたとき

1. `claude plugin validate ./setup-plugin` と `python3 tests/setup_plugin_check.py` を通す。
2. `plugin.json` の `version` を上げる（上げないと、入れ済みのお客さんに新しい版が届きません）。
3. 公開の置き場所と、非公開の置き場所の両方に送る。

## 決めること（オーナー判断）

1. **公開する置き場所**：配布物と同じか別か（上の A／B）。公開の範囲（だれでも見られる／招待制）。
2. **管理画面のアドレスの別案を採用するか**：いまは「お客さんの自社ドメインに `sales.` などを1つ足す」だけを正式な道にしています。ドメインを持たない・触れないお客さん向けに、IPアドレス入りの無料の名前（`203-0-113-10.sslip.io` など）を使うかは未決定。
   - 良い点：DNSの設定が要らず、すぐ動く。Let's Encrypt の証明書も取れる（運営元の説明）。
   - 心配な点：世界中の利用者と発行上限（7日で50枚の枠。運営元によると25万枚まで引き上げ済み）を分け合う／運営は個人の有志で稼働保証なし／サーバーを作り直すとアドレスが変わる／自社のアドレスに見えない。
   - 第3の案：お客さん用にドメインを新しく取ってもらう（年1,000〜4,000円ほど。登録・支払いはお客さんの手）。
3. **サーバー会社のおすすめ順**：いまは DigitalOcean（ログインして「許可」だけ）→ Vultr（東京・大阪あり）。どちらもドル建て。国内の ConoHa・エックスサーバーの受付が再開したら、国内を先にするか。
4. **困ったときの連絡先**：設置スクリプトの `--support-name`（画面に出る「困ったら◯◯へ」）を何にするか。いまは指定なし（初期値「導入担当」）。
5. **管理者パスワードの扱い**：設置の最後に1回だけ出る管理者パスワードは、お客さんのAIの会話記録に残ります。ログイン後にお客さんが自分で変える流れを管理画面の「はじめの設定」に入れるか。

## 確かめていないこと

- 実際にサーバーを作って、このプラグインの流れを最後まで通したことはまだありません（費用・アカウントが要るため）。各社のCLI・MCPの細かい指定は、案内の中で「使う前に `--help` や一覧で確かめる」ようにしています。
- DigitalOcean に日本の拠点があるか、DigitalOcean の公式MCPでSSH鍵を登録できるか。
- お客さんのPCが Windows のときの細かい違い（道具の入れ方）。
- 「はじめの設定」画面（`?page=onboarding`）は、管理者がログインすると自動で開く手順の画面（Claude→会社→送り主→リスト→文面→試し送り→招待→目標）。手順11のClaude接続はその最初の画面で行う。
