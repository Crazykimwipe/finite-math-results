# 先行研究と公開記録

数学の証明が確定するのは、定理や反例が正しいことです。先取権を判断するときは、同じ結論が先に公表されていたかを、定義と仮定をそろえて調べます。下表の時刻は GitHub Release API の `publishedAt` を日本時間に換算した値です。版別 DOI から、その版の証明・コードを確認できます。時刻には公開の証拠としての意味があり、発見の順序には文献調査が別途必要です。

| 結論 | GitHub 公開時刻（2026年11月30日 JST） | 固定版 |
|---|---|---|
| 最小のターゲット・ラムゼー反例は蝶ネクタイ | 22:55:43 | [v2.1.0](https://github.com/Crazykimwipe/target-ramsey-counterexamples/releases/tag/v2.1.0) · [DOI](https://doi.org/10.5281/zenodo.24686238) |
| Protasov–Wang の問題1に対する次数13の唯一の最小反例 | 23:36:29 | [v1.0.0](https://github.com/Crazykimwipe/radix-digit-growth/releases/tag/v1.0.0) · [DOI](https://doi.org/10.5281/zenodo.24687390) |
| 二つのラムゼー数が異なる最小の正方格子は3×3 | 23:39:06 | [v3.0.0](https://github.com/Crazykimwipe/target-ramsey-counterexamples/releases/tag/v3.0.0) · [DOI](https://doi.org/10.5281/zenodo.24687470) |
| 任意の整数基数と有限の数字集合に対する滑らかな成長の判定 | 23:44:09 | [v1.1.0](https://github.com/Crazykimwipe/radix-digit-growth/releases/tag/v1.1.0) · [DOI](https://doi.org/10.5281/zenodo.24687597) |
| 既知の3周期以外の正の5n+1周期には奇数が21,306個以上 | 23:49:23 | [v1.0.0](https://github.com/Crazykimwipe/five-n-plus-one-cycles/releases/tag/v1.0.0) · [DOI](https://doi.org/10.5281/zenodo.24687733) |

## 主張ごとの照合

2026年12月1日 01:18:32 JST、Chee が第 IV 節で問うた最小アルファベット閾値を、すべての語長で与える証明を公開しました。Wu と Peng はこれに先立ち、閾値が $n^2/2+O(n)$ であることを証明し、$n\ge12$ の大きな例外を明示しました。今回、その例外が最後であることを証明し、短い語長も含めて閾値を決定しました。[Chee の問題文](https://arxiv.org/html/2611.28776v2#S4) · [Wu・Peng の先行結果](https://doi.org/10.5281/zenodo.24590143) · [GitHub Release](https://github.com/Crazykimwipe/non-overlapping-code-thresholds/releases/tag/v1.0.0) · [版別 DOI](https://doi.org/10.5281/zenodo.24690071)

同日 01:18:31 JST、固定アルファベットの非重複符号で正の対数補正を達成する明示的な構成を公開しました。古典的な Gilbert–Levenshtein 構成が最適になる語長が無限個あるかという Blackburn の問いに対し、最初の $N$ 個のうち該当し得る語長が $O_q(\sqrt N)$ 個であることを示しました。無限個かどうかと、最大符号自身の二次項は引き続き未決着です。[Blackburn の原文](https://arxiv.org/html/2611.21913v2#S1) · [GitHub Release](https://github.com/Crazykimwipe/non-overlapping-codes-second-order/releases/tag/v1.0.0) · [版別 DOI](https://doi.org/10.5281/zenodo.24690069)

同日 01:18:16 JST に公開した漸近構成の改訂版では、全アルファベットで一様な構成の適用範囲を $n\ge4096$ と明示し、長さ7の計算を独立ノートにまとめました。[GitHub Release](https://github.com/Crazykimwipe/non-overlapping-codes/releases/tag/v2.0.0) · [改訂版 DOI](https://doi.org/10.5281/zenodo.24690063)

2026年12月1日 00:25:25 JST、非重複符号の全長にわたる漸近構成を公開しました。2013年の Chee らは最適値の同じ下限をすでに記載し、その具体的な符号族の証明では長さを部分列に沿って選んでいます。今回の成果は、すべての十分大きな長さでの構成と誤差評価、および2024年の Blackburn らが例示した長さ列での厳密な改善です。[先行研究の照合](https://github.com/Crazykimwipe/non-overlapping-codes/blob/v1.0.0/related-work.md) · [v1.0.0](https://github.com/Crazykimwipe/non-overlapping-codes/releases/tag/v1.0.0) · [版 DOI](https://doi.org/10.5281/zenodo.24688725)

- **Newman 多項式。** Protasov と Wang の2018年論文の §6、問題1は、すべての Newman 2-円分多項式が二項式積かを問うています。同節では、より広い Newman 円分多項式のクラスについて Borwein と Choi の私信による数値例が言及されています。Billey と Swanson の公開列挙も、今回の多項式を含む広いクラスを次数18まで扱います。先取権の対象は、**この多項式が問題1の反例であることを明示し、次数13の最小性と一意性を証明したこと**です。多項式そのものの初出は確認していません。[Protasov–Wang §6](https://doi.org/10.1070/SM9045) · [Billey–Swanson §6 と付録](https://arxiv.org/abs/2305.07620) · [付属の列挙コード](https://sites.math.washington.edu/~billey/papers/CGFs/)
- **任意基数。** Protasov の先行定理は二進法、Coons の定理6は連続した数字集合を扱います。Coons は §3 で、任意の有限集合について滑らかな成長を決める母関数の性質を尋ねています。今回の判定は、0 と正の数字を含む有限集合・整数基数2以上について、各整数の表示数が `c n^α` に漸近する必要十分条件です。任意の整数倍率に対する既存のスプライン分類にも多項式の割り切り条件が現れます。照合の対象は、**表示数の漸近から多項式の逆数形を導き、極の重複度で成長を判定する定理**です。§3 の単調性の問いは別に残っています。[Protasov](https://doi.org/10.1090/mcom/3128) · [Coons の定理6・§3](https://arxiv.org/html/2611.08109v1#S3) · [Dai–Feng–Wang](https://www.math.hkust.edu.hk/~yangwang/Reprints/refinable-spline-dai-feng.pdf) · [公開証明](https://github.com/Crazykimwipe/radix-digit-growth/blob/v1.1.0/general-radix/criterion.md)
- **ターゲット・ラムゼー数。** Chartrand と Zhang の問いに対して Lecomte は反例の存在と十分大きな格子での不一致を示しました。同論文の注5・14が残すのは、最小のグラフと最初の正方格子です。該当する公開成果は **5頂点・6辺の蝶ネクタイが両最小値を同時に達成する唯一の形**であることと、**最小の正方格子は3×3**であることです。3×3のターゲット・ラムゼー数は14以上までを証明しています。[Chartrand–Zhang](https://combinatorialpress.com/jcmcc-articles/volume-131/target-ramsey-numbers-in-graphs/) · [Lecomte の注5・14](https://arxiv.org/html/2608.06446v1) · [格子の証明](https://github.com/Crazykimwipe/target-ramsey-counterexamples/blob/v3.0.0/square-grids/README.ja.md)
- **5n+1。** Simons の2008年の系10には、最小要素が100万を超え、局所最小点が22〜61個という範囲で、同じ奇数項数の下界が出ます。Winkler の2026年論文と OEIS A400205 では、21,306 は連分数近似と語の数え上げに関係する指数です。今回照合した主張は、**既知の3周期を除いた実際の正整数周期すべてに、最小要素や局所最小点数の仮定なしで同じ下界が成り立つ**ことです。[Simons の§4、系10](https://www.impan.pl/shop/en/publication/transaction/download/product/82891) · [Winkler の§2–4](https://arxiv.org/html/2609.22303v1) · [OEIS A400205](https://oeis.org/A400205) · [公開証明](https://github.com/Crazykimwipe/five-n-plus-one-cycles/blob/v1.0.0/README.ja.md)

任意基数の定理に近い解析上の先行成果として、Poulet と Rivoal の系1は一階 Mahler 積の半径方向の厳密な展開を与えています。この展開と Randé の自然境界定理からも、滑らかな係数成長を仮定した場合の有理性を導けます。べき乗漸近が対数周期因子を定数にし、残る形が $z=1$ 近傍の弧を越えて解析接続できるからです。Checcoli と Roques の定理1.1も、単位根での有界性という条件から同型の方程式の有理性を導きます。先取権の比較では、これらの有理性の結果と、今回公開した係数の必要十分条件・有限判定を区別します。[Poulet–Rivoal、序論と系1](https://rivoal.perso.math.cnrs.fr/articles/asympmahler.pdf) · [Checcoli–Roques、定理1.1](https://math.univ-lyon1.fr/~roques/OSAPMF.pdf)

## 調査範囲と引用時の表現

2026年12月1日 JST 時点で、各出題論文、引用・関連文献、著者公開資料、arXiv、OEIS、公開ウェブを照合しました。主な検索語は `Protasov Wang Newman 2-cyclotomic Problem 1 counterexample`、`smooth growth arbitrary digit sets Coons Mahler`、`Lecomte first square grid target Ramsey`、`Jahangir gear graph diagonal Ramsey`、`target Ramsey bowtie smallest`、`5x+1 21306 odd period unconditional` です。検索結果は変動し、未公開資料や索引にない記録もあり得ます。

現時点の引用文は「原論文の該当する問いに対し、上記の結論と証明を公開した。記載の調査範囲では、同じ結論を明示して証明した先行公表を確認できなかった」です。先行する定理、反例、プレプリント、公開コードがあれば、最初に確認できる公開日と該当箇所を添えて [GitHub Issues](https://github.com/Crazykimwipe/finite-math-results/issues) にお知らせください。

格子の成果を紹介する場合は「調査した公開文献の範囲では、Lecomte の注5の問いに対する最初の公表証明です。差が出る最小の正方格子が3×3であることを示しました」と書けます。英語では “To our knowledge, this is the first publicly available proof that the smallest square grid with a target Ramsey gap is the 3-by-3 grid, answering Lecomte’s Remark 5.” と表現できます。ここでの公表は、誰でも読める形で証明を公開したことを指します。
