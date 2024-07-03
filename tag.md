# 关于标签

## graphics

### anime

単に複数の画像ファイルを連続して表示する、簡単なパラパラアニメをレイヤーに読み込みます。

#### id

##### 	STRING

​		対象のレイヤーのID

#### mode

##### 	init

​		アニメーションフレームの一枚目を読み込みます
​		fileパラメータが必要です

##### 	add

​		アニメーションフレームの二枚目以降を読み込みます
​		fileパラメータとtimeパラメータが必要です

##### 	end

​		アニメーションフレームの読み込みを完了します
​		timeパラメータが必要です

#### file

##### 	PATH

​		読み込む画像ファイルへのパス

#### mask

##### 	PATH

​		マスク画像として読み込む画像ファイルへのパス

##### 	省略

​		マスク画像を使用しません

#### time

##### 	NUMBER

​		このフレームを表示するタイミングを、
​		アニメーション開始からのミリ秒で指定します

#### loop

​	; modeパラメータがinitのときに指定します

##### 	省略, -1

​		繰り返しアニメーションします

##### 	0

​		一度だけアニメーションします

##### 	NUMBER

​		指定した回数だけアニメーションします

#### left

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ leftパラメータと同じです

#### top

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ topパラメータと同じです

#### alpha

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ alphaパラメータと同じです

#### anchorx

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ anchorxパラメータと同じです

#### anchory

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ anchoryパラメータと同じです

#### xscale

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ xscaleパラメータと同じです

#### yscale

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ yscaleパラメータと同じです

#### rotate

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ rotateパラメータと同じです

#### reversex

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ reversexパラメータと同じです

#### reversey

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ reverseyパラメータと同じです

#### clip

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ clipパラメータと同じです

#### layermode

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ layermodeパラメータと同じです

#### negative

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ negativeパラメータと同じです

#### grayscale

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ grayscaleパラメータと同じです

#### colormultiply

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ colormultiplyパラメータと同じです

#### visible

​	; このフレームに設定するlyprop互換のプロパティ
​	; lypropタグ visibleパラメータと同じです

削除するときはlydelタグを使用します。

下記のように使用します。

// 秒間30コマの1秒間のアニメーション
[var name=i data=0]
[loop estimate="$i < 30"]
	[if estimate="$i == 0"]
		// 一番最初は mode=init としなければならない
		[anime id=90 mode=init file=blueglyph/glyph0]
	[/if]
	[if estimate="$i != 0"]
		// 次からは mode=add とする
		[anime id=90 mode=add file="$'blueglyph/glyph' + i" time="$i * 33"]
	[/if]
	[var name=i data="$i + 1"]
[/loop]
// 最終フレームの時間を設定する
[anime id=90 mode=end time="$i * 33"]