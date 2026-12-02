# Naoki Yoshida の研究業績

題名からZenodoの最新版を開けます。引用欄のリンクは表に記した原稿の版に固定されています。

## 代表作

| 論文・プレプリント | 原稿の版 | 引用 |
|---|---|---|
| [3×3行列積・23乗算での44加算の普遍下界](https://doi.org/10.5281/zenodo.24757002) | 1.0 | [DOI](https://doi.org/10.5281/zenodo.24757003) · [証明・再現コード](https://github.com/Crazykimwipe/rank23-addition-lower-bound) |
| [欠損したZIPから、どの数字と文章を確定できるか](https://doi.org/10.5281/zenodo.24745595) | 1.0.0 | [DOI](https://doi.org/10.5281/zenodo.24745596) |
| [非重複符号の漸近構成と最適性の閾値（統合稿）](https://doi.org/10.5281/zenodo.24688724) | 3.0.0 | [DOI](https://doi.org/10.5281/zenodo.24694922) |
| [ファイルサイズを増やさずZIPの2ビット誤りを訂正する](https://doi.org/10.5281/zenodo.24725089) | paper-2026-12-02 | [DOI](https://doi.org/10.5281/zenodo.24725090) |

## 研究草稿・実験ツール

| 成果 | 対象・再現資料 |
|---|---|
| [3×3行列積のカタログに対する57加算下界](https://github.com/Crazykimwipe/reproducible-research-notes/blob/main/rank23-catalogue/paper.pdf) | 62,029公式とその基底変換。[検証器](https://github.com/Crazykimwipe/reproducible-research-notes/tree/main/rank23-catalogue) |
| [4×4行列積の47乗算公式に現れる標数2の成分](https://github.com/Crazykimwipe/reproducible-research-notes/blob/main/rank47-components/paper.pdf) | 二進の5代表についての局所的な障害。[検証器](https://github.com/Crazykimwipe/reproducible-research-notes/tree/main/rank47-components) |
| [Git差分による変更行カバレッジの変動](https://github.com/Crazykimwipe/reproducible-research-notes/tree/main/changed-line-coverage) | 同一PRの再実験で15/19と16/20。入力取得・再現スクリプト付き。 |
| [候補パッチの一行差を抽出するツール](https://github.com/Crazykimwipe/reproducible-research-notes/tree/main/patch-comparison) | 同じ課題の合格・不合格候補をGitツリー単位で比較。 |

## 符号理論の関連稿

| 論文・プレプリント | 原稿の版 | 引用 |
|---|---|---|
| [非重複符号の密度に現れる正の対数補正](https://doi.org/10.5281/zenodo.24690068) | 1.0.0 | [DOI](https://doi.org/10.5281/zenodo.24690069) |
| [非重複符号の最小アルファベット閾値（個別稿）](https://doi.org/10.5281/zenodo.24690070) | 1.0.0 | [DOI](https://doi.org/10.5281/zenodo.24690071) |

## 離散数学・数論

| 論文・プレプリント | 原稿の版 | 引用 |
|---|---|---|
| [2段はしごのターゲット・ラムゼー数](https://github.com/Crazykimwipe/two-row-ladder-target-ramsey) | 1.0.0 | [論文・独立検証器](https://github.com/Crazykimwipe/two-row-ladder-target-ramsey) |
| [基数展開の桁成長と最小反例](https://doi.org/10.5281/zenodo.24687389) | 1.1.0 | [DOI](https://doi.org/10.5281/zenodo.24687597) |
| [法160の最小巡回差被覆](https://doi.org/10.5281/zenodo.24684050) | 1.1.0 | [DOI](https://doi.org/10.5281/zenodo.24684383) |
| [ターゲット・ラムゼー数の最小反例](https://doi.org/10.5281/zenodo.24684734) | 3.0.0 | [DOI](https://doi.org/10.5281/zenodo.24687470) |
| [階段状の角を持つ長方形の敷き詰め](https://doi.org/10.5281/zenodo.24684091) | 1.0.1 | [DOI](https://doi.org/10.5281/zenodo.24684092) |
| [5n+1の正周期に対する下界](https://doi.org/10.5281/zenodo.24687732) | 1.0.0 | [DOI](https://doi.org/10.5281/zenodo.24687733) |
| [奇数出次数の木の二つの漸近定数](https://doi.org/10.5281/zenodo.24684216) | 1.0.1 | [DOI](https://doi.org/10.5281/zenodo.24684217) |
| [格子帯の unfriendly partition の漸化式](https://doi.org/10.5281/zenodo.24684095) | 1.0.1 | [DOI](https://doi.org/10.5281/zenodo.24684096) |
| [9次パンデジタル魔方陣で実現できる和](https://doi.org/10.5281/zenodo.24684089) | 2.1.1 | [DOI](https://doi.org/10.5281/zenodo.24684090) |
| [反魔方陣の縁の構成と障害](https://doi.org/10.5281/zenodo.24684087) | 2.0.1 | [DOI](https://doi.org/10.5281/zenodo.24684088) |
| [OEIS A390446 の隣接和の漸近展開](https://doi.org/10.5281/zenodo.24684093) | 1.0.1 | [DOI](https://doi.org/10.5281/zenodo.24684094) |

<details>
<summary>数学各題の証明・再現手順と残った問い</summary>

| 問い | 結果 | 証明と再現手順 |
|---|---|---|
| 2 のべきから離れた長さでも、非重複符号の古典的な構成を漸近的に改善できるか | **できる**。十分大きいすべての長さで最適な先頭定数を達成する構成を証明した。原論文の二進の長さ列では、最適化した従来法より符号語数が漸近的に約 5.51% 多い。 | [日本語の解説・関連論文](https://github.com/Crazykimwipe/non-overlapping-codes/blob/main/README.ja.md) · [出題論文第 VII 節](https://arxiv.org/html/2211.10309v4#S7) · [版別 DOI](https://doi.org/10.5281/zenodo.24694922) |
| 何文字あれば、最も単純な非重複符号が必ず最大になるか | **すべての語長で最小閾値を決定。** 長さ2〜4では2文字、長さ $n\ge5$ では $(n-1)(\lfloor n/2\rfloor-1)$ 文字。長さ7と8では、それより小さいアルファベットの例外もすべて分類した。 | [日本語の解説・証明](https://github.com/Crazykimwipe/non-overlapping-code-thresholds/blob/main/README.ja.md) · [Chee の問い・第 IV 節](https://arxiv.org/html/2611.28776v2#S4) · [版別 DOI](https://doi.org/10.5281/zenodo.24690071) |
| 非重複符号の最大密度は、極限にどちらから近づくか | アルファベットを固定すると、**十分大きいすべての語長で上から近づく**。明示的な構成が正の対数補正を実現し、最初の $N$ 個の語長で古典構成が最適になり得るのは $O_q(\sqrt N)$ 個に限られる。 | [日本語の解説・検算](https://github.com/Crazykimwipe/non-overlapping-codes-second-order/blob/main/README.ja.md) · [版別 DOI](https://doi.org/10.5281/zenodo.24690069) |
| 使用できる数字を自由に選んだとき、整数の表し方の数は一定のべき乗則に従うか | **任意の整数基数と有限な非負の数字集合**（0 と正の数字を含む）に対して必要十分条件を証明した。成立すれば指数と先頭係数も有限計算で得られる。 | [日本語の証明と判定器](https://github.com/Crazykimwipe/radix-digit-growth/blob/v1.1.0/general-radix/README.ja.md) · [Coons の問い・第3節](https://arxiv.org/html/2611.08109v1#S3) · [DOI](https://doi.org/10.5281/zenodo.24687597) |
| 形が $1+x^a$ の二項式の積で、すべての Newman 2-円分多項式を表せるか | **表せない**。2018年の Protasov–Wang の予想に対する最小次数は13。唯一の最小反例には 1 次と 2 次の項があり、3 次の項がない。 | [8項の反例と日本語の証明](https://github.com/Crazykimwipe/radix-digit-growth/blob/v1.0.0/README.ja.md) · [原論文 §6](https://doi.org/10.1070/SM9045) · [DOI](https://doi.org/10.5281/zenodo.24687597) |
| 通常のラムゼー数とターゲット・ラムゼー数が異なる最小の正方格子はどれか | **3×3**。通常の数はちょうど **12**、ターゲットの数は **14以上**。また、十分に長い2段のはしごでも両者は異なる。 | [日本語の証明と2通りの列挙](https://github.com/Crazykimwipe/target-ramsey-counterexamples/blob/v3.0.0/square-grids/README.ja.md) · [Lecomte の問い](https://arxiv.org/abs/2608.06446) · [DOI](https://doi.org/10.5281/zenodo.24687470) |
| 5n+1 写像に4つ目の正周期があるなら、一周にいくつの奇数が必要か | **少なくとも21,306個**。奇数で $5n+1$、偶数で $n/2$ をそれぞれ1回と数えると70,777ステップ以上。局所最小点の個数を問わず成立する。4つ目の周期の存在は未解決。 | [日本語の証明・検算手順](https://github.com/Crazykimwipe/five-n-plus-one-cycles/blob/v1.0.0/README.ja.md) · [周期に関する Lean 補題](https://github.com/Crazykimwipe/five-n-plus-one-cycles/blob/v1.0.0/formal/Blocks.lean) · [DOI](https://doi.org/10.5281/zenodo.24687733) |
| 通常のラムゼー数とターゲット・ラムゼー数が異なる最小のグラフは何か | **最小は5頂点・6辺**。両方を同時に達成するのは蝶ネクタイだけで、2つの数は **9 と 10**。5辺の全26型を除外した。6頂点のはしごでは 8 と 9。 | [日本語の証明と再現手順](https://github.com/Crazykimwipe/target-ramsey-counterexamples/blob/v2.1.0/README.ja.md) · [Lean 証明](https://github.com/Crazykimwipe/target-ramsey-counterexamples/tree/v2.1.0/formal) · [Lecomte の問い・注14](https://arxiv.org/abs/2608.06446) · [DOI](https://doi.org/10.5281/zenodo.24687470) |
| 円周を160等分したとき、すべての距離を時計回りに測るには目盛りがいくつ要るか | **最小は14点**。13点が表せる差は0を含めて最大157通り。256等分では17点を排除し、最小は18点か19点に絞った。512等分なら27点、1,024等分なら39点で足りる。 | [目盛りの座標と検証器](https://github.com/Crazykimwipe/cyclic-difference-covers/tree/v1.1.0) · [出題](https://mathoverflow.net/questions/262317/what-is-the-smallest-cardinality-of-a-self-linked-set-in-a-finite-cyclic-group) · [DOI](https://doi.org/10.5281/zenodo.24684383) |
| 子の数が0か奇数に限られる平面木は、辺数とともにどう増えるか | OEIS A101785・A101786 で2026年11月27日に予想された、成長率から漸近定数を求める**2つの等式を証明**。重み付き平面木の共通の式から導ける。 | [証明と整数演算による検証](https://github.com/Crazykimwipe/weighted-plane-tree-asymptotics/tree/v1.0.1) · [DOI](https://doi.org/10.5281/zenodo.24684217) |
| 反魔方陣を魔方陣の中央に置けるか | 一重の整数枠はすべてのサイズで不可能。4×4 では一律に 24 を加えれば**二重枠で必ず** 1〜64 の魔方陣にできる。 | [一重枠の証明と Lean](https://github.com/Crazykimwipe/centered-antimagic-obstruction/tree/v2.0.1) · [二重枠の構成と 8×8 の実例](https://github.com/Crazykimwipe/centered-antimagic-obstruction/tree/v2.0.1/two-rings) · [DOI](https://doi.org/10.5281/zenodo.24684088) |
| 連続する81個のパンデジタル数で作る9×9魔方陣の和は何種類か | **10種類**。最小は 9,345,821,706。14候補すべてに盤面か不可能性の証明がある。最大の盤面は Peter Kogel が2016年に発表。 | [全候補と盤面](https://github.com/Crazykimwipe/pandigital-magic-squares/tree/v2.1.1#complete-classification) · [出題文](https://primepuzzles.net/puzzles/puzz_849.htm) · [DOI](https://doi.org/10.5281/zenodo.24684090) |
| 階段状に角を切った長方形を棒で敷き詰められるか | 切り込みのサイズ、長方形の寸法、水平・垂直の棒の長さから判定できる。単位幅で2段以上切ると長さ3以上の同じ棒ではすべて不可能。 | [判定表・図・証明](https://github.com/Crazykimwipe/staircase-corner-bar-tilings/tree/v1.0.1) · [DOI](https://doi.org/10.5281/zenodo.24684092) |
| 隣接する数の和からできる分割は、相異なる部分への分割にどれほど近いか | OEIS A390446 の既知の極限に対して、誤差の先頭2項と、任意の次数まで求める式を得た。極限そのものの証明は先行研究による。 | [漸近展開・先行研究・5,000項の検算](https://github.com/Crazykimwipe/adjacent-sums-asymptotics/tree/v1.0.1) · [DOI](https://doi.org/10.5281/zenodo.24684094) |
| 格子の各マスが近傍の半数以上と違う色になる塗り方はいくつあるか | 幅3・4・5の帯で経験的に知られていた漸化式を証明。最小次数は順に 3、14、29。 | [小さな盤面での説明・証明](https://github.com/Crazykimwipe/majority-grid-recurrences/blob/v1.0.1/README.ja.md) · [DOI](https://doi.org/10.5281/zenodo.24684096) |

## 残った問い

3×3格子のターゲット・ラムゼー数はちょうどいくつか。14頂点あればどんな2色塗りでも格子に至る鎖を作れるかが、次の境目です。[13頂点で失敗する理由](https://github.com/Crazykimwipe/target-ramsey-counterexamples/blob/v3.0.0/square-grids/README.ja.md)

9×9魔方陣で、盤の端をまたぐ斜めの線を含む36本すべての和をそろえられるか。成立しうる和を3個に絞り、うち2個が平行移動で同値だと確認しました。残るのは本質的に異なる2例です。[未解決の2例と、既に除外できた構成](https://github.com/Crazykimwipe/pandigital-magic-squares/tree/v2.1.1/pandiagonal)

引用には各リポジトリの **Cite this repository** が使えます。公開時点は各 Release と Zenodo に記録しています。各成果の先行文献と探索範囲、研究・構成・コードにおける AI の関与は個別の README に記しています。

</details>

[版ごとの公開時刻と先行研究](PRIORITY.md) · [ORCID](https://orcid.org/0009-0004-1743-1701)
