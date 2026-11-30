# 構成と証明で確かめる数学

問題の原典、答え、第三者が手元で再現できる検証器をまとめています。個々のリンクは結果を発表した版を指します。

| 問い | 結果 | 証明と再現手順 |
|---|---|---|
| 円周上の少数の目盛りで、すべての差を表せるか | 512個の位置なら27点、1,024個なら39点の目盛りで足りる。文字列の接尾辞配列構築で使う差被覆の具体例。最小点数の判定は残る。 | [目盛りと再現手順](https://github.com/Crazykimwipe/cyclic-difference-covers/tree/v1.0.0) · [接尾辞配列の原論文・表2](https://www.cs.helsinki.fi/u/tpkarkka/publications/jacm05-revised.pdf) |
| 反魔方陣を魔方陣の中央に置けるか | 一重の整数枠はすべてのサイズで不可能。4×4 では一律に 24 を加えれば**二重枠で必ず** 1〜64 の魔方陣にできる。 | [一重枠の証明と Lean](https://github.com/Crazykimwipe/centered-antimagic-obstruction/tree/v2.0.0) · [二重枠の構成と 8×8 の実例](https://github.com/Crazykimwipe/centered-antimagic-obstruction/tree/v2.0.0/two-rings) |
| 連続する81個のパンデジタル数で作る9×9魔方陣の和は何種類か | **10種類**。最小は 9,345,821,706。14候補すべてに盤面か不可能性の証明がある。最大の盤面は Peter Kogel が2016年に発表。 | [全候補と盤面](https://github.com/Crazykimwipe/pandigital-magic-squares/tree/v2.0.0#complete-classification) · [出題文](https://primepuzzles.net/puzzles/puzz_849.htm) |
| 階段状に角を切った長方形を棒で敷き詰められるか | 切り込みのサイズ、長方形の寸法、水平・垂直の棒の長さから判定できる。単位幅で2段以上切ると長さ3以上の同じ棒ではすべて不可能。 | [判定表・図・証明](https://github.com/Crazykimwipe/staircase-corner-bar-tilings/tree/v1.0.0) |
| 隣接する数の和からできる分割は、相異なる部分への分割にどれほど近いか | OEIS A390446 の既知の極限に対して、誤差の先頭2項と、任意の次数まで求める式を得た。極限そのものの証明は先行研究による。 | [漸近展開・先行研究・5,000項の検算](https://github.com/Crazykimwipe/adjacent-sums-asymptotics/tree/v1.0.0) |
| 格子の各マスが近傍の半数以上と違う色になる塗り方はいくつあるか | 幅3・4・5の帯で経験的に知られていた漸化式を証明。最小次数は順に 3、14、29。 | [小さな盤面での説明・証明](https://github.com/Crazykimwipe/majority-grid-recurrences/blob/08b58a812fa3b9ab4c8e7747a97c2f29a1cbb709/README.ja.md) |

## 残った問い

9×9魔方陣で、盤の端をまたぐ斜めの線を含む36本すべての和をそろえられるか。成立しうる和を3個に絞り、うち2個が平行移動で同値だと確認しました。残るのは本質的に異なる2例です。[未解決の2例と、既に除外できた構成](https://github.com/Crazykimwipe/pandigital-magic-squares/tree/v2.1.0/pandiagonal)

引用には各リポジトリの **Cite this repository** が使えます。公開時点は各 Release に記録しています。各成果の先行文献と探索範囲、研究・構成・コードにおける AI の関与は個別の README に記しています。
