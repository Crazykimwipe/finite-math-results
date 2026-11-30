# 構成と証明で確かめる数学

各問題の答えから、GitHub 上の証明と検証手順、Zenodo に保存した引用用の版に進めます。

| 問い | 結果 | 証明と再現手順 |
|---|---|---|
| 通常のラムゼー数とターゲット・ラムゼー数が異なる最小のグラフは何か | **最小は5頂点・6辺**。両方を同時に達成するのは蝶ネクタイだけで、2つの数は **9 と 10**。5辺の全26型を除外した。6頂点のはしごでは 8 と 9。 | [日本語の証明と再現手順](https://github.com/Crazykimwipe/domino-target-ramsey/blob/v2.0.0/README.ja.md) · [Lean 証明](https://github.com/Crazykimwipe/domino-target-ramsey/tree/v2.0.0/formal) · [Lecomte の問い・注14](https://arxiv.org/abs/2608.06446) · [DOI](https://doi.org/10.5281/zenodo.24685981) |
| 円周を160等分したとき、すべての距離を時計回りに測るには目盛りがいくつ要るか | **最小は14点**。13点が表せる差は0を含めて最大157通り。256等分では17点を排除し、最小は18点か19点に絞った。512等分なら27点、1,024等分なら39点で足りる。 | [目盛りの座標と検証器](https://github.com/Crazykimwipe/cyclic-difference-covers/tree/v1.1.0) · [出題](https://mathoverflow.net/questions/262317/what-is-the-smallest-cardinality-of-a-self-linked-set-in-a-finite-cyclic-group) · [DOI](https://doi.org/10.5281/zenodo.24684383) |
| 子の数が0か奇数に限られる平面木は、辺数とともにどう増えるか | OEIS A101785・A101786 で2026年11月27日に予想された、成長率から漸近定数を求める**2つの等式を証明**。重み付き平面木の共通の式から導ける。 | [証明と整数演算による検証](https://github.com/Crazykimwipe/weighted-plane-tree-asymptotics/tree/v1.0.1) · [DOI](https://doi.org/10.5281/zenodo.24684217) |
| 反魔方陣を魔方陣の中央に置けるか | 一重の整数枠はすべてのサイズで不可能。4×4 では一律に 24 を加えれば**二重枠で必ず** 1〜64 の魔方陣にできる。 | [一重枠の証明と Lean](https://github.com/Crazykimwipe/centered-antimagic-obstruction/tree/v2.0.1) · [二重枠の構成と 8×8 の実例](https://github.com/Crazykimwipe/centered-antimagic-obstruction/tree/v2.0.1/two-rings) · [DOI](https://doi.org/10.5281/zenodo.24684088) |
| 連続する81個のパンデジタル数で作る9×9魔方陣の和は何種類か | **10種類**。最小は 9,345,821,706。14候補すべてに盤面か不可能性の証明がある。最大の盤面は Peter Kogel が2016年に発表。 | [全候補と盤面](https://github.com/Crazykimwipe/pandigital-magic-squares/tree/v2.1.1#complete-classification) · [出題文](https://primepuzzles.net/puzzles/puzz_849.htm) · [DOI](https://doi.org/10.5281/zenodo.24684090) |
| 階段状に角を切った長方形を棒で敷き詰められるか | 切り込みのサイズ、長方形の寸法、水平・垂直の棒の長さから判定できる。単位幅で2段以上切ると長さ3以上の同じ棒ではすべて不可能。 | [判定表・図・証明](https://github.com/Crazykimwipe/staircase-corner-bar-tilings/tree/v1.0.1) · [DOI](https://doi.org/10.5281/zenodo.24684092) |
| 隣接する数の和からできる分割は、相異なる部分への分割にどれほど近いか | OEIS A390446 の既知の極限に対して、誤差の先頭2項と、任意の次数まで求める式を得た。極限そのものの証明は先行研究による。 | [漸近展開・先行研究・5,000項の検算](https://github.com/Crazykimwipe/adjacent-sums-asymptotics/tree/v1.0.1) · [DOI](https://doi.org/10.5281/zenodo.24684094) |
| 格子の各マスが近傍の半数以上と違う色になる塗り方はいくつあるか | 幅3・4・5の帯で経験的に知られていた漸化式を証明。最小次数は順に 3、14、29。 | [小さな盤面での説明・証明](https://github.com/Crazykimwipe/majority-grid-recurrences/blob/v1.0.1/README.ja.md) · [DOI](https://doi.org/10.5281/zenodo.24684096) |

## 残った問い

9×9魔方陣で、盤の端をまたぐ斜めの線を含む36本すべての和をそろえられるか。成立しうる和を3個に絞り、うち2個が平行移動で同値だと確認しました。残るのは本質的に異なる2例です。[未解決の2例と、既に除外できた構成](https://github.com/Crazykimwipe/pandigital-magic-squares/tree/v2.1.1/pandiagonal)

引用には各リポジトリの **Cite this repository** が使えます。公開時点は各 Release と Zenodo に記録しています。各成果の先行文献と探索範囲、研究・構成・コードにおける AI の関与は個別の README に記しています。
