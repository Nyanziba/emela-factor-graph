# emela-factor-graph

位置や姿勢を、たくさんの測定からまとめて求める [Emela](https://github.com/emela-lang/emela) のライブラリです。C++ の GTSAM や g2o にあたります。平面（2D）と空間（3D）の姿勢の因子があります。

まだ作り始めたところです。作るものと順番は [SPEC.md](SPEC.md) にあります。行列、疎な連立方程式、回転と姿勢、自動微分は [emath](https://github.com/Nyanziba/emath) のものを使います。

```emela
import FactorGraph.Optimizer
import FactorGraph.Optimizer.{DEFAULT_OPTIONS}
import FactorGraph.Planar
import FactorGraph.Variables
import Lie.Se2
import Linalg.Mat3

forward = |x: Float| Se2.from_xy_angle(x, 0.0, 0.0)
poses = Variables.of_kind(0, [forward(0.0), forward(1.0), forward(2.0)])
information = Mat3.identity()
factors = [
  Planar.prior(|s| s, poses.key(0), Se2.identity(), information),
  Planar.between(|s| s, poses.key(0), poses.key(1), forward(1.0), information),
  Planar.between(|s| s, poses.key(1), poses.key(2), forward(1.0), information),
  Planar.between(|s| s, poses.key(0), poses.key(2), forward(1.7), information),
]
solution = Optimizer.optimize(poses, factors, DEFAULT_OPTIONS)
# solution.state の x は 0、0.9、1.8
```

- 答えを決めるだけの測定がないときは、`Open` で失敗し、決まらない変数を 1 つ教えます
- 新しいセンサーは、ズレ（残差）を計算する関数を書けば足せます。微分は `Factor.from_residual` が求めます。例は [factor.emel](src/factor.emel) の先頭と [optimizer_test.emel](test/optimizer_test.emel) にあります

## 3D

3D の姿勢は `Se3`、因子は `Spatial` です。ほかの使い方は 2D と同じです。

```emela
import FactorGraph.Optimizer
import FactorGraph.Optimizer.{DEFAULT_OPTIONS}
import FactorGraph.Spatial
import FactorGraph.Variables
import Lie.Se3
import Lie.So3
import Linalg.Mat6
import Linalg.Vec3.{Vec3}

# ドローンが 1 m ずつ 2 回上がった。最初の位置から直接測ると、2 m ではなく 1.7 m だった
up = |z: Float| Se3.from_parts(So3.identity(), Vec3(x: 0.0, y: 0.0, z:))
poses = Variables.of_kind(0, [up(0.0), up(1.0), up(2.0)])
information = Mat6.identity()
factors = [
  Spatial.prior(|s| s, poses.key(0), Se3.identity(), information),
  Spatial.between(|s| s, poses.key(0), poses.key(1), up(1.0), information),
  Spatial.between(|s| s, poses.key(1), poses.key(2), up(1.0), information),
  Spatial.between(|s| s, poses.key(0), poses.key(2), up(1.7), information),
]
solution = Optimizer.optimize(poses, factors, DEFAULT_OPTIONS)
# solution.state の z は 0、0.9、1.8
```

- 情報行列は 6×6 で、並びは x、y、z、回転ベクトルの順です。回転ベクトルは、回転軸の向きに、角度（ラジアン）の長さを持つ 3 つの数です
- ROS の共分散は、`Se3.covariance_in_child` で、測った姿勢から見た向きに直し、`Mat6.inverse` で情報行列にします。測っていない向きの分散が 0 の共分散には、逆行列がありません（`None`）。大きい分散を入れてください
- 下の例に出てくる `Key` の `dimension: 3` は、3D では 6 にします
- 下の例に出てくる `limit` は、1 回に 6 つの数を測るので、`Gnc` では `Robust.limit_99(6)`、`Guarded` では `Robust.limit_9999(6)` にします
- `Optimizer` と `Gnc` はまとめて解くので、最初の値が悪いと、良くない答えで止まることがあります。`Gnc` は、そのとき本物のループもたくさん捨て、それでも `Converged` を返します。長く走った地図では、姿勢を 1 つずつ足す `Incremental` か `Guarded` を使うと、避けられることがあります
- 新しいセンサーの因子の例は、[spatial_test.emel](test/spatial_test.emel) の `finds_poses_from_the_points_that_they_see` にあります

## 間違った測定

「前に来た場所だ」という判定（ループ）は、似た景色で間違うことがあります。1 本の間違いで、地図全体が折れます。

```emela
import FactorGraph.Gnc
import FactorGraph.Gnc.{Suspect}
import FactorGraph.Robust

suspects = loops.map(|f| Suspect(factor: f, limit: Robust.limit_99(3)))
result = Gnc.optimize(poses, odometry, suspects, DEFAULT_OPTIONS)
# result.weights は、使ったループが 1、捨てたループが 0
```

`limit` は、本物の測定なら 100 本に 99 本が超えない値です。この線は、情報行列（誤差の見積もり）が正しいときだけ正しく働きます。見積もりが甘いと、間違いも「ありえる範囲」に入ります。間違いのないデータを解いて、ズレの合計が「測った数の個数 − 求めた数の個数」に近いかを確かめてください。

少しずれた測定が混ざるだけなら、`Robust.huber` で因子を包むほうが軽く済みます。

## 走りながら解く

ロボットが動くたびに姿勢と測定が増えるときは、`Incremental` を使います。毎回すべてを解き直さず、新しい測定が影響する所だけを解き直します。

```emela
import FactorGraph.Incremental
import FactorGraph.Incremental.{DEFAULT_LIMITS, Limits}
import FactorGraph.Variables.{Key}

# i 番目の姿勢の名前。まだ足していない姿勢にも使える
pose = |i: Int| Key(kind: 0, index: i, dimension: 3)

# 最初の姿勢
empty = Incremental.empty(Variables.of_kind(0, []), DEFAULT_LIMITS)
origin = Planar.prior(|s| s, pose(0), Se2.identity(), information)
graph = Incremental.update(empty, |poses| Variables.added(poses, [Se2.identity()]), [origin])

# 動くたびに：1 つ前の推定から次の姿勢を見込み、姿勢と測定を足す
last = Incremental.estimate_of(graph, [pose(0)]).at(pose(0))
guess = last.compose(forward(1.0))
step = Planar.between(|s| s, pose(0), pose(1), forward(1.0), information)
graph1 = Incremental.update(graph, |poses| Variables.added(poses, [guess]), [step])

# 全員の今の推定
Incremental.estimate(graph1)

# 姿勢 1 がどれくらい不確かか（3×3、x、y、角度の順）
Incremental.covariance(graph1, [pose(1)])
```

この例の共分散の対角は 2、3、2 です。x と角度は、最初の姿勢の分散 1 に、1 歩の分散 1 が足されます。y にはもう 1 が足されます。最初の姿勢の向きのぶれが、1 m 先では横のずれになるためです。

- 絶対の位置を測っていないなら、最初の姿勢の `prior` は強くしてください（情報を 1e4 など）。地図をどこに置くかを決めるだけなので、強くしても形は変わりません。弱すぎると、`Open` になったり、次の `Guarded` が本物まで弾いたりします
- 渡した `graph` は変わりません。更新が `Open` で失敗したら、前の `graph` から続けられます（[続けられない場合](docs/incremental-update.md#間違えやすいところ)もあります）。測定が数でない値（NaN）や無限大のときも `Open` になります
- `DEFAULT_LIMITS` では、速さのために 1 mm ほどの変化を伝えません。走り終わったら、しきい値を 0 にして落ち着くまで更新すると、まとめて解いた解になります

```emela
exact = Incremental.with_limits(graph1, Limits(relinearize: 0.0, update: 0.0))
Incremental.settled(exact, 10)
```

- 因子を足したときに何がどの順で更新され、いつ線形化し直すかは、[docs/incremental-update.md](docs/incremental-update.md) にあります
- 間違ったループが混ざるときは、次の `Guarded` を使います

### 間違ったループを捨てながら

`Guarded` は、ループをグラフに入れる前に調べます。

```emela
import FactorGraph.Guarded

forward = |x: Float| Se2.from_xy_angle(x, 0.0, 0.0)
measured = |i: Int, j: Int, x: Float| Planar.between(|s| s, pose(i), pose(j), forward(x), information)

# 1 m ずつ 3 回進んだ
start = [forward(0.0), forward(1.0), forward(2.0), forward(3.0)]
odometry = [origin, measured(0, 1, 1.0), measured(1, 2, 1.0), measured(2, 3, 1.0)]
# 最初の姿勢から 30 m という間違いと、2.9 m という本物
suspects = [measured(0, 3, 30.0), measured(0, 3, 2.9)].map(
  |f| Suspect(factor: f, limit: Robust.limit_9999(3)),
)

empty = Guarded.empty(Variables.of_kind(0, []), DEFAULT_LIMITS)
map = Guarded.update(empty, |poses| Variables.added(poses, start), odometry, suspects)
Guarded.used(map)
# [False, True]
Incremental.estimate(Guarded.graph(map))
# x は 0、0.975、1.95、2.925
```

調べるのは、「足すと、ズレの合計の最小値がいくら増えるか」です。上の例は手で計算できます。

- 3 歩進んだので、距離の見込みは 3 m、分散は 1 + 1 + 1 = 3
- 測定の分散は 1 なので、見込みとの差の分散は 3 + 1 = 4
- 30 m なら、増える量は 27² ÷ 4 = 182.25。線（21.1）を超えるので入れない
- 2.9 m なら、0.1² ÷ 4 = 0.0025。入れる

長く走って位置があいまいになるほど、分散が増えて、線も自然にゆるみます。

先に来た間違いを信じてしまうことはあります。そのあと弾いたループどうしが合っていれば、`needs_review` が真になります。`reviewed` は、どれを使うかを全体で決め直します。

```emela
map1 = if Guarded.needs_review(map) { Guarded.reviewed(map) } else { map }
```

- `reviewed` は全体を何度か解き直すので、2D の 3500 姿勢の地図で 1〜9 秒止まります（Apple M4）。3D では、1 姿勢あたりでその数倍かかります。弾いたループが多いほど長くかかります。誤差を大きく見積もりすぎると、数十秒かかることもあります。待てる時に呼んでください
- 走り終わったら、`needs_review` が偽でも 1 度 `reviewed` を呼んでください。合図が出ないまま、間違いが残っていることがあります
- 線は `limit_9999` を勧めます。`limit_99` は、本物も 100 本に 1 本は弾きます。誤差の見積もりが小さすぎたときに、捨てる本物の数も `limit_9999` より多くなりました
- 推定をさらに細かくしたいときは、`Guarded.graph(map)` に、上の `with_limits` と `settled` を使ってください
- 同じ向きにずれた間違いが続くと、残ることがあります。1 歩ごとの誤差が大きいデータでは、1 本だけの惜しい間違いも残ることがあります。結果は [SPEC](SPEC.md) の「M5b の結果」（2D）と「M6 の結果」（3D）にあります
- 疑う因子だけでは、変数は決まりません。新しい姿勢には、信じる因子を必ず 1 つ付けてください

## 手で解く

上の例を、x だけで手で解きます。ロボットは 1 m ずつ 2 回進んだつもりですが、最初の位置から直接測ると、2 m ではなく 1.7 m でした。

### 1. ズレを数える

今の値は `x0 = 0`、`x1 = 1`、`x2 = 2` です。

| 因子 | 測った値 | ズレ |
|---|---|---|
| 最初の位置 | `x0` は 0 | 0 |
| 1 歩目 | `x1 - x0` は 1 | 0 |
| 2 歩目 | `x2 - x1` は 1 | 0 |
| 直接測った距離 | `x2 - x0` は 1.7 | 0.3 |

ズレの 2 乗の合計は 0.09 です。これが一番小さくなるように、3 つの位置を `d0`、`d1`、`d2` だけ動かします。

### 2. 式を立てる

合計が一番小さい所では、どの変数を動かしても合計が増えません。変数ごとに、その条件を式にします。

```text
 3 d0 -   d1 -   d2 =  0.3
 - d0 + 2 d1 -   d2 =  0
 - d0 -   d1 + 2 d2 = -0.3
```

左の `3` は、`x0` に因子が 3 つ付いていることを表します。`-1` は、2 つの変数が因子でつながっていることを表します。つながっていない変数の所は 0 です。大きい地図では、ほとんどが 0 になります。

### 3. 1 つずつ消す

`d0` を 1 行目から求めて、残りの 2 行に入れます。

```text
d0 = (0.3 + d1 + d2) / 3

 5/3 d1 - 4/3 d2 =  0.1
-4/3 d1 + 5/3 d2 = -0.2
```

`d0` が消えました。残った 2 行の数が変わったのは、`d0` が持っていた情報を `d1` と `d2` に渡したからです。続けて `d1` を消します。

```text
d1 = 0.06 + 0.8 d2

0.6 d2 = -0.12
```

### 4. 逆の順に戻る

```text
d2 = -0.2
d1 = 0.06 + 0.8 × (-0.2) = -0.1
d0 = (0.3 - 0.1 - 0.2) / 3 = 0
```

位置は 0、0.9、1.8 になります。0.3 のズレを 3 つの因子が 0.1 ずつ分け合い、合計は 0.09 から 0.03 に減りました。

### プログラムとの対応

| 手で解いたこと | ファイル |
|---|---|
| ズレと、式の数を求める | `planar.emel`、`factor.emel`、`quadratic.emel` |
| どの変数から消すか決める | `emath` の `sparse` の `ordering.emel` |
| 誰が誰に情報を渡すかを決める | `emath` の `sparse` の `structure.emel` |
| 消して、逆の順に戻る | `emath` の `sparse` の `elimination.emel` |
| 動かして、小さくならなければ歩幅を縮める | `optimizer.emel` |

角度があると、式は今の値の近くでだけ正しくなります。そのため、動かしたあとに 1 からやり直し、合計が減らなくなるまで繰り返します。

消す順番で、手間が変わります。変数を消すと、その相手どうしが新しくつながるからです。相手の少ない変数から消すと、増えるつながりが少なく済みます。

## 試す

まだ版を出していないので、使うリポジトリを隣に clone します。

```sh
git clone https://github.com/Nyanziba/x emela-x
git clone https://github.com/Nyanziba/emath
git clone https://github.com/Nyanziba/emela-factor-graph
cd emela-factor-graph
emela pome install
emela test
```
