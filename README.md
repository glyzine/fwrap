# fwrap

**mawarikomi互換の回り込みパッケージ（LuaLaTeX対応）**

`fwrap` は、pLaTeX 用パッケージ [emathMw](https://okumuralab.org/~okumura/texfaq/qa/54670.html) の `mawarikomi` 環境と互換性のある、LuaLaTeX 向けテキスト回り込みパッケージです。

## 特徴

- **mawarikomi と同一書式** — `mawarikomi` → `fwrap` の文字列置換だけで移行可能
- **図の高さを超えたら全幅に自動復帰** — `\parshape` ベースの真の回り込み
- **list 環境対応** — `enumerate`, `itemize` やカスタム list 環境を内部で使用可能
- **2段組（`\twocolumn`）対応**
- **左右配置** — デフォルト右配置、`[l]` オプションで左配置

## 動作原理

emathMw.sty と同じ方式を採用しています：

1. `\vadjust` + `\smash` で図をテキスト領域の横にオーバーレイ配置
2. `\parshape` で図の高さ分だけテキスト幅を狭くする
3. `\par`・`\list`・`\item` を再定義し、段落や list 切替時に `\parshape` を残り行数で再計算
4. `\end{fwrap}` で図幅をリセットし、全幅に復帰

## 動作要件

- LuaLaTeX（TeX Live 2020 以降推奨）
- `ltjsarticle` / `ltjsbook` 等の LuaTeX-ja 対応ドキュメントクラス

## インストール

### 方法 1: プロジェクトに直接配置

`fwrap.sty` を `.tex` ファイルと同じディレクトリにコピーする。

### 方法 2: TeX Live ローカルツリーに配置（全プロジェクトで使用可能）

```bash
# ディレクトリ作成
mkdir -p /usr/local/texlive/texmf-local/tex/latex/fwrap
# Windows の場合:
# mkdir c:\texlive\texmf-local\tex\latex\fwrap

# ファイルをコピー
cp fwrap.sty /usr/local/texlive/texmf-local/tex/latex/fwrap/

# データベース更新
mktexlsr
```

確認:

```bash
kpsewhich fwrap.sty
```

## 使い方

### 基本（右配置）

```latex
\usepackage{fwrap}

\begin{fwrap}(0mm,0mm){45mm}{\includegraphics[width=45mm]{figure.pdf}}
ここにテキストを記述します。図の横では幅が狭くなり、
図の高さを超えると自動的に全幅に戻ります。
\begin{enumerate}
  \item list 環境もそのまま使えます。
  \item 回り込みが正しく維持されます。
\end{enumerate}
\end{fwrap}
```

### 左配置

```latex
\begin{fwrap}[l](0mm,0mm){45mm}{\includegraphics[width=45mm]{figure.pdf}}
図が左側に配置され、テキストは右側に回り込みます。
\end{fwrap}
```

### 余白省略

```latex
\begin{fwrap}{45mm}{\includegraphics[width=45mm]{figure.pdf}}
(上余白, 横余白) を省略した場合、デフォルト値が適用されます。
\end{fwrap}
```

### 引数の説明

```
\begin{fwrap}[配置](上余白,横余白){図の幅}{画像コマンド}
```

| 引数 | 必須 | 説明 |
|------|------|------|
| `[配置]` | 省略可 | `r`（右、デフォルト）または `l`（左） |
| `(上余白,横余白)` | 省略可 | 図の位置微調整。省略時は `(0pt,0pt)` |
| `{図の幅}` | 必須 | 図の横幅（例: `45mm`） |
| `{画像コマンド}` | 必須 | `\includegraphics` 等 |

## emathMw (mawarikomi) からの移行

### プリアンブル

```latex
% 変更前
\usepackage{emathMw}
\usepackage{emath}

% 変更後
\usepackage{fwrap}
```

### 本文

`mawarikomi` → `fwrap` に文字列置換するだけです:

```latex
% 変更前
\begin{mawarikomi}(0mm,0mm){45mm}{\includegraphics[width=45mm]{fig.eps}}
  テキスト...
\end{mawarikomi}

% 変更後
\begin{fwrap}(0mm,0mm){45mm}{\includegraphics[width=45mm]{fig.pdf}}
  テキスト...
\end{fwrap}
```

> **注意**: LuaLaTeX は EPS を直接扱えないため、画像は PDF に変換してください。
> `epstopdf` コマンドで一括変換できます: `for %f in (*.eps) do epstopdf "%f"`

## サンプル

`examples/` ディレクトリにサンプルファイルがあります（画像ファイル不要で動作します）。

```bash
cd examples
lualatex example.tex
```

## ライセンス

[LaTeX Project Public License v1.3c](LICENSE)

## 作者

glyzine ([@glyzine](https://github.com/glyzine))
