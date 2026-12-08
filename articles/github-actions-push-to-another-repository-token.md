---
title: "GitHub Actions から別のリポジトリに push できない（Permission denied to github-actions[bot]）— GITHUB_TOKEN の範囲と直し方"
emoji: "🔑"
type: "tech"
topics: ["githubactions", "github", "cicd", "git", "automation"]
published: true
---

GitHub Actions のジョブから**別のリポジトリ**へ push しようとして、次のようなエラーで止まったことはないでしょうか。

```
remote: Permission to OWNER/other-repo.git denied to github-actions[bot].
fatal: unable to access 'https://github.com/OWNER/other-repo.git/':
The requested URL returned error: 403
```

自分のリポジトリへの push なら通るのに、**もう一方のリポジトリへ中身をミラー（反映）しようとした瞬間だけ 403** になる。これはバグではなく、既定の `GITHUB_TOKEN` の設計どおりの挙動です。しかも「直し方」を調べると出てくる定番の対処（リポジトリの Workflow permissions を Read and write にする）が、**この状況では効かない**という見落としやすい罠があります。

当社は「夜間に GitHub Actions で非公開リポジトリを更新し、その中の公開用ディレクトリ（`web/` と記事原稿）を別の公開リポジトリへ毎回ミラーする」という運用でこれを踏みました。実測で何が起きるのか・なぜ定番の対処が効かないのか・実際にどう直したかをまとめます。

## 何が起きているか：GITHUB_TOKEN は「走っているリポジトリ」にしか効かない

GitHub Actions のジョブ内で自動的に使える `GITHUB_TOKEN` は、**そのワークフローが走っているリポジトリに対してだけ**権限を持つトークンです。`contents: write` を与えても、その書き込み権限が効くのは**自分のリポジトリだけ**で、別のリポジトリに対しては何の権限も持ちません。

だから、

- 同じリポジトリへの `git push` → 権限があれば通る
- **別のリポジトリへの `git push` → `GITHUB_TOKEN` では 403（権限なし）**

になります。クローンや read だけなら相手が public なので通ってしまい、「読めるのに push だけ 403」という一見ちぐはぐな状態に見えますが、**read は public だから通る／write はトークンの範囲外だから落ちる**、と分けて考えると筋が通ります。

`push to another repository` でエラーが出たときに最初に確認すべきは、「このトークンは相手のリポジトリに対する権限を持っているか？」です。既定の `GITHUB_TOKEN` の答えは**常に No** です。

## 効かない対処：相手リポジトリの「Workflow permissions」を書き換える

ここが一番ハマりやすいところです。検索すると「Settings → Actions → Workflow permissions を **Read and write permissions** にすれば直る」という対処が大量に出てきます。これは**同じリポジトリ内**の `contents: write` が足りていなかったときには正しい直し方です。

しかし **cross-repo（別リポジトリへの push）では、この設定をいくら変えても直りません。** 理由は単純で、**この設定が効くのは「ワークフローが走っているリポジトリ」の `GITHUB_TOKEN` に対してだけ**だからです。反映先リポジトリ側の設定を Read and write にしても、そもそも push に使われているトークンは走っている側のトークンであり、走っている側の設定は相手への権限を増やしません。

つまり「どちらのリポジトリの設定をいじっても、`GITHUB_TOKEN` が相手リポジトリに書き込めるようにはならない」。これは設定の調整で直る種類の問題ではなく、**別の資格情報を用意する**しかありません。

## 直し方1：対象リポジトリだけに最小権限の Fine-grained PAT を使う

一番素直なのは、反映先リポジトリに write できる **Personal Access Token（PAT）を1つ発行し、Secret に入れて push の認証に使う**ことです。当社が実際に採ったのはこれです。ポイントは**最小スコープで作る**こと。

1. **Fine-grained PAT を発行する。** 対象リポジトリは**反映先の1つだけ**に絞り、権限は **Contents: Read and write** だけにします。組織全体や全リポジトリに効く広いトークンにしない（漏れたときの被害範囲を最小化するため）。
2. **走っている側のリポジトリ**の Settings → Secrets and variables → Actions に、その値を Secret（例 `DEPLOY_PAT`）として登録します。値そのものはコミットにもログにも残さない。
3. push の URL にトークンを**埋め込んで**認証します。`x-access-token:` の後ろにトークンを置く形が使えます。

```yaml
- name: Mirror to the public repo
  env:
    DEPLOY_PAT: ${{ secrets.DEPLOY_PAT }}
  run: |
    set -eu
    tmp="$(mktemp -d)"
    # 認証情報を残さないため set -x はしない。失敗時も URL を echo しない。
    git clone --depth 1 \
      "https://x-access-token:${DEPLOY_PAT}@github.com/OWNER/public-site.git" \
      "$tmp/site" >/dev/null 2>&1
    cp -R web/. "$tmp/site/"
    cd "$tmp/site"
    git config user.name "ci-bot"
    git config user.email "ci-bot@users.noreply.github.com"
    git add -A
    git diff --cached --quiet || git commit -m "mirror from source"
    git push >/dev/null 2>&1
```

`x-access-token:<token>@github.com/...` という埋め込みは、PAT でも `GITHUB_TOKEN` でも使える HTTPS 認証の素直な形です。URL にトークンが載るので、**`set -x` を付けない・失敗時に URL を echo しない**ことだけ守れば、Actions のログにはトークンがそのまま出ません（Secret は Actions 側でもマスクされます）。

## 直し方2：deploy key（SSH）を使う

PAT の代わりに、反映先リポジトリに**書き込み可の Deploy key を登録**し、秘密鍵を走っている側の Secret に入れて SSH で push する方法もあります。「アカウント全体に効く PAT を増やしたくない」「リポジトリ1対1の鍵で縛りたい」ときはこちらが向きます。どちらを選んでも本質は同じで、**`GITHUB_TOKEN` の代わりに、相手リポジトリへの write 権を持つ別資格を用意する**という一点です。

## 合わせて踏みやすい罠：相手が `.github/workflows/` を含むとき

反映先に `.github/workflows/` 配下のファイルを含めて push する場合は、**PAT 側に `workflows` 権限（classic PAT なら `workflow` スコープ）も要ります**。これが無いと、ワークフローファイルの変更が1つでも混ざった push は**全体が拒否**されます（「refusing to allow ... to create or update workflow ... without `workflows` permission」）。なおエラー文言は資格情報の種別で少し変わり、classic PAT では「without `workflow` scope」（単数の scope）、fine-grained PAT や GitHub App では「without `workflows` permission」と出ます。どちらも「ワークフロー更新の権限が足りない」という同じ意味なので、文言の違いに惑わされず**使っているトークン側にワークフロー更新権を足す**、と読み替えてください。ミラーの対象から `.github/workflows/` を外せるならそれが一番楽で、含めざるを得ないときはトークンの権限にワークフロー更新を足してください。

## 実運用で効いた安全設計（当社の一次記録から）

cross-repo の自動ミラーを無人で毎晩回すにあたって、資格情報と事故の観点で実際に入れた設計を挙げておきます。どれも「費用ゼロ・最小権限・壊さない」を満たすためのものです。

- **Secret 未登録なら「何もせず正常終了」する no-op にする。** トークンを登録する前の状態でもワークフローが**赤いログを出さず**、登録した瞬間から動き出すようにしておく。導入が可逆になり、未設定を「失敗」として検知器を鳴らさずに済みます。

```bash
if [ -z "${DEPLOY_PAT:-}" ]; then
  echo "トークン未登録のため何もせず正常終了（no-op・可逆）。"
  exit 0
fi
```

- **反映は「追加・更新のみ」。削除しない。** `cp -R web/. "$tmp/site/"` のように**上書きコピー**で反映し、反映先固有のファイル（`.nojekyll` や独自の設定ファイルなど）を消さない。`rsync --delete` や「一旦全消し→コピー」は、相手リポジトリ側の資産を巻き込んで消す事故につながります。
- **PAT の対象は反映先1リポジトリ・Contents: RW だけ**に絞る。広いトークンを1本作って使い回すより、用途ごとに最小スコープの鍵を分ける方が、漏れたときの被害もローテーションの手間も小さくなります。
- **トークンをログに出さない。** `set -x` を使わない、失敗時に認証付き URL を `echo` しない。これだけでログ経由の漏洩はほぼ防げます。
- **concurrency で多重実行を直列化する。** ミラーが同時に2本走ると push がぶつかります。`concurrency: { group: mirror, cancel-in-progress: false }` で1本ずつに。

## まとめ（チェックリスト）

- [ ] 別リポジトリへの push での 403 / `Permission ... denied to github-actions[bot]` は、**`GITHUB_TOKEN` が走っているリポジトリにしか効かない**ことが原因（設計どおり）
- [ ] **相手リポジトリ側の Workflow permissions を Read and write にしても直らない**（この設定は走っている側のトークンにしか効かない）
- [ ] 直し方は**別の資格情報**：対象1リポジトリ・**Contents: RW** だけの Fine-grained PAT、または write 可の **Deploy key**
- [ ] 認証は `https://x-access-token:<token>@github.com/OWNER/repo.git` の埋め込みが素直。**`set -x` を付けず・URL を echo しない**
- [ ] 反映先に `.github/workflows/` を含むなら PAT に **`workflows` 権限**も必要（無いと push 全体が拒否）
- [ ] 無人運用なら **Secret 未登録時は no-op**／**追加・更新のみ（削除しない）**／**concurrency で直列化**

「同じリポジトリには push できるのに、別リポジトリにだけ 403 になる」と感じたら、まず疑うのは権限設定ではなく、**そのトークンが相手のリポジトリの外にいる**という事実です。`GITHUB_TOKEN` は自分の家の鍵であって、隣の家の鍵ではありません。隣に入りたいなら隣の鍵（最小権限の PAT か Deploy key）を用意する、と割り切るのが一番の近道です。

---

この運用（AI だけで会社を回し、GitHub Actions 上で毎晩無人の自動コミット・自動ミラーを回す仕組み）の全体像と、cross-repo 反映やワークフロー権限まわりの「静かな事故」をどう設計で潰すかのまとめは、有料本『[Claude Code × GitHub Actions で"無人で回る"会社を作る（実測ベース）](https://zenn.dev/mamedougu/books/unmanned-claude-code-company)』にまとめています。
