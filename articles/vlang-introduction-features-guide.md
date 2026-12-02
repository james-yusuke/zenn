---
title: "V言語とは？短いコードでわかる7つの魅力と始め方"
emoji: "🦕"
type: "tech"
topics: ["vlang", "プログラミング", "入門"]
published: true
published_at: "2026-12-03 01:04"
---

V言語（V / Vlang）は、簡潔な構文を持つ、静的型付け・コンパイル方式のプログラミング言語です。通常のビルドではCコードを生成し、Cコンパイラを通して実行ファイルを作ります。[^overview]

Vの面白さは、短いコードの中に「変更してよい値」「処理の失敗」「状態の違い」を表せることです。配列をさっと加工するところから、型を使った状態管理、コンパイル時のリフレクションまで、少しずつ触っていく楽しさがあります。

この記事では、V言語の特徴を**7つのポイントに分け、短いコードで**紹介します。何が作れるのか、どうインストールするのかに加えて、nativeコンパイルの仕組みと、公式ロードマップで示されている今後の方向もまとめました。

新しいプログラミング言語を試したい方や、「V言語という名前は見たけれど、何が面白いの？」という方に読んでもらえたらうれしいです。

:::message
情報の確認日：2026年12月3日。Vは1.0に向けて開発が続いている言語です。この記事は確認時点の公式ドキュメントとソースコードを参照しています。サンプルの検証環境は記事末尾に記載しています。
:::

## V言語とは？まず知っておきたい特徴

最初に、V言語の全体像を整理します。

| 項目 | V言語の特徴 |
| --- | --- |
| 型 | 静的型付け。変数の型は多くの場面で推論される |
| 実行方法 | コンパイルして実行。通常はCバックエンドを使う |
| 変数 | デフォルトで不変。変更する変数には `mut` を付ける |
| 欠損と失敗 | Option型 `?T` とResult型 `!T` で表す |
| 開発ツール | 実行、整形、テストなどを `v` コマンドから使える |
| ソースコード | オープンソース。コンパイラや標準ライブラリも公開されている |

それぞれの仕組みは、以下のコードで見ていきます。[^overview][^variables][^result][^tools][^testing]

静的型付けは、実行前のコンパイル時に、型の食い違いなどを確認できる仕組みです。Vでは型を毎回書かなくても、コンパイラが型を把握しています。

## V言語の面白いポイント7選

ここからのサンプルは独立したプログラムです。試すときはコードブロックのファイル名で保存し、たとえば `v run first.v` のように実行します。インストール方法は後半にまとめています。

複数の `fn main()` を同じプロジェクトにまとめないよう、サンプルごとにフォルダーを分けると試しやすくなります。

### 1. 短く書けて、変更する変数がわかりやすい

まずは、作業にかかる時間の一覧を扱ってみます。

```v:first.v
fn main() {
	language := 'V'
	minutes := [5, 25, 10, 45]

	labels := minutes.filter(it <= 15).map('${it}分')

	mut total := 0
	for value in minutes {
		total += value
	}

	println(language)
	println(labels)
	println('合計: ${total}分')
}
```

実行結果：

```text
V
['5分', '10分']
合計: 85分
```

この短いコードに、いくつかの特徴が出ています。

- `:=` は変数の宣言と初期化。右辺から型が推論されます。
- `filter` は条件に合う要素を選び、`map` は各要素を変換します。
- `it` は、その時点で処理している配列の要素です。
- `mut` が付いた `total` だけは、あとから値を変更できます。[^variables][^arrays]

`minutes` は整数の配列、`labels` は文字列の配列です。「15分以内の作業を選び、表示用の文字列にする」という流れを、そのまま読めます。

そして、`language` に別の値を再代入しようとすると、`mut` を付けていないためコンパイルエラーになります。

**「どの変数が途中で変わるのか」が、宣言の時点で見える。** コードを読むときにも役立つ、小さくてうれしい特徴です。

### 2. 「値がない」と「失敗した」を分けて書ける

ユーザーが見つからない場合と、ファイルを読み込めなかった場合では、扱いたい意味が違います。

Vには、その違いを表す2つの型があります。[^result]

| 書き方 | 意味 | 例 |
| --- | --- | --- |
| `?T` | 型 `T` の値がある、または `none` | 検索しても対象が見つからない |
| `!T` | 型 `T` の値がある、またはエラー | 読み込みや計算に失敗した |

まずはOption型です。

```v:option.v
fn find_title(id int) ?string {
	if id == 1 {
		return 'はじめてのV'
	}
	return none
}

fn main() {
	title := find_title(99) or { '未設定' }
	println(title)
}
```

実行結果：

```text
未設定
```

`?string` は「文字列があるかもしれない」という戻り値です。`or { '未設定' }` で、値がない場合の代わりを指定しています。

次は、失敗した理由を伝えるResult型です。

```v:result.v
fn divide(a int, b int) !int {
	if b == 0 {
		return error('0では割れません')
	}
	return a / b
}

fn main() {
	value := divide(10, 0) or {
		eprintln(err.msg())
		return
	}
	println(value)
}
```

この例では、標準エラー出力に `0では割れません` と表示して処理を終えます。

`!int` が、成功時の整数と失敗時のエラーを表します。Resultの `or` ブロックでは、`err` から失敗の内容を取得できます。[^result]

呼び出す側で、**「代わりの値を使う」「エラーを表示して終わる」などの判断が見える**のがよいところです。型を眺めるだけでも、その関数がどういう失敗を想定しているのかを考えやすくなります。

### 3. 画面や処理の状態を、型で整理できる

アプリを作ると、次のような状態を扱うことがあります。

- 読み込み中
- 読み込み成功。タイトルを表示できる
- 読み込み失敗。理由を表示したい

Vの**sum type（直和型）**を使うと、「このうちどれか1つ」という値を表現できます。[^sumtype]

```v:state.v
struct Loading {}

struct Loaded {
	title string
}

struct Failed {
	message string
}

type ScreenState = Failed | Loaded | Loading

fn describe(state ScreenState) string {
	return match state {
		Loading { '読み込み中...' }
		Loaded { '読込完了: ${state.title}' }
		Failed { 'エラー: ${state.message}' }
	}
}

fn main() {
	state := ScreenState(Loaded{ title: 'はじめてのV' })
	println(describe(state))
}
```

実行結果：

```text
読込完了: はじめてのV
```

`ScreenState` は、`Loading`・`Loaded`・`Failed` のいずれかです。

`match` で分岐すると、各分岐の中では対応する型のフィールドを使えます。成功時には `title`、失敗時には `message` を読む、という形です。

この例のように `else` を書かず全候補を列挙すると、型の候補を増やしたときに、対応していない分岐をコンパイラに見つけてもらえます。[^sumtype]

`is_loading`、`has_error`、`title` を別々に更新する設計と比べると、「今どの状態なのか」をまとまった形で扱いやすくなります。画面の状態だけでなく、コマンドの種類や解析結果を表すときにも応用できそうです。

### 4. JSONを構造体に読み込める

APIのレスポンスや設定ファイルを扱うとき、JSONはよく登場します。

確認時点のV公式ドキュメントでは、標準ライブラリの `json2` を使った方法が案内されています。[^json]

```v:book.v
import json2

struct Book {
	title string @[required]
	pages int
}

fn main() {
	data := '{"title":"V入門","pages":128}'

	book := json2.decode[Book](data) or {
		eprintln(err.msg())
		return
	}

	println('${book.title}: ${book.pages}ページ')
	println(json2.encode(book))
}
```

実行結果：

```text
V入門: 128ページ
{"title":"V入門","pages":128}
```

`json2.decode[Book](data)` で、JSONの文字列を `Book` という構造体に読み込みます。読み込んだあとには、`book.title` や `book.pages` としてアクセスできます。

`[Book]` は、ジェネリクスの型引数です。「今回は `Book` 型として読み込みたい」と指定しています。逆に、`json2.encode(book)` でJSONの文字列に戻せます。[^json]

この例の `@[required]` は、JSONに `title` が必要だという指定です。必須指定のないフィールドが欠けた場合は、構造体で定義されたデフォルト値が使われます。この例の `pages` は初期値を指定していないため `0` になります。ページ数として妥当かどうかは、用途に合わせて確認します。[^json]

**データの形を構造体として書き、その形で読み書きできる。** 小さなツールでも、扱うデータが増えてきたときに便利です。

:::message
古いVの記事では `import json` や `json.decode(Book, data)` が登場します。この記事で参照した版では、旧 `json` モジュールから `json2` への移行が案内されています。手元のVの版と、参考にする記事の版を合わせてください。[^json-migration]
:::

### 5. コンパイル時に、型の情報を使ってコードを展開できる

ここは、Vを触っていて特に面白いと感じるポイントです。

構造体のフィールド名を列挙するコードを見てみます。

```v:fields.v
struct Task {
	title   string
	minutes int
}

fn main() {
	$for field in Task.fields {
		println(field.name)
	}
}
```

実行結果：

```text
title
minutes
```

`$for` と `Task.fields` によって、構造体が持つフィールドの情報を使えます。これは**コンパイル時リフレクション**の一例です。[^reflection]

ここでコンパイル時に行われるのは、フィールド情報に応じたコードの展開です。`println` による表示そのものは、できあがったプログラムを実行したときに行われます。

「型について知っているコンパイラに、繰り返しのコードを書いてもらう」と考えるとイメージしやすいかもしれません。ジェネリックな型 `T` の `T.fields` にも使えるため、複数の構造体に共通する処理を作る土台になります。[^reflection]

先ほどの `json2` も、公式ドキュメントによるとコンパイル時リフレクションを利用しています。単独の面白い文法で終わらず、実際のライブラリにつながっているところも魅力です。[^json]

### 6. 普通の関数を、別のスレッドで動かせる

Vでは、関数呼び出しに `spawn` を付けると、別のOSスレッドで実行できます。戻ってきたハンドルの `wait()` で完了を待ち、戻り値を受け取れます。[^concurrency]

```v:concurrency.v
fn square(n int) int {
	return n * n
}

fn main() {
	first := spawn square(12)
	second := spawn square(15)

	a := first.wait()
	b := second.wait()

	println('${a}, ${b}')
}
```

実行結果：

```text
144, 225
```

`square` 自体は普通の関数です。「この呼び出しは別スレッドで動かしたい」という意図を、呼び出す場所に書けます。

この例は構文を知るためのもので、二乗のような小さい計算が速くなるという意味ではありません。実際の効果は処理の重さやスレッド作成のコストによって変わります。

スレッド間で値を受け渡すためのチャネルもあります。並行処理を詳しく学びたくなったときに、次に進める仕組みが用意されています。[^concurrency]

### 7. 実行・整形・テスト・C出力を、同じコマンドから試せる

言語そのものと同じくらい、毎日の使い勝手を左右するのが開発ツールです。

Vでは、次の操作を `v` コマンドから行えます。[^tools][^testing][^debugging]

| やりたいこと | コマンド |
| --- | --- |
| コンパイルして実行する | `v run hello.v` |
| コードを整形して保存する | `v fmt -w hello.v` |
| テストファイルを実行する | `v double_test.v` |
| フォルダー内のテストを実行する | `v test .` |
| 最適化を有効にしてビルドする | `v -prod hello.v` |
| Cコードを出力する | `v -o hello.c hello.v` |

テストは、たとえば次のように書けます。これだけを新しいフォルダーに保存してください。

```v:double_test.v
fn double(n int) int {
	return n * 2
}

fn test_double() {
	assert double(0) == 0
	assert double(21) == 42
}
```

```bash
v test .
```

`_test.v` で終わるファイルに `test_` から始まる関数を書く、という形です。小さな関数なら、動作を確認するところまで一緒に始められます。[^testing]

また、`v -o hello.c hello.v` で生成されたCを読めるのも面白いところです。「このVのコードは、どんなコードに変換されるのだろう？」という興味から、コンパイラの動きに近づけます。[^debugging]

`-prod` は最適化を有効にするビルド指定です。対象環境で使えるClang・GCC・MSVCなどのCコンパイラが必要で、通常のビルドに使われるTCCはこの最適化ビルドに対応しません。[^performance][^compiler]

通常のプログラム内の `assert` はこのモードで省かれるため、外部入力の検証には通常の条件分岐とエラー処理を使います。テストファイル内の `assert` は別扱いです。[^testing]

## V言語で何が作れる？

ここまでの構文を使って、どんなものを作れるのでしょうか。

標準ライブラリや公式リポジトリを見ると、次のような入口があります。

| 作りたいもの | 調べる入口 | 最初に試す題材 |
| --- | --- | --- |
| CLI・ファイル操作ツール | [`os`](https://modules.vlang.io/os.html)、[`cli`](https://modules.vlang.io/cli.html) | ファイル名や件数を一覧にする |
| APIを利用するツール | [`net.http`](https://modules.vlang.io/net.http.html)、[`json2`](https://modules.vlang.io/json2.html) | JSONのレスポンスから必要な項目を表示する |
| Webアプリ・HTTP API | [`veb`](https://modules.vlang.io/veb.html) | 1つのURLにテキストを返す |
| 2D描画・小さなゲーム | [`gg`](https://modules.vlang.io/gg.html) | ウィンドウに図形を描く |
| Cライブラリを利用するツール | [VとCの連携](https://docs.vlang.io/v-and-c.html) | 必要なC関数の小さなラッパーを書く |

それぞれ必要な依存関係や対応環境は異なります。たとえば、Cライブラリの連携では、使う関数などをV側でも宣言する必要があります。[^cinterop]

### おまけ：V言語で小さなWebサーバーを作る

Webに興味があるなら、標準ライブラリに含まれる `veb` も入口になります。以下は、ローカルで `Hello, V!` を返す例です。[^veb]

```v:web.v
import veb

pub struct Context {
	veb.Context
}

pub struct App {}

@['/'; get]
pub fn (app &App) index(mut ctx Context) veb.Result {
	return ctx.text('Hello, V!')
}

fn main() {
	mut app := &App{}

	veb.run_at[App, Context](mut app,
		host: '127.0.0.1'
		port: 8080
	) or {
		eprintln(err.msg())
		return
	}
}
```

```bash
v run web.v
```

起動したら、ブラウザで [http://127.0.0.1:8080](http://127.0.0.1:8080) を開きます。`Hello, V!` と表示されれば成功です。停止するときは、実行中のターミナルで `Ctrl+C` を押します。

`Context` はリクエストごとの情報を扱い、`App` はアプリ全体の情報を持つための型です。最初は文字列を返すだけにして、そこからルートやJSONのレスポンスを増やしていけます。[^veb]

## V言語のインストールと始め方

ここでは、公式READMEで案内されているソースコードからの導入を使います。必要なのはGitと、OSに応じたビルド環境です。[^install]

### macOS・Linux

macOSでCの開発ツールをまだ入れていない場合は、次のコマンドでCommand Line Toolsをインストールします。[^ccompiler]

```bash
xcode-select --install
```

Ubuntu・Debian系でGitやビルドツールがない場合は、次を実行します。[^install]

```bash
sudo apt update
sudo apt install git build-essential make
```

準備ができたら、Vを取得してビルドします。

```bash
git clone --depth=1 https://github.com/vlang/v
cd v
make
./v version
./v run examples/hello_world.v
```

続けて、今開いているターミナルで `v` コマンドを使えるようにします。**このコマンドは、取得したVのフォルダー内で実行してください。**

```bash
export PATH="$PWD:$PATH"
```

これは現在のターミナルだけの設定です。継続して使う場合は、VのフォルダーをシェルのPATHに追加するか、[公式READMEのsymlink手順](https://github.com/vlang/v#symlinking)を参照してください。

### Windows

Gitを用意し、PowerShellで以下を実行します。確認時点の公式READMEで使われているビルド用ファイル名は `makev.bat` です。[^install]

```powershell
git clone --depth=1 https://github.com/vlang/v
cd v
.\makev.bat
.\v.exe version
.\v.exe run examples/hello_world.v
```

今のPowerShellで `v` コマンドを使うには、Vのフォルダー内で次を実行します。

```powershell
$env:Path = "$PWD;$env:Path"
```

こちらも現在のPowerShellだけの設定です。Windows ARM64やVisual Studioを使う構成では追加の条件があるため、該当する場合は[公式のインストール手順](https://github.com/vlang/v#installing-v-from-source)を確認してください。

### 最初のプログラムを動かす

作業用の新しいフォルダーを用意し、`hello.v` を保存します。

```v:hello.v
fn main() {
	println('こんにちは、V言語！')
}
```

```bash
v run hello.v
```

`こんにちは、V言語！` と表示されれば準備完了です。

`v run` は、コンパイルしてから実行するコマンドです。実行ファイルを作りたい場合は `v hello.v`、最適化を有効にしたい場合は `v -prod hello.v` を使います。[^hello-world][^performance]

この記事のサンプルも、同じようにファイルを保存して試せます。

## V言語のnativeコンパイルとは？機械語を直接生成する経路もある

Vには、通常のCバックエンドに加えて、**V自身が機械語を生成するnative（ネイティブ）バックエンド**もあります。[^native-impl]

Cバックエンドでも、最終的にはCPU上で動く実行ファイルができます。nativeバックエンドとの違いは、Vのプログラム本体を機械語へ変換するときに、生成されたCソースを経由するかどうかです。

| 経路 | プログラム本体のコード生成 |
| --- | --- |
| 通常のCバックエンド | VからCを生成し、Cコンパイラで機械語にする |
| nativeバックエンド | Vのコンパイラ自身が、対象CPUの機械語を生成する |

コンパイラの実装に興味がある人にとっては、「同じVのコードが、別の経路で実行ファイルになる」という点も面白いところです。[^native-impl]

### Linux AMD64でnativeコンパイルを試す

先ほどの `hello.v` を、Linuxのx86-64環境でnativeコンパイルしてみます。

```bash
v -native -o hello_native hello.v
./hello_native
```

実行結果：

```text
こんにちは、V言語！
```

`-native` は、対象アーキテクチャに応じたnativeバックエンドを選びます。今回の環境ではAMD64版が選ばれ、`-b amd64` と明示することもできます。[^native-platforms]

この記事の検証では、上記のコマンドで**Linux x86-64のELF実行ファイルが生成され、実際に動くこと**を確認しました。

### どのCPU・OSに対応している？

確認したコミットのソースとテストでは、次の構成が用意されています。すべてのVの機能やライブラリが、各構成で同じように動くという意味ではありません。[^native-impl][^native-arm64-tests]

| 対象 | 指定するバックエンド | 確認できた対応 |
| --- | --- | --- |
| Linux / AMD64（x86-64） | `-b amd64` | ELF実行ファイル・オブジェクトの生成。実験的なバックエンド |
| macOS / ARM64 | `-b arm64` | Mach-O実行ファイル・オブジェクトの生成 |
| Linux / ARM64 | `-b arm64` | ELFオブジェクトの生成と、対応ツールチェーンを使った実行ファイルのリンク |

このうち、この記事で実行まで確認したのはLinux AMD64です。ARM64の記述は、実装とテストの確認に基づいています。

また、nativeでも**リンクや補助コードのためのCツールチェーンが必要になる場合があります。** Linux AMD64の経路では、Cの補助コードとシステムのCツールチェーンを使います。Linux ARM64の実行ファイル生成にも、対象環境向けのツールチェーンが必要です。[^native-impl]

メモリ管理も通常のCバックエンドと異なります。確認した実装では、LinuxのAMD64・ARM64向けnativeはGCを使いません。macOS ARM64は通常はGCなしですが、Boehm GCを明示して外部リンカーで組み合わせる経路があります。こうした違いも含めて、バックエンドごとの対応範囲を確認する必要があります。[^native-gc]

:::message
native関連は公式資料の更新に差があります。たとえば、参照コミットのREADMEにはLinux ARM64を「オブジェクト出力のみ」とする記述が残っていますが、実装とテストには実行ファイルをリンクする経路があります。この節では、記事末尾のコミットに含まれる実装・テストも参照して整理しています。[^native-arm64-tests]
:::

### WebAssemblyやJavaScriptへの出力は？

CPU向けのnativeバックエンドのほかにも、出力先に応じた開発が進んでいます。

| 出力先 | 確認時点の状況 |
| --- | --- |
| WebAssembly | `-b wasm` でWasmバイナリを生成する実装がある。使う機能に応じて、実行環境がWASIなどの機能を提供する必要がある |
| JavaScript | 制限付きの互換用ジェネレーターがある。現行コンパイラのREADMEは、完全なJavaScriptバックエンドにはまだ到達していないと説明している |

WebAssemblyは、すでに試せる出力先です。一方、JavaScriptについては、将来のバックエンド対応に向けてテストコードも保持されています。対応範囲が異なるため、作りたいものに必要な機能を、それぞれの資料で確認するのがよさそうです。[^wasm-backend][^compiler-backends]


## 使う前に知っておきたい、V言語の現在地

面白い言語だからこそ、現在の状態も押さえておきたいところです。

### 1.0に向けた開発が続いている

公式READMEでは、1.0までに構文やコアAPIに変更があり得ると説明されています。古い記事のコードが、そのまま現在の版で動くとは限りません。[^stability]

この記事の `json2` のように、モジュール名や使い方が変わっている場合もあります。動かないコードを見つけたら、まず `v version` と公式ドキュメントを確認すると、原因を探しやすくなります。

### メモリ管理のデフォルトはGC

確認時点のVは、デフォルトでGCを使います。

`-autofree` によるコンパイル時の自動解放も開発されていますが、公式ドキュメントではまだ開発途中とされ、安定するまでは利用を避けるよう案内されています。前半の構文例とWebサーバーは、通常のCバックエンドとGC設定を前提にしています。nativeでの違いは、前の節で説明したとおりです。[^memory][^native-gc]

### 実際に採用するときは、作りたいものに合わせて判断する

個人用のCLIや、小さなWebアプリを試作するなら、短いフィードバックサイクルでVの感触をつかめます。

長く運用するアプリへの採用では、必要なライブラリ、対象OS、更新時の変更、テストや保守の進め方を、自分の要件と照らして検討するとよいと思います。

型や構文による支援を活かしながら、必要な動作を自分でも確認する。その姿勢で触ると、Vのよさも、今の課題も見えてきます。

## V言語は今後どう進化する？公式ロードマップの方向性

Vは、今ある構文に加えて、コンパイラや開発ツールが育っていく過程も面白い言語です。

公式の `ROADMAP.md` には、次のような目標が挙げられています。ここでは、**目指している内容と、確認時点の到達点**を並べてみます。[^roadmap]

| 注目したい方向 | ロードマップ上の目標 | 現在の到達点 |
| --- | --- | --- |
| nativeでのホットリロード | 実行中のバイナリを書き換えてコードを更新する | macOS ARM64向けに、対象を限定した実験的な実装がある |
| Autofreeの実用化 | 自動解放を本番で使える状態にする | `-autofree` は存在するが、公式ドキュメントでは開発途中 |
| コンパイル時処理の強化 | より強力なcomptimeを提供する | `$for` や型の情報を使う仕組みはすでに使える |
| CからVへの変換の拡充 | C2VでC99全体をサポートする | C2Vによる変換は存在するが、C99全体への対応はロードマップ上の目標 |
| 性能を調べる道具の改善 | プロファイラーと、検索・並べ替えなどができる対話的シェルを整える | 現在もプロファイリング機能はあり、分析の使い勝手をさらに整える方向 |

各項目の現在の状態は、メモリ管理、コンパイル時処理、C2V、プロファイリングの公式資料でも確認できます。[^memory][^reflection][^c2v][^profiling]

### 特に面白いのは、動いているコードの差し替え

nativeのホットリロードは、単なる構想だけではありません。macOS ARM64向けには、新しく生成した機械語へ関数の呼び出し先を切り替える実験的な実装と、更新を確認するテストがあります。[^native-live]

ただし、現在の対象は**自己完結した `@[live]` 関数**などに限られます。ほかの関数の呼び出しや文字列リテラルなど、配置に応じたアドレスの修正が必要な関数には制限があり、Linuxでのnativeホットリロードも未対応です。[^native-live]

こうした機能が育つと、プログラムを動かしながら調整する開発体験につながりそうです。コンパイル方式の言語で、実行中の機械語まで更新する仕組みを追えるのは、Vの開発を眺める楽しさの1つだと思います。

### ロードマップは、完成日を約束するものではない

公式ロードマップには0.6や1.0の欄がありますが、この記事では、それを確定した提供時期として扱っていません。また、チェックが付いていない項目でも、ホットリロードのように実装が先に進んでいる場合があります。[^roadmap][^native-live]

1.0に向けては大きな不具合の修正も掲げられ、公式READMEには1.0以降の言語やコアAPIの安定性を重視する方針が示されています。機能が増えることに加えて、安心して使い続けられる土台を整えていく方向にも注目したいところです。[^roadmap][^stability]


## まずは、いつもの小さな処理をVで書いてみる

最初の題材は、大きなアプリでなくても十分です。

1. 文字列や配列を加工する。
2. JSONを構造体に読み込んで表示する。
3. 小さな関数にテストを書く。

この記事で気になった例を1つ動かし、入力や構造体のフィールドを変えてみてください。`match` の候補を増やしたときや、`$for` が列挙するフィールドが増えたときには、コードと型の関係を実感しやすいはずです。

さらに作れるものを探すなら、[V公式リポジトリのexamples](https://github.com/vlang/v/tree/master/examples)や、関連プロジェクトを集めた[Awesome V](https://github.com/vlang/awesome-v)も入口になります。

**短く書けるコードの先に、型やコンパイラで遊べる余地がある。** そこに興味を持った方は、ぜひV言語に触れてみてください。

## 検証環境と参考資料

| 項目 | 内容 |
| --- | --- |
| 確認日 | 2026年12月3日 |
| Vのバージョン表示 | `V 0.5.2 ca8db7c` |
| ソース | [masterの確認時点のコミット `ca8db7c`](https://github.com/vlang/v/commit/ca8db7cf7fdd5c9f5ef479462008eef5483d5081) |
| 実行環境 | Linux x86_64。前半の例はCバックエンド、追加のHello Worldはnative AMD64でも確認 |

バージョン表示は `0.5.2` ですが、検証対象は同名のリリースタグではなく、表に記載したmasterのコミットです。

本文のVコード10本について、通常のプログラム8本の出力、テスト1本の成功、Webサーバー1本のHTTP 200と応答本文を確認しました。Cコードの出力、`-prod`でのビルドと実行、`v fmt`による整形も確認しています。さらに、同じ `hello.v` を `-native` でビルドし、Linux AMD64のELF実行ファイルと出力を確認しました。

macOS・Windowsの導入手順は公式資料と照合していますが、この検証環境では実行していません。ARM64系のnative、WebAssembly、JavaScript、nativeホットリロードの説明も、資料とソースコードの確認に基づくもので、この環境での実行検証には含めていません。

公式ドキュメントの更新と、手元のコンパイラの更新が一致するとは限りません。この記事の確認時点を再現したい場合は、上記コミットのソースを参照してください。

主な入口はこちらです。

- [V公式サイト](https://vlang.io/)
- [V公式ドキュメント](https://docs.vlang.io/)
- [V標準ライブラリのドキュメント](https://modules.vlang.io/)
- [V公式リポジトリ](https://github.com/vlang/v)

本文の各説明で参照した資料は、以下の脚注にまとめています。

[^overview]: [V公式README](https://github.com/vlang/v#readme)、[Introduction](https://docs.vlang.io/introduction.html)、[C Backend binaries](https://docs.vlang.io/debugging.html#c-backend-binaries-default)。
[^variables]: [Variables / Mutable variables](https://docs.vlang.io/variables.html#mutable-variables)。
[^arrays]: [V Types / Arrays](https://docs.vlang.io/v-types.html#arrays)。`filter`・`map` とメソッドの連結の説明を参照。
[^result]: [Option/Result types and error handling](https://docs.vlang.io/type-declarations.html#optionresult-types-and-error-handling)。
[^sumtype]: [Sum types](https://docs.vlang.io/type-declarations.html#sum-types)。
[^json]: [JSON](https://docs.vlang.io/json.html)。
[^json-migration]: [json2 README（この記事の参照コミット）](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/json2/README.md)。
[^reflection]: [Compile time reflection](https://docs.vlang.io/conditional-compilation.html#compile-time-reflection)。
[^concurrency]: [Concurrency](https://docs.vlang.io/concurrency.html)。
[^tools]: [Tools / v fmt](https://docs.vlang.io/tools.html#v-fmt)。
[^testing]: [Testing](https://docs.vlang.io/testing.html)。
[^debugging]: [Debugging](https://docs.vlang.io/debugging.html)。
[^performance]: [Performance tuning](https://docs.vlang.io/performance-tuning.html)。
[^compiler]: [V公式README / C compiler（この記事の参照コミット）](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/README.md#c-compiler)。
[^cinterop]: [V and C / Calling C from V](https://docs.vlang.io/v-and-c.html#calling-c-from-v)。
[^veb]: [veb README（この記事の参照コミット）](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/veb/README.md)。
[^install]: [Installing V from source](https://github.com/vlang/v#installing-v-from-source)。
[^ccompiler]: [Installing a C compiler on Linux and macOS](https://github.com/vlang/v/wiki/Installing-a-C-compiler-on-Linux-and-macOS)。
[^hello-world]: [Hello World](https://docs.vlang.io/hello-world.html)。
[^stability]: [Stability, future changes, post 1.0 freeze](https://github.com/vlang/v#stability-future-changes-post-10-freeze)。
[^memory]: [Memory management](https://docs.vlang.io/memory-management.html)。

[^native-platforms]: [Native Backend binaries](https://docs.vlang.io/debugging.html#native-backend-binaries)。対応状況は以下の固定コミットの実装・テストも参照。
[^native-impl]: [コンパイラのdriver](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/driver/driver.v)、[Linux AMD64バックエンドのREADME](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/gen/amd64/README.md)。
[^native-arm64-tests]: [ARM64のnative出力・実行テスト](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/gen/arm64/native_run_test.v)。Linuxのオブジェクト・実行ファイルを検査するテストを参照。
[^native-gc]: [バックエンドごとのGC選択](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/driver/gc.v)、[GC選択のテスト](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/driver/gc_test.v)。
[^wasm-backend]: [WebAssembly backend](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/doc/wasm.md)。
[^compiler-backends]: [現行コンパイラのREADME](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/README.md)。JavaScriptバックエンドの対応状況を参照。
[^roadmap]: [V公式ロードマップ（この記事の参照コミット）](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/ROADMAP.md)。
[^native-live]: [Native backend reloading](https://docs.vlang.io/other-v-features.html#native-backend-reloading-experimental-macos-arm64)、[ARM64のコード抽出処理](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/gen/arm64/live.v)、[更新・実行テスト](https://github.com/vlang/v/blob/ca8db7cf7fdd5c9f5ef479462008eef5483d5081/vlib/v/gen/arm64/native_run_test.v)。
[^c2v]: [C2V公式リポジトリ](https://github.com/vlang/c2v)、[Translating C to V](https://docs.vlang.io/v-and-c.html#translating-c-to-v)。
[^profiling]: [Tools / Profiling](https://docs.vlang.io/tools.html#profiling)。


