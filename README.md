# cp-haskell

競技プログラミング（主に AtCoder）向けの Haskell ライブラリです。

- **GHC / 言語エディション**: GHC 9.8.4 系 / `GHC2021`
- **ビルドツール**: Stack（`resolver: lts-23.28`, `system-ghc: true`）
- **ライセンス**: BSD-3-Clause

提出時は `Main.hs` からインポートしている `Lib.*` モジュールを単一ファイルへバンドルして使用することを前提としています。

## 収録モジュール一覧

### 入出力・デバッグ

| モジュール | 概要 | 主な関数・型 |
| --- | --- | --- |
| `Lib.IO` | ByteString ベースの基本入出力・Yes/No 出力 | `getInt`, `getInts`, `getIntegers`, `getTuple`, `getEdges`, `printList`, `printTuple`, `yn`, `printYn` |
| `Lib.IOArray` | `Array` / `UArray` / `VU.Vector` / グリッドの高速入出力 | `getArrLn`, `getIntArrLn`, `getIntegerArrLn`, `printArrInLines`, `printArrInSpc`, `getVecULn`, `printVecInLines`, `printVecInSpc`, `getIntGrid`, `getCharGrid`, `printIntGrid`, `printCharGrid` |
| `Lib.Debug` | デバッグ出力（`-DATCODER` 定義時は無効化） | `dbg` |

### グラフ・探索

| モジュール | 概要 | 主な関数・型 |
| --- | --- | --- |
| `Lib.BFS` | 幅優先探索（リストキュー版 / In-place 版 / `Buffer` 版） | `bfs`, `bfsInplace`, `bfsWithBuffer` |
| `Lib.Dijkstra` | `Data.Set` を用いたダイクストラ法と経路復元 | `dijkstra`, `dijkstraWithPrev`, `reconstructPath` |
| `Lib.BinarySearch` | 二分探索（めぐる式）および配列の境界探索 | `bisect`, `bisect2`, `bisectM`, `boundGE`, `boundGT`, `boundLT`, `boundLE`, `lookupGE`, `lookupGT`, `lookupLT`, `lookupLE` |
| `Lib.Shakutori` | しゃくとり法（尺取り法） | `shakutori` |

### データ構造

| モジュール | 概要 | 主な関数・型 |
| --- | --- | --- |
| `Lib.UnionFind` | `IO` ベースの Union-Find（経路圧縮・サイズ統合・辺数・連結成分数） | `UnionFind`, `newUF`, `rootUF`, `unite`, `getCountUF`, `isConnectedUF`, `getSizeUF` |
| `Lib.FenwickTree` | `ST` ベースの Fenwick Tree（BIT、0-indexed） | `FenwickTree`, `newFenwickTree`, `addFT`, `sumFT` |
| `Lib.Buffer` | `MVector` ベースの高速な固定長 Queue / Deque | `Buffer`, `newBufferAsQueue`, `newBufferAsDeque`, `popFrontBuf`, `pushFrontBuf`, `pushBackBuf` |
| `Lib.Seq` | `Data.Sequence.Seq` 向けの Queue / Deque 操作ヘルパー | `pushFrontSeq`, `pushBackSeq`, `viewFrontSeq`, `viewBackSeq`, `popFrontSeq`, `popBackSeq`, `headSeq`, `lastSeq` |

### 数学・mod 演算

| モジュール | 概要 | 主な関数・型 |
| --- | --- | --- |
| `Lib.ModInt` | `mod 998244353` の自動剰余演算型（`Num` / `Fractional`） | `ModInt`, `modVal`, `invMod`, `powMod` |
| `Lib.Combination` | 階乗・逆元テーブルによる二項係数計算・組み合わせ列挙 | `CombiTable`, `newCombiTable`, `nCr`, `combinations`, `comb2` |
| `Lib.Number` | エラトステネスの篩（奇数のみ最適化）・基数変換・切り上げ除算 | `primes`, `sieveUA`, `digitsInBase`, `fromDigitsInBase`, `divCeil` |

### DP・グリッド・ユーティリティ

| モジュール | 概要 | 主な関数・型 |
| --- | --- | --- |
| `Lib.DP` | `accum` / `accumArray` による畳み込み DP ヘルパー | `accumDP`, `accumArrayDP` |
| `Lib.Grid` | グリッド回転・巡回シフト・二次元累積和・可変配列更新 | `modifyArray`, `rotateGrid`, `shiftGrid`, `prefixSumGridArray`, `rectRangeSum` |
| `Lib.List` | `Foldable` 向け要素カウント | `countBy` |
| `Lib.Tuple` | 2 タプル `(a, a)` に対する `Num` インスタンス（孤立インスタンス） | `instance Num a => Num (a, a)` |

## 各モジュールの補足・注意点

- **`Lib.Debug`**: `{-# LANGUAGE CPP #-}` と `#ifndef ATCODER` により、ローカル実行時のみ `Debug.Trace.traceShow` で標準エラー出力へ出力し、AtCoder（`-DATCODER`）では `const ()` に置き換わります。
- **`Lib.ModInt`**: 現在の法は `modVal = 998244353` で固定されています。別の素数法（例: `1000000007`）を使う場合は `modVal` を変更してください。逆元計算はフェルマーの小定理に基づくため、`modVal` が素数である前提です。
- **`Lib.Combination`**: `newCombiTable n` で `0! .. n!` とその逆元を $O(n)$ で構築し、`nCr table n r` を $O(1)$ で計算します（内部で `Lib.ModInt.modVal` を使用）。
- **`Lib.BFS`**:
  - `bfs`: $O(V + E)$。一般的なグラフ・グリッド向け。
  - `bfsInplace`: 外部で確保した `visited` / `dist` 配列を再利用するため、複数回呼び出し時に高速です。
  - `bfsWithBuffer`: `Lib.Buffer` をキューに使う高速版（`VUM.Unbox v` が必要）。
- **`Lib.Dijkstra`**: 未到達頂点の初期値は `maxBound :: Int` です。重みの合計がオーバーフローしないように注意してください。`reconstructPath` は到達可能な頂点に対して使用します。
- **`Lib.BinarySearch`**: `bisect (ng, ok) f` は左が `False` / 右が `True`、`bisect2 (ok, ng) f` は左が `True` / 右が `False` の境界を返します。`bound*` / `lookup*` はソート済み配列に対して `Maybe` で結果を返します。
- **`Lib.FenwickTree`**: 外部インターフェースは 0-indexed、`sumFT ft l r` は半開区間 `[l, r)` の和を $O(\log n)$ で返します。
- **`Lib.Grid`**: `Data.Array.ST` と名前が重複する `modifyArray` を定義しているため、単一ファイルへバンドルする際は `import Data.Array.ST hiding (modifyArray)` を使用してください。`prefixSumGridArray` は元配列の境界 `((lh, lw), (uh, uw))` を `((lh, lw), (uh + 1, uw + 1))` に拡張して返します。
- **`Lib.DP`**: 遷移ごとに `Lib.Debug.dbg` で DP 状態を出力します（`-DATCODER` で無効化されますが、サイズが大きい場合は注意）。
- **`Lib.Buffer`**: `Buffer` は固定長です。`newBufferAsQueue n` は最大 `n` 回の `pushBackBuf`、`newBufferAsDeque n` は前後各 `n` 回までの push に対応します。

## ビルド・利用方法

### ライブラリ単体のビルド

```bash
stack build
```

### 競技プログラミングでの利用

GHC の `-i` オプションで `src` を指定してコンパイルします。

```bash
stack --stack-yaml /path/to/cp-haskell/stack.yaml ghc -- -O2 -i/path/to/cp-haskell/src -o Main Main.hs
```

AtCoder など単一ファイルのみ提出できる環境では、`Main.hs` からインポートした `Lib.*` モジュールを展開（バンドル）して提出します。

提出コードの先頭には、本リポジトリの URL をコメントとして記載しています。

```haskell
-- https://github.com/suupia/cp-haskell
```

## クレジット・参考

- `Lib.Buffer`: [cojna/iota](https://github.com/cojna/iota/blob/master/src/Data/Buffer.hs) を参考に作成
- `Lib.Shakutori`: 4tsuzuru 氏の Zenn 記事「[Haskellでしゃくとり法を攻略する](https://zenn.dev/osushi0x/articles/e5bd9fe60abee4)」のコードを利用

## ライセンス

[BSD-3-Clause](LICENSE)
