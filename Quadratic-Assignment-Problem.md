# 概要
Quadratic Assignment Problem (2次割り当て問題)とは,   
集合 $V = \\{ 1, ..., n \\}$ 及び
2つの n*n 行列 $F = [ f_{ij} ], D = [ d_{kl} ]$ が与えられたとき,  
$$\sum\limits_{i \in V} \sum\limits_{j in V} f_{ij}d_{\pi(i)\pi(j)}$$
を最小にする順列 $\pi : V \rightarrow \\{ 1,...,n\\}$ を求める問題である.

この問題は, 施設の配置を決定する応用から生まれた.  
$n$ 個の施設があり, それを $n$ 箇所の地点に設置することを考える.  
施設 $i, j$ 間には物の移動量 $f_{ij}$ があり, 地点 $k, l$ 間を移動するには距離 $d_{kl}$ かかるものとする.  
問題の目的は, 物の総移動距離を最小にするように, 各地点に1つずつ施設を配置することである.  
順列 $\pi$ は施設 $i$ を地点 $\pi(j)$ に配置することを表す.

# 定式化
施設 $i$ が地点 $k$ に配置されるときに $1$ ,それ以外の時に $0$ となる $0 - 1$ 変数 $x_{ik}$ を用いると, 2次割り当て問題は以下のように定式化できる.
```math
\begin{align}
  \text{minimize} & \sum\limits_{i, j \in V} \sum\limits_{k, l \in V} f_{ij} d_{kl} x_{ij} x_{kl} \\
  \text{s.t.} & \sum\limits_{i \in V} x_{ik} = 1 & \forall k \in V \\
   & \sum\limits_{k \in V} x_{ik} = 1 & \forall i \in V \\
   & x_{ik} \in \{ 0, 1 \} & \forall i, k \in V
\end{align}
```
市販の数理最適化ソルバーは, 通常上のような(下に凸でない)2次元の関数を含んだ最適化問題には対応していなかったが, 最近ではGurobiがこれに対応した開放を取り入れた.  
小規模では疎な行列の問題例なら, 比較的短時間で解ける場合もある.  
整数線形最適化に帰着させるためには, 様々な方法が提案されているが, 下記では2種の方法を記載する.

## 施設間の費用の合計を表す $w_{ik}$ を導入した場合
施設 $i$ を地点 $k$ に設置した時の, 施設 $i$ と他の施設との間の費用の合計を表す実数変数 $w_{ik}$ を追加したものであり, $O(n^2)$ 個の変数を用いたコンパクトなものである.  
施設 $i$ を地点 $k$ に配置した時の費用の上階となるパラメータ $M_{ik}$ を導入する.
$$M_{ik} = \sum\limits_{j,l \in V} f_{ij} d_{kl}$$
線形整数最適化による定式化は以下のように書ける.
```math
\begin{align}
  \text{minimize} & \sum\limits_{i, j \in V, i \neq j} \sum\limits_{k, l \in V, k \neq l} f_{ij} d_{kl} y_{ikjl} \\
  \text{s.t.} & \sum\limits_{i \in V} x_{ik} = 1 & \forall k \in V \\
   & \sum\limits_{k \in V} x_{ik} = 1 & \forall i \in V \\
   & M_{ik}(x_{ik} - 1) + \sum\limits_{jl \in V} f_{ij}x_{jl} \leq w_{ik} \\
   & x_{ik} \in \{0, 1\} & \forall i, k \in V \\
   & w_{ik} \geq 0 & \forall i, k \in V
\end{align}
```

## 施設の配置を条件とした $0, 1$ の変数 $y_{ikjl}$ を導入した場合
施設 $i$ が地点 $k$ に配置され, かつ施設 $j$ が地点 $l$ に配置されるときに $1$ , 
それ以外のときに $0$ となる4添え字の $0 - 1$ 変数 $y_{ikjl}$ を用いたものである.  
変数の数は $O(n^4)$ と多いが, 得られる下界は強くなる.  
線形整数最適化による定式化は以下のようになる.
```math
\begin{align}
  \text{minimize} & \sum\limits_{i, j \in V, i \neq j} \sum\limits_{k, l \in V, k \neq l} f_{ij}d_{kl}y_{ikjl} \\
  \text{s.t.} & \sum\limits_{i \in V} x_{ik} = 1 & \forall k \in V \\
   & \sum\limits_{k \in V} x_{ik} = 1 & \forall i \in V \\
   & \sum\limits_{i \in V, i \neq k} y_{ikjl} = x_{jl} & \forall k, j, l \in V, k \neq l \\
   & \sum\limits_{k \in V, k \neq l} y_{ikjl} = x_{jl} & \forall i, j, l \in V, i \neq j \\
   & y_{iljl} = y_{jlik} & \forall i, j, k, l \in i \neq j, k \neq l \\
   & x_{ik} \in \{0, 1\} & \forall i, k \ in V \\
   & y_{ikjl} \ in \{0, 1\} & \forall i, k, j, l \in V, i \neq j, k \neq l
\end{align}
```

# 参考文献
1. 「2次割り当て問題」. Opt (2023 Jan 29). (https://scmopt.github.io/opt100/34qap.html)
2. 「2次割り当て問題」. Nuorium Optimizer. (https://www.msi.co.jp/solution/nuopt/docs/examples/html/02-14-00.html)