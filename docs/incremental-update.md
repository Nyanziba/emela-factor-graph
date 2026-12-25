# 因子を足したときに起きること

元のコード：`src/incremental.emel` の `update`、`relinearized`、`is_moving`、`settled`、`src/guarded.emel` の `SETTLING`、`update`、`with_candidate`

`Incremental.update` と `Guarded.update` が、1 回の呼び出しの中で、何をどの順で更新するかを説明します。

使い方は README の「[走りながら解く](../README.md#走りながら解く)」、この作りにした理由は SPEC の [3.9](../SPEC.md#39-増えた分だけ解き直す) と [3.10](../SPEC.md#310-走りながら間違った測定を捨てる) にあります。「線形化した点」「変化 `d`」「2 次式」「疑う因子」の意味も、SPEC と同じです。

コードを読んでいて見落としやすいのは、次の 2 つです。

- 足した因子のせいで変数が大きく動いても、その `Incremental.update` の中では線形化し直しません。動いた変数に印を付けて終わり、次の `update` のはじめに線形化し直します。
- `Guarded.update` は、印が残っている間、この「次の `update`」を自分で呼びます。信じる因子を足したあとと、疑う因子を 1 本入れるたびに、3 回までです。

## 1 回の `update` の順番

<details><summary>元のコード</summary>

- `src/incremental.emel`：`Incremental`、`ROUNDING`、`update`、`reach`、`is_moving`、`changes_of`、`with_variables`、`number`、`relinearized`、`with_factors`、`element_at`
- `src/variables.emel`：`items_moved_at`

</details>

```mermaid
flowchart TD
  vars["<b>with_variables</b><br>新しい変数を、<br>d = 0 で加える"]
  vars --> marked{"前回の印が<br>ある？"}
  marked -- ある --> relin["<b>relinearized</b><br>印の変数の<br>線形化した点を<br>d だけ動かし、<br>d を 0 に戻す。<br>つながる因子の<br>2 次式を作り直す"]
  marked -- ない --> add["<b>with_factors</b><br>新しい因子の<br>2 次式を作って<br>加える"]
  relin --> add
  add --> solve["<b>Growing.solve</b><br>連立方程式を<br>解き、d を<br>新しくする"]
  solve --> mark["d が大きい<br>変数に、新しい<br>印を付ける"]
  mark --> out(["グラフを返す"])
  out -. "次の update" .-> vars

  classDef key fill:#fff0d6,stroke:#c77700,color:#222
  class relin,mark key
```

- 印は、`Incremental` の `far` にある変数の番号です。`d` の成分のどれか 1 つでも、大きさが `relinearize` を超えると付きます。`relinearize` を 0 にしても、1e-9 までは超えたと見なしません。
- `is_moving` は、印が 1 つでも残っているかを返します。
- 印の変数を動かしてから新しい因子を加えるので、新しい因子の 2 次式は、動かしたあとの点で作られます。
- 作り直す因子が印の無い変数にもつながっているとき、そちらの線形化した点は動かしません。
- `Growing.solve` は `emath` の `sparse` にあります。`d` をすべて求め直すとは限りません。

`Open` で失敗する所は 3 つあります。どこで失敗しても、渡したグラフは変わりません。

| 失敗する所 | 理由 | `Open` が名指す変数 |
|---|---|---|
| `relinearized` | 動かしたあとの点で、前からある因子のズレの合計が有限の数でない | その因子の先頭の変数 |
| `with_factors` | 新しい因子のズレの合計が有限の数でない | その因子の先頭の変数 |
| `Growing.solve` | 変数が決まらない。因子が足りないときのほか、[計算の限り](../SPEC.md#39-増えた分だけ解き直す)を超えたときなど | 決まらないと分かった変数の 1 つ |

次の 3 つは、`Open` ではなく `panic` になります。`grow` で変数を減らしたとき、1 つの因子に同じ変数が 2 回あるとき、因子の `Key` がグラフの変数と合わないときです。

## いつ線形化し直すか

元のコード：`src/incremental.emel` の `update`、`relinearized`、`with_factors`、`element_at`、`with_limits`、`largest`、`reach`、`is_moving`、`settled`、`increase`、`marginal`、`increase_at`、`src/guarded.emel` の `answer`、`reviewed`、`retried`、`with_candidate`

グラフの 2 次式が作られるのは、次のときだけです。

| きっかけ | 作る 2 次式 | 作る時 |
|---|---|---|
| 因子を渡した | その因子 | その `update` の中 |
| 解いたら、変数に印が付いた | 印の変数につながる因子すべて | 次の `update` のはじめ |
| `with_limits` で `relinearize` を変えた | 新しいしきい値で印を付け直し、その変数につながる因子すべて | 次の `update` のはじめ |
| `Guarded.reviewed` が、決め直した答えを採った | 使う因子すべて | `reviewed` の中。`Gnc` の答えを線形化した点にして、グラフを 1 から作る |
| `Guarded.reviewed` が、捨てた因子を入れ直した | その因子 | `reviewed` の中 |

2 行目と 3 行目は、何も足さない `update`（`Incremental.update(graph, |s| s, [])`）でも起きます。`settled` は、印が無くなるか、渡した回数になるまで、これを繰り返します。

`increase` と `marginal` は、グラフを変えません。`increase` は、調べる因子の 2 次式をグラフの線形化した点で作り、答えを出したら捨てます。

## 動かして確かめる

元のコード：`Pome.toml`、`src/incremental.emel` の `DEFAULT_LIMITS`、`empty`、`update`、`relinearized`、`estimate_of`、`is_moving`、`src/variables.emel` の `Key`、`of_kind`、`added`、`at`、`items_moved_at`、`src/planar.emel` の `prior`、`between`、`src/optimizer.emel` の `Open`

1 m ずつ 2 歩進んだあとに、曲がっていたと教える因子を足します。姿勢 2 の向き（ラジアン）を、線形化した点と推定で並べて表示します。`estimate_of` は、挙げなかった変数を線形化した点のまま返すので、空の並びを渡すと線形化した点が見えます。

```emela
import FactorGraph.Incremental
import FactorGraph.Incremental.{DEFAULT_LIMITS, Incremental}
import FactorGraph.Optimizer.{Open}
import FactorGraph.Planar
import FactorGraph.Variables
import FactorGraph.Variables.{Key, Variables}
import Lie.Se2
import Lie.Se2.{Se2}
import Linalg.Mat3
import Std.Console.{Console, SystemConsole}

fn pose(i: Int) -> Key {
  Key(kind: 0, index: i, dimension: 3)
}

fn show(what: String, graph: Incremental[Variables[Se2[Float]]]) -> () uses { Console } {
  console <- Console
  point = Incremental.estimate_of(graph, []).at(pose(2)).angle()
  now = Incremental.estimate_of(graph, [pose(2)]).at(pose(2)).angle()
  console.print_line("#{what}: #{point} → #{now} is_moving=#{Incremental.is_moving(graph)}")
}

fn drive() -> () fails Open uses { Console } {
  info = Mat3.identity()
  one = Se2.from_xy_angle(1.0, 0.0, 0.0)
  between = |i: Int, j: Int, z: Se2[Float]| Planar.between(|s| s, pose(i), pose(j), z, info)

  start = |poses| Variables.added(poses, [Se2.identity(), one, one.compose(one)])
  origin = Planar.prior(|s| s, pose(0), Se2.identity(), info.scale(10000.0))
  empty = Incremental.empty(Variables.of_kind(0, []), DEFAULT_LIMITS)
  graph = Incremental.update(empty, start, [origin, between(0, 1, one), between(1, 2, one)])
  show("まっすぐ 2 歩", graph)

  # 姿勢 0 から直接測ると、左へ曲がっていた
  bent = between(0, 2, Se2.from_xy_angle(1.7, 0.6, 0.6))
  graph1 = Incremental.update(graph, |poses| poses, [bent])
  show("ループを足す", graph1)

  guess = Incremental.estimate_of(graph1, [pose(2)]).at(pose(2)).compose(one)
  graph2 = Incremental.update(graph1, |poses| Variables.added(poses, [guess]), [between(2, 3, one)])
  show("次の 1 歩", graph2)
}

fn main() {
  with SystemConsole {
    drive() escape { Open(key:) -> panic("#{key} が決まらない") }
  }
}
```

```text
まっすぐ 2 歩: 0.0 → 0.0 is_moving=False
ループを足す: 0.0 → 0.4428708418534071 is_moving=True
次の 1 歩: 0.4428708418534071 → 0.44133239513108036 is_moving=False
```

ループを足した `update` は、推定を動かしても、線形化した点は動かしていません。次の `update` が、線形化した点を前の推定まで動かし、2 次式を作り直して解いたので、姿勢 2 の推定がもう一度変わりました。

手元で動かすときは、[README の「試す」](../README.md#試す)で clone したフォルダの隣に、新しいフォルダを作ります。上のコードを `src/main.emel` に置き、このリポジトリの `Pome.toml` を写して次のように変え、`emela pome install` と `emela run` を実行します。

- `name` を好きな名前（`example.com/you/try` など）にし、`module` の行を消す
- `[dependencies]` に `"github.com/Nyanziba/emela-factor-graph" = "v0.1.0"` を足す。版はまだ出ていないので、番号は形だけ
- `[replace]` に `"github.com/Nyanziba/emela-factor-graph" = { path = "../emela-factor-graph" }` を足す

## `Guarded.update` が足すもの

<details><summary>元のコード</summary>

- `src/guarded.emel`：`COMPARED`、`SETTLING`、`update`、`graph`、`needs_review`、`admitted`、`with_candidate`、`without`、`supporter`
- `src/incremental.emel`：`update`、`is_moving`、`settled`、`increase`

</details>

```mermaid
flowchart TD
  trusted["信じる因子を<br>まとめて足す"] --> calm["落ち着かせる<br>（3 回まで）"]
  calm --> more{"調べていない<br>疑う因子が<br>ある？"}
  more -- ない --> done(["返す"])
  more -- "1 本取る" --> ask["<b>increase</b> を<br>求める（グラフは<br>変えない）"]
  ask --> fits{"limit 以下？"}
  fits -- はい --> join["その 1 本を<br>足し、<br>落ち着かせる<br>（3 回まで）"]
  join -- 足せた --> more
  join -- Open --> out["弾く"]
  fits -- いいえ --> out
  out --> pair{"直前に弾いた<br>3 本に、合う<br>ものがある？"}
  pair -- ある --> sign["合図を 1 つ<br>数える"]
  sign --> more
  pair -- ない --> more

  classDef solve fill:#dcefff,stroke:#1f6fb2,color:#222
  class trusted,calm,join solve
```

青い箱だけが、グラフを更新します。「足す」は `Incremental.update`、「落ち着かせる」は `Incremental.settled` です。

- `Incremental.update` を呼ぶ回数は、信じる因子のために 1〜4 回、`increase` が `limit` 以下だった疑う因子 1 本ごとに 1〜4 回です。`limit` を超えた因子のためには、1 回も呼びません。
- 疑う因子は、渡した順に 1 本ずつ、前の 1 本を入れ終わったグラフで調べます。食い違う 2 本では、先に入ったほうが残り、あとの 1 本が弾かれます。
- 信じる因子で `Open` になると、`Guarded.update` 全体が失敗します。疑う因子で `Open` になったときは、その 1 本を弾いて続けます。
- 3 回で落ち着かなくても、失敗にはせず、そのまま先へ進みます。返ってきたグラフが落ち着いているかは、`Incremental.is_moving(Guarded.graph(map))` で分かります。

合図が見直しに要る数だけたまると、`needs_review` が真になります。弾いた因子どうしが「合う」の決め方と、`reviewed` が何をするかは、SPEC の 3.10 の「食い違ったら見直す」にあります。

## 間違えやすいところ

元のコード：`src/incremental.emel` の `update`、`with_variables`、`relinearized`、`element_at`、`settled`、`estimate_of`、`covariance`、`increase`、`increase_at`、`is_moving`

- **大きく動いた直後の答えは、まだ途中。** `is_moving` が真のうちは、`covariance` と `increase` も当てになりません。すぐに使うなら、先に `settled` を呼びます。走りながらなら、次の `update` が続きを進めます。
- **`update` の `grow` に渡るのは、推定ではなく線形化した点。** 新しい変数の最初の値は、上の例のように `estimate_of` から作ります。前からある変数は変えません。変えると、前に作った 2 次式と合わなくなり、推定がずれることがあります。
- **`update` が成功しても、次の `update` が必ず失敗するグラフがある。** たとえば、印の変数を動かした先で、前からある因子のズレの合計が有限の数でなくなる場合です。何も足さなくても `Open` になります。変数を大きく動かした因子を足す前のグラフに戻り、それを足さずに進みます。
