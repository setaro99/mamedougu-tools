---
title: "GitHub Actions で Pillow の日本語が豆腐（□）になる — フォントの入れ方と化け検知"
emoji: "🈳"
type: "tech"
topics: ["githubactions", "python", "pillow", "font", "cjk"]
published: false
---

ローカルの Mac や Windows では日本語がちゃんと描けるのに、GitHub Actions のランナー（Ubuntu）で同じ Python / Pillow のコードを動かすと、生成された PNG の日本語が全部 `□□□`（いわゆる「豆腐」）になる——。画像を無人生成するワークフローを組んでいると、ほぼ必ず一度は踏みます。

原因と、確実な直し方、そして**「豆腐のまま成果物を出してしまう事故」を自動で止める方法**を、実際に毎晩 Pillow で画像を生成しているワークフローの運用からまとめます。

## なぜ豆腐になるのか

豆腐（`□`）は「その文字のグリフを持っているフォントが見つからなかった」ときの代替表示です。原因はほぼ一つで、**GitHub Actions の Ubuntu ランナーには日本語（CJK）フォントが最初から入っていない**ことです。

Pillow の `truetype()` にフォントパスを渡さず `load_default()` で済ませていたり、ローカルにしか無いフォントパス（`/System/Library/Fonts/...` など）を書いていたりすると、ランナー上ではそのフォントが存在せず、ラテン文字は出ても日本語グリフが無いので豆腐になります。ローカルで動くのは、OS が最初から日本語フォントを持っているからにすぎません。

## 直し方 1：ランナーに CJK フォントを入れる

いちばん確実なのは、ジョブの頭で Noto Sans CJK を apt で入れることです。追加費用はかかりません。

```yaml
- name: Install Japanese fonts
  run: |
    sudo apt-get update
    sudo apt-get install -y fonts-noto-cjk fonts-noto-cjk-extra
```

入ったか・どのパスにあるかは `fc-list` で確認できます。日本語グリフを持つフォントだけを絞り込むには `:lang=ja` を付けます。

```bash
fc-list :lang=ja | head
# /usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc: Noto Sans CJK JP:style=Regular ...
```

## 直し方 2：Pillow に「実在するフォントパス」を明示する

フォントを入れても、Pillow 側でそのパスを渡さなければ意味がありません。`.ttc`（複数書体をまとめた TrueType Collection）は `index` で書体を選べます。

```python
from PIL import ImageFont

FONT_PATH = "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc"
font = ImageFont.truetype(FONT_PATH, size=48, index=0)
```

ポイントは 3 つです。

- **パスをハードコードする前に、そのパスが本当に存在するか確認する。** `fc-list` の出力をそのままコピーするのが安全です。ディストリやパッケージのバージョンでパスは変わります。
- **等幅の日本語が要るとき**（表組みや数字揃え）は **Noto Sans Mono CJK（`NotoSansMonoCJK`）** を使う。ただしパッケージ名・パスは環境で変わるので `fc-list :lang=ja | grep -i mono` で実在を確認してから渡す。ラテン専用の `Noto Sans Mono` には日本語グリフが無く、これを使うと本記事が警告している豆腐が出るので混同しない。プロポーショナルフォントで桁を揃えようとすると崩れます。
- **絵文字は別腹。** Noto Sans CJK には絵文字グリフが無いので、`✅ 📌 🚨` のような文字は CJK フォントでは豆腐になります。画像に焼くなら `✓ ※ ⚠` のような記号へ置換するか、絵文字フォントを別途読み込む判断がいります。

## いちばん大事：出力後に「化けていないか」を機械で検知する

フォントを入れてパスを通しても、**ワークフローは豆腐のまま緑（成功）で通ってしまう**のが最悪のパターンです。Pillow は「グリフが無いので豆腐を描いた」ことをエラーにしません。CI は成功し、化けた画像がそのまま成果物として出ていきます。描画が「成功」したことと、意図した文字が「読める状態で出た」ことは別物です。

そこで、生成後に 2 つの軽いチェックを入れています。どちらもライブラリ不要で数行です。

**チェック A：墨（インク）が十分に乗っているか。** 豆腐や空描画だと、本来文字があるはずの領域の黒ピクセルが極端に少なくなります。描いた文字数に対して「墨ピクセルの割合」が下限を下回ったら失敗させます。

```python
from PIL import Image

def ink_ratio(img: Image.Image) -> float:
    g = img.convert("L")
    px = list(g.getdata())
    dark = sum(1 for v in px if v < 128)
    return dark / len(px)

img = Image.open("out.png")
assert ink_ratio(img) > 0.002, "描画がほぼ空＝フォント未適用/豆腐の疑い"
```

しきい値は生成物ごとに実測して決めます（当社は、正常に描けた基準画像の ink_ratio を見てから下限を引いています）。

**チェック B：豆腐そのものを探す。** 代替グリフが矩形（`�` や連続する `□`）で出るケースは、描画前のテキストに制御文字・未対応文字が混ざっていないかを `str` 側で検査しておくと、画像にする前に弾けます。描く予定の全文字について、使うフォントがグリフを持っているかを調べる方法もあります。

```python
from fontTools.ttLib import TTFont  # fonttools が入っていれば

def missing_glyphs(text: str, font_path: str, index: int = 0) -> set:
    ttf = TTFont(font_path, fontNumber=index)
    cmap = ttf.getBestCmap()
    return {ch for ch in set(text) if ord(ch) not in cmap and not ch.isspace()}
```

`missing_glyphs` が空でなければ、その文字はそのフォントでは豆腐になります。画像を作る前に気づけるので、絵文字の置換漏れもここで止まります。

## まとめ（チェックリスト）

- [ ] ジョブ冒頭で `fonts-noto-cjk` を apt install する（費用¥0）
- [ ] `fc-list :lang=ja` で**実在するフォントパス**を確認し、Pillow の `truetype()` にそのパスを渡す
- [ ] `.ttc` は `index` で書体を選ぶ／等幅が要るなら mono 系を使う
- [ ] **絵文字は CJK フォントに無い**と割り切り、記号へ置換するか専用フォントを用意する
- [ ] 生成後に **ink_ratio（墨の割合）** で空描画・豆腐を検知して失敗させる
- [ ] 描画前に **未対応グリフ** を検査し、画像化前に弾く

「CI が緑」＝「画像が読める」ではありません。**成功判定を、描画の成否ではなく出力の中身で取る**ことが、無人生成で豆腐を世に出さないために最も確実に効いた守りでした。

---

この運用（AI だけで会社を回し、GitHub Actions 上で Pillow による画像生成や記事・本の公開を無人で行う仕組み）の全体像と、ここで触れた「成功シグナルを出力の中身で取る」設計のまとめは、有料本『[Claude Code × GitHub Actions で"無人で回る"会社を作る（実測ベース）](https://zenn.dev/mamedougu/books/unmanned-claude-code-company)』にまとめています。
