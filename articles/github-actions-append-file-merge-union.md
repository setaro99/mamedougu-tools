---
title: "追記だけのログが自動コミットで毎回コンフリクトする — .gitattributes の merge=union と「効かない」落とし穴"
emoji: "🪢"
type: "tech"
topics: ["git", "githubactions", "gitattributes", "merge", "ci"]
published: false
---

CHANGELOG やログ、日報のような「末尾に行を足していくだけ」のファイルがあります。人が触る分には平和なのに、**複数のジョブ（あるいは複数人）が同じファイルに同じ時間帯に追記して push する**ようになると、とたんにマージコンフリクトが毎回起きるようになります。足した場所も中身も衝突していない、ただ「同じあたりに別々の行を足した」だけなのに、です。

これを `git` 組み込みの **`merge=union`** ドライバでほぼ消せること、そして **GitHub の Web 上のマージ（PR のマージボタン）では効かない**という見落としやすい落とし穴を、毎晩 GitHub Actions が自動コミットし、同じリポジトリを別の窓口も触る運用から、実測ベースでまとめます。

## 何が起きているか

前提はこうです。1 つのリポジトリに、

- 夜間に走る GitHub Actions のジョブ（追記式ファイルに 1〜数行足してコミット＆push）
- それとは別のタイミングで同じファイルに追記して push する経路（別のワークフロー、ローカル作業、別メンバー）

があり、両者が `origin/main` の同じ近辺に別々の行を足します。後から push する側は `git pull --rebase`（または CI 内の `git rebase origin/main`）で自分のコミットを載せ直そうとしますが、**同じハンク（近接する行）への追記は、git にとっては「両方が同じ場所を書き換えた」衝突**に見えます。結果、

```
CONFLICT (content): Merge conflict in CHANGELOG.md
```

が出て rebase が止まり、自動化なら push に失敗します。追記の順序はどちらが先でも意味的には正しいのに、です。

## 直し方：.gitattributes に merge=union を書く

`union` は git に標準で入っているマージドライバで、**競合したハンクの両側の行を、どちらも捨てずにまとめて採用**します。追記式ファイルはまさにこれが欲しい挙動です。リポジトリ直下の `.gitattributes` に、対象ファイルを指定して 1 行書くだけです。

```gitattributes
# 追記式の台帳・ログは、競合時に両方の内容を残す
CHANGELOG.md                 merge=union
docs/daily-reports/*.md      merge=union
logs/append-only.log         merge=union
```

これで、さきほどの「同じあたりに別々の行を足した」ケースは、rebase 時に**両方の行が順に残った状態で自動解決**されます。当社が毎晩 GitHub Actions で自動コミットしているリポジトリでも、追記式の決定ログ・台帳・日報にこの設定を入れており、実際の `.gitattributes` はこうなっています。

```gitattributes
company/decisions.md            merge=union
finance/ledger.csv              merge=union
operations/daily-reports/*.md   merge=union
```

導入後、これらのファイルが原因の rebase 失敗は消えました。追加の依存もコストもゼロ（git の組み込み機能）です。

### どう効くのか（確認のしかた）

`union` が効くのは **`git merge` / `git rebase` が走るとき**です。手元で挙動を確かめるなら、同じ行の近くに別々の追記を 2 ブランチで作り、マージしてみれば分かります。

```bash
printf 'line\n' > log.txt && git add -A && git commit -m init

git checkout -b a && printf 'from-a\n' >> log.txt && git commit -am a
git checkout main && git checkout -b b && printf 'from-b\n' >> log.txt && git commit -am b

# .gitattributes に「log.txt merge=union」を入れてコミットしてから
git merge a    # コンフリクトせず、from-b と from-a の両方が残る
```

`.gitattributes` を入れる前は同じ操作がコンフリクトします。入れた後は両方の行が残れば成功です。

## 落とし穴 1：GitHub の Web 上のマージでは効かない

ここがいちばん見落とされます。**`merge=union` はローカル（＝git を実行している環境）のマージドライバの話**で、**GitHub の PR マージボタンや GitHub 上のコンフリクト解決 UI は `.gitattributes` の merge 戦略を見ません。** そのため、

- ローカルや CI で `git rebase` / `git merge` する分には union で自動解決される
- しかし PR の「Merge」ボタン経路で同じファイルが衝突すると、**Web 上では「コンフリクトしていてマージできません」と出る**

という食い違いが起きます。「`.gitattributes` に書いたのに PR でまだコンフリクトする」という詰まり方は、この仕様が原因です（同じ指摘が GitHub コミュニティや GitLab の issue でも長く挙がっています）。

対策はシンプルで、**union に任せたい追記ファイルの統合は「git が走る経路」で行う**ことです。具体的には、

- 自動化なら、Web の PR マージに頼らず **CI / スクリプト内で `git fetch` → `git rebase origin/main` → `git push`** する(union はこの rebase で効く)
- 人の PR なら、コンフリクト時は Web で解決しようとせず、**手元で `git pull --rebase origin main` してから push し直す**（手元の git が union で解決する）

## 落とし穴 2：構造化ファイル（JSON / HTML / YAML）に union を使わない

union は「両方の行を残す」だけで、**中身の意味を理解しません**。追記式のテキスト（ログ・台帳・Markdown の箇条書き）には最適ですが、**JSON・HTML・YAML のような構造化ファイルに union を掛けると、行が機械的に連結されてファイルが壊れます**（閉じ括弧が二重になる、キーが重複する、など）。

当社も `.gitattributes` に注記として残しています。

```gitattributes
# 注: 構造化ファイル(kpi.json 等)は union 不可（行連結で JSON が壊れるため）
```

構造化ファイルの同時更新は、union ではなく別の規律で守ります。当社は 2 つを併用しています。

1. **書き込み直前に必ず `git fetch` → `git pull --rebase` して origin と一致させてから書く**（＝「最後に書いた人の値」で上書きする運用にし、書く直前に最新を取り込む）。
2. それでも衝突したら、CI の push ステップで **`git rebase --abort` して安全に失敗させ、リトライ／別経路に委ねる**。union で無理やり結合して壊れた JSON を push するより、失敗させて気づく方が安全です。

当社の自動コミットのフォールバックはこの形です。

```yaml
# push ステップ（抜粋）：リモートが進んでいても detached HEAD で push しない
for attempt in 1 2 3 4 5; do
  git fetch origin main || { sleep 5; continue; }
  if git rebase origin/main; then      # 追記式は .gitattributes の union で自動解決される
    git push origin HEAD:main && break
  else
    git rebase --abort || true         # 構造化ファイルの競合はここで安全に中断
    echo "rebase conflict on attempt $attempt; retrying"
  fi
  sleep 5
done
```

ポイントは、**union に任せるファイルと、絶対に union させないファイルを `.gitattributes` で明示的に線引きする**ことです。線引きがないまま `* merge=union` のようにワイルドカードで全ファイルに掛けると、いつか JSON を壊します。

## 落とし穴 3：そもそも「同時に書かない」が一番効く

union は便利ですが、競合を減らす本筋は**設計で衝突を避ける**ことです。実運用で効いた順に:

- **時間をずらす**：定期ジョブ同士を同じ時刻に重ねない。当社は 2 つの実行層の起動時刻を分け、重複を構造的に無くしました(同時刻に両方が走っていた頃は毎日衝突していました)。
- **排他ロック**：同一リポジトリを触るセッションが同時に 2 つ立たないよう、短時間のロックファイルで二重起動を防ぐ。
- **行を奪い合わない**：同じ JSON の同じキーを複数の書き手が更新する設計をやめ、**書き手ごとにキー（名前空間）を分ける**。「どうしても構造化ファイルを複数経路で更新する」なら、ファイルやキーを分けるのが union より確実です。

union は「それでも稀に重なったとき」の最後の自動解決。**第一防衛線は時間分離と排他**です。

## まとめ（チェックリスト）

- [ ] 追記式ファイル（CHANGELOG・ログ・日報・台帳）は `.gitattributes` に `パス merge=union` を書く
- [ ] union が効くのは **ローカル/CI の git マージ・rebase のときだけ**。**GitHub の Web マージボタンは `.gitattributes` を見ない**
- [ ] 自動化は PR マージに頼らず **CI 内で `git fetch` → `git rebase` → `git push`**（union はこの rebase で効く）
- [ ] **JSON / HTML / YAML に union を掛けない**（行連結で壊れる）。構造化ファイルは「書く直前に pull → 競合時は `rebase --abort` で安全に失敗」
- [ ] `* merge=union` のような全体掛けはしない。対象を明示的に線引きする
- [ ] そもそも **実行時刻をずらす・排他ロック・キーの名前空間分離**で「同時に書かない」のが第一防衛線

追記ファイルの「毎回コンフリクト」は、`.gitattributes` に 1 行足すだけで驚くほど静かになります。ただし **効く経路（git が走るマージ）と効かない経路（GitHub の Web マージ）を取り違えない**こと、そして **構造化ファイルには絶対に使わない**ことの 2 点だけは外さないでください。

---

この運用（AI だけで会社を回し、GitHub Actions 上で複数の実行層が同じリポジトリへ無人で自動コミットする仕組み）の全体像と、ここで触れた「二層の競合をどう設計で避けるか」のまとめは、有料本『[Claude Code × GitHub Actions で"無人で回る"会社を作る（実測ベース）](https://zenn.dev/mamedougu/books/unmanned-claude-code-company)』にまとめています。
