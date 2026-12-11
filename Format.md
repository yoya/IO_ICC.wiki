[[Home]] > [[ICC プロファイル形式|Format]]

# ICC プロファイル形式

ICC プロファイル (カラープロファイル) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_ICC で読みたい人は「レベル 3」から読んでください。
IO_ICC での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 色の設定でプロファイルを見たことがある人 | ICC プロファイルとは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダとタグ表、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | ヘッダのフィールド、タグ表、主なタグ型、数の形 |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、v2 と v4、画像への埋め込み、落とし穴、安全、道具 |

例には、IO_ICC の `test/` にある 2 つのプロファイル (どちらも ICC の配布物) を使います。

- `sRGB_IEC61966-2-1_black_scaled.icc`: 3048 バイト、版 2.0、ディスプレイ用 (`mntr`) の行列・TRC 型の sRGB。
- `sRGB_v4_ICC_preference.icc` (以下 `v4.icc`): 60960 バイト、版 4.2、ColorSpace クラス (`spac`) の LUT 型の sRGB。

# レベル 1: 入門

## ICC プロファイルとは

同じ RGB の値でも、ディスプレイやプリンタによって出る色が違います。
ICC プロファイルは、ある機器 (や色空間) の値と、機器によらない色 (PCS: Profile Connection Space、XYZ か Lab) との対応を書いたファイルです。
2 つのプロファイルを PCS でつなぐと、ある機器の色を別の機器で同じに見せる変換ができます。

形式は International Color Consortium (ICC) が決めています。今の版は ICC.1:2022 (版 4.4) で、版 4.3 の ICC.1:2010 は ISO 15076-1:2010 と同じ内容です。

プロファイルは単独のファイル (`.icc`, `.icm`) のほか、画像の中にも入ります。

| 画像 | 置き場所 |
|---|---|
| JPEG | APP2 (`ICC_PROFILE\0`)。[IO_JPEG の JPEG 形式](https://github.com/yoya/IO_JPEG/wiki/Format) |
| PNG | `iCCP` チャンク (zlib で圧縮) |
| TIFF | タグ 34675 (InterColorProfile) |
| HEIF / AVIF / JPEG 2000 | `colr` ボックス。[IO_JPEG2000 の JPEG 2000 形式](https://github.com/yoya/IO_JPEG2000/wiki/Format) |

## 全体の形

ICC プロファイルは、ヘッダ、タグ表、タグのデータの 3 つの部分でできています。

![ICC プロファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_ICC/images/icc-overview.svg)

1. **ヘッダ** (128 バイト): 大きさ、版、種類 (クラス)、色空間、PCS など。
2. **タグ表**: タグの数と、タグごとに「シグネチャ、位置、大きさ」。
3. **タグのデータ**: タグごとの中身。先頭 4 バイトが型 (`curv`, `XYZ `, `mluc` など) を表す。

タグは 4 文字のシグネチャ (`desc` は説明、`wtpt` は白色点、`rTRC` は赤のトーンカーブ) で区別します。

# レベル 2: 基礎

## 数はビッグエンディアン

2 バイトや 4 バイトの数は、上の桁のバイトが先に来ます (ビッグエンディアン)。たとえば `00 00 0b e8` は 3048 です。
シグネチャは 4 バイトの ASCII 文字で、4 文字に足りないものは後ろを空白で埋めます (`RGB `, `XYZ `)。

## 実際のバイト列

`sRGB_IEC61966-2-1_black_scaled.icc` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 0000 0be8 0000 0000 0200 0000 6d6e 7472  ............mntr
00000010: 5247 4220 5859 5a20 07d9 0003 001b 0015  RGB XYZ ........
00000020: 0024 001f 6163 7370 0000 0000 0000 0000  .$..acsp........
```

- `00 00 0b e8` が大きさ 3048、`02 00 00 00` が版 2.0.0、`mntr` がディスプレイ用のクラスです。
- `RGB ` がデータの色空間、`XYZ ` が PCS、`07d9 0003 001b 0015 0024 001f` が作成日時 2009-03-27 21:36:31 です。
- 36 バイト目の `acsp` は、ICC プロファイルであることを示す決まった値です。

128 バイト目からがタグ表です。

```
00000080: 0000 0010 6465 7363 0000 0144 0000 0079  ....desc...D...y
00000090: 6258 595a 0000 01c0 0000 0014 6254 5243  bXYZ........bTRC
000000a0: 0000 01d4 0000 080c 6754 5243 0000 01d4  ........gTRC....
000000b0: 0000 080c 7254 5243 0000 01d4 0000 080c  ....rTRC........
```

`00 00 00 10` がタグの数 16、その後が 12 バイトずつのエントリです。`desc` は位置 0x144 (324) から 0x79 (121) バイト、`bTRC` `gTRC` `rTRC` はどれも位置 0x1d4 (468) の 0x80c (2060) バイトを指しています。

## IO_ICC で見る

`sample/iccdump.php` は、ヘッダ、タグ表、タグの中身を順に表示します ([[サンプル一覧|Samples]])。

```
% php sample/iccdump.php -f sRGB_IEC61966-2-1_black_scaled.icc
Header:
    ProfileSize:3048
    CMMType:    
    ProfileVersion: Major:2 Minor:0
    ProfileDeviceClass:mntr
    ColorSpace:RGB 
    ConnectionSpace:XYZ 
    DataTimeCreated: Year:2009 Month:3 Day:27 Hours:21 Minutes:36 Seconds:31
    acspSignature:acsp
    PrimaryPlatform:    
    CMMOptions: EmbedProfile:false Independently:false Reserved:0 Vendor:0
    DeviceManufacturer:0
    DeviceModel:0
    DeviceAttribute: ReflectiveOrTransparency:false GlossyOnMatte:false PositiveOrNegative:false ColorOrBlackAndWhite:false Reserved:0 Vendor:1
    RenderingIntent:0(Perceptual)
    XYZvalueD50: X:0.9642 Y:1 Z:0.8249
    CreatorID:0
    ProfileID:12e2c7e9c6026e105edb15159c6f26ed
TagTable: (Count:16)
    Signature:desc Offset:324 Size:121
    Signature:bXYZ Offset:448 Size:20
    Signature:bTRC Offset:468 Size:2060
    Signature:gTRC Offset:468 Size:2060
    Signature:rTRC Offset:468 Size:2060
(以下略)
```

`CMMType` と `PrimaryPlatform` は 0 のバイト (NUL) がそのまま出ています。

# レベル 3: 詳細

## ヘッダ

![ヘッダのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_ICC/images/icc-header.svg)

| 位置 | 大きさ | 内容 | IO_ICC のキー (`_header`) |
|---|---|---|---|
| 0 | 4 | プロファイルの大きさ | `ProfileSize` |
| 4 | 4 | 優先する CMM (色変換の処理系) | `CMMType` |
| 8 | 4 | 版 (BCD。下の説明) | `ProfileVersion` |
| 12 | 4 | クラス (下の表) | `ProfileDeviceClass` |
| 16 | 4 | データの色空間 (`RGB `, `CMYK`, `GRAY`, `Lab ` など) | `ColorSpace` |
| 20 | 4 | PCS (`XYZ ` か `Lab `) | `ConnectionSpace` |
| 24 | 12 | 作成日時 (年、月、日、時、分、秒を 2 バイトずつ) | `DataTimeCreated` |
| 36 | 4 | `acsp` | `acspSignature` |
| 40 | 4 | 主な OS (`APPL`, `MSFT` など。0 は指定なし) | `PrimaryPlatform` |
| 44 | 4 | プロファイルのフラグ (bit 0: 埋め込まれている, bit 1: 画像と切り離して使えない) | `CMMOptions` |
| 48 | 4 | 機器の製造者 | `DeviceManufacturer` |
| 52 | 4 | 機器の機種 | `DeviceModel` |
| 56 | 8 | 機器 (媒体) の属性 (bit 0: 反射 / 透過, bit 1: 光沢 / つや消し, bit 2: ポジ / ネガ, bit 3: カラー / 白黒) | `DeviceAttribute` |
| 64 | 4 | レンダリングインテント (0: 知覚的, 1: メディア相対的測色, 2: 彩度, 3: ICC 絶対的測色) | `RenderingIntent` |
| 68 | 12 | PCS の白色点 (D50 の XYZ) | `XYZvalueD50` |
| 80 | 4 | 作成者 | `CreatorID` |
| 84 | 16 | Profile ID (MD5) | `ProfileID` |
| 100 | 28 | 予約 (0) | |

ビットの番号は、値全体の最下位ビットを 0 として数えます。フラグは下位 16 ビット、機器の属性は下位 32 ビットを ICC が決めていて、それより上は機器のメーカーが使います。
IO_ICC は、これらのビットを名前付きの真偽値と `Reserved`, `Vendor` に分けて持ちます ([[設計|Design]] の「ヘッダ」)。

版は BCD で、位置 8 がメジャー、位置 9 の上位 4 ビットがマイナー、下位 4 ビットが修正の番号です。`04 20` なら 4.2.0、ICC.1:2022 は `04 40` (4.4.0) です。
IO_ICC の `ProfileVersion` はこれを 2 桁の BCD として読むので、4.2.0 は `Major:4 Minor:20` と表示されます。

Profile ID は、フラグ (位置 44)、レンダリングインテント (位置 64)、Profile ID (位置 84) を 0 にしたプロファイル全体の MD5 です。0 なら計算していないことを表します。

## クラス

| シグネチャ | クラス | 例 |
|---|---|---|
| `scnr` | 入力機器 | スキャナ、カメラ |
| `mntr` | ディスプレイ | モニタ、sRGB |
| `prtr` | 出力機器 | プリンタ、印刷 (Japan Color など) |
| `link` | デバイスリンク | 2 つの機器の間の変換を直接書いたもの |
| `spac` | 色空間 | 色空間どうしの変換 |
| `abst` | 抽象 | PCS から PCS への加工 |
| `nmcl` | 名前付きの色 | 特色の一覧 |

## タグ表

| 位置 | 大きさ | 内容 | IO_ICC (`_tagTable` の要素) |
|---|---|---|---|
| 128 | 4 | タグの数 (n) | (要素の数) |
| 132 | 12 × n | エントリ: シグネチャ (4)、ファイルの先頭からの位置 (4)、大きさ (4) | `Signature`, `Offset`, `Size` |

- タグのデータは 4 バイト境界から始めます (位置の下位 2 ビットは 0)。
- エントリの順とデータの順は一致していなくてかまいません。
- 同じデータを複数のエントリから指してかまいません (位置と大きさが同じであること)。
- ICC.1:2022 では、タグのデータの間に隙間を空けないこと、一部だけ重なるタグを作らないことが決められました。

IO_ICC は、タグのデータを `IO_ICC_Tag` の `content` にバイト列のまま持ち、`parseTagContent()` を呼んだときに型ごとのクラスで解釈します。

## 数の形

| 名前 | 大きさ | 内容 |
|---|---|---|
| s15Fixed16Number | 4 | 符号付き固定小数点。値 ÷ 65536 (`00 01 00 00` は 1.0) |
| u16Fixed16Number | 4 | 符号なし固定小数点。値 ÷ 65536 |
| u8Fixed8Number | 2 | 符号なし固定小数点。値 ÷ 256 (`02 33` は約 2.2) |
| XYZNumber | 12 | s15Fixed16Number の X, Y, Z |
| dateTimeNumber | 12 | uInt16Number の年、月、日、時、分、秒 |

IO_ICC はこれらを PHP の float に直します。

## 主なタグ型

どの型も、先頭 4 バイトが型のシグネチャ、次の 4 バイトが予約 (0) です。

![XYZ 型と curv 型](https://raw.githubusercontent.com/wiki/yoya/IO_ICC/images/icc-tags.svg)

| 型 | 内容 | IO_ICC のクラス |
|---|---|---|
| `XYZ ` | XYZNumber の並び (白色点、各色の色度など) | `IO_ICC_Type_XYZ` |
| `curv` | 1 次元のカーブ。点の数が 0 なら恒等、1 ならガンマ値、2 以上なら 0〜65535 の表 | `IO_ICC_Type_Curve` |
| `para` | 式で表したカーブ (関数の種類 0〜4 とパラメータ) | `IO_ICC_Type_PCurve` |
| `desc` | 説明の文字列 (v2)。ASCII、Unicode、Macintosh の 3 つの形を持つ | `IO_ICC_Type_Desc` |
| `mluc` | 多言語の文字列 (v4)。言語・国のコードごとに UTF-16BE の文字列 | `IO_ICC_Type_MLUC` |
| `text` | ASCII の文字列 (v2 の著作権表示など) | `IO_ICC_Type_Text` |
| `sf32` | s15Fixed16Number の配列 (chad の 3×3 行列など) | `IO_ICC_Type_SF32` |
| `sig ` | シグネチャ 1 個 | `IO_ICC_Type_Signature` |
| `meas` | 測定の条件 (観測者、形状、光源など) | `IO_ICC_Type_Measure` |
| `view` | 観察の条件 | `IO_ICC_Type_View` |
| `mft1` / `mft2` | 8 ビット / 16 ビットの LUT (行列、入力カーブ、CLUT、出力カーブ) | `IO_ICC_Type_MFT1` / `MFT2` |
| `mAB ` / `mBA ` | v4 の LUT (A カーブ、CLUT、M カーブ、行列、B カーブ) | `IO_ICC_Type_MFAB` / `MFBA` |

`para` の関数の種類 (ICC.1:2022 の Table 68):

| 種類 | パラメータ | 式 |
|---|---|---|
| 0 | g | Y = X^g |
| 1 | g a b | X ≥ −b/a なら Y = (aX + b)^g、それ以外は 0 |
| 2 | g a b c | X ≥ −b/a なら Y = (aX + b)^g + c、それ以外は c |
| 3 | g a b c d | X ≥ d なら Y = (aX + b)^g、それ以外は cX (sRGB の式) |
| 4 | g a b c d e f | X ≥ d なら Y = (aX + b)^g + e、それ以外は cX + f |

`mAB ` は、ヘッダの後に入力・出力のチャンネル数 (1 バイトずつ) と、B カーブ、行列、M カーブ、CLUT、A カーブの位置 (タグの先頭から、4 バイトずつ) を持ちます。
変換は A カーブ → CLUT → M カーブ → 行列 → B カーブの順に行います。使わない要素の位置は 0 です。`v4.icc` の A2B0 はこうなっています。

```
Signature:A2B0 (Offset:360 Size:29712)
    Type:mAB 
    nInput:3 nOutput:3
    bCurves:
        Type:para
        FunctionType:0
            Params: 1.0000
(以下略)
```

`desc` (v2) の中は次のとおりです (ICC.1:2001-04 の Table 68)。

| 位置 | 内容 |
|---|---|
| 8 | ASCII の文字数 (NUL を含む) |
| 12 | ASCII の文字列 |
| n | Unicode の言語コード (4) |
| n+4 | Unicode の文字数 (NUL を含む。1 文字 2 バイト) |
| n+8 | Unicode の文字列 |
| m | ScriptCode のコード (2) |
| m+2 | ScriptCode の文字数 (1) |
| m+3 | Macintosh の文字列 (67 バイト固定) |

IO_ICC は文字列の後ろの NUL の数を覚えておき、書き出すときに同じ数だけ書きます ([[設計|Design]] の「タグ型」)。

## 主なタグ

| シグネチャ | 名前 | よく使う型 | 内容 |
|---|---|---|---|
| `desc` | profileDescriptionTag | `desc` (v2), `mluc` (v4) | プロファイルの名前 |
| `cprt` | copyrightTag | `text` (v2), `mluc` (v4) | 著作権表示 |
| `wtpt` | mediaWhitePointTag | `XYZ ` | 媒体の白色点 |
| `chad` | chromaticAdaptationTag | `sf32` | 測定時の白から D50 への色順応の行列 |
| `rXYZ` `gXYZ` `bXYZ` | 各色の色度 | `XYZ ` | 行列・TRC 型の 3×3 行列の列 |
| `rTRC` `gTRC` `bTRC` | 各色のトーンカーブ | `curv`, `para` | 行列・TRC 型のカーブ |
| `kTRC` | grayTRCTag | `curv`, `para` | グレーのカーブ |
| `A2B0`〜`A2B2` | 機器 → PCS | `mft1`, `mft2`, `mAB ` | インテントごとの LUT (0: 知覚的, 1: 測色, 2: 彩度) |
| `B2A0`〜`B2A2` | PCS → 機器 | `mft1`, `mft2`, `mBA ` | 同上の逆向き |
| `gamt` | gamutTag | `mft1`, `mft2`, `mBA ` | 色域外かどうか |

クラスごとに必ず入れるタグが決まっています。たとえば行列・TRC 型のディスプレイ用プロファイルは、`desc` `cprt` `wtpt` (と、必要なら `chad`) に加えて `rXYZ` `gXYZ` `bXYZ` `rTRC` `gTRC` `bTRC` が要ります。

# レベル 4: 実務

## 仕様どおりの読み方

1. 128 バイトのヘッダを読み、`acsp` と大きさを確かめる。
2. タグ表を読み、各エントリの位置と大きさがプロファイルの中に収まるかを確かめる。
3. 使うタグだけを読み、先頭 4 バイトの型でデータを解釈する。同じ位置を指すタグは 1 度だけ読めばよい。
4. 知らないタグや型は読み飛ばす。

IO_ICC も、parse の時点ではタグの中身を解釈せず、知らない型はバイト列のまま残します ([[設計|Design]] の「parse の流れ」)。

## v2 と v4

今も v2 のプロファイルが広く使われています。主な違いは次のとおりです。

| | v2 (ICC.1:2001-04 の 2.4.0 まで) | v4 |
|---|---|---|
| 文字列 | `desc` (textDescription), `text` | `mluc` |
| LUT | `mft1`, `mft2` | `mAB `, `mBA ` (ほかに `mft1`, `mft2` も使える) |
| カーブ | `curv` | `curv`, `para` |
| Profile ID | 無い (その場所は予約) | 位置 84 の MD5 |

`sRGB_IEC61966-2-1_black_scaled.icc` は版 2.0 ですが、位置 84 に Profile ID が入っています。v2 の読み手は、この場所の値に頼らないのが安全です。
版 5 (iccMAX, ICC.2) は別の規格で、このページの対象外です。

## 画像への埋め込み

JPEG では、APP2 の中身を `ICC_PROFILE\0` (12 バイト)、通し番号 (1 から)、総数 (各 1 バイト) で始め、その後にプロファイルを入れます。
1 つの APP2 に入らない大きなプロファイルは、複数の APP2 に分けて順に入れます。

```
% magick -size 8x8 xc:red -profile sRGB_IEC61966-2-1_black_scaled.icc withicc.jpg
% xxd -s 20 -l 32 withicc.jpg
00000014: ffe2 0bf8 4943 435f 5052 4f46 494c 4500  ....ICC_PROFILE.
00000024: 0101 0000 0be8 0000 0000 0200 0000 6d6e  ..............mn
```

APP2 の長さ `0b f8` (3064) は、長さの 2 バイト、識別子と番号の 14 バイト、プロファイルの 3048 バイトの合計です。番号 `01`、総数 `01` の後からプロファイルが始まります。

## よくある落とし穴

- **版の読み方**: 位置 9 は 4 ビットずつなので、`0x20` は「20」ではなく 2.0 です。
- **PCS の違い**: `XYZ ` と `Lab ` で、LUT の出力の意味と数の形が変わります。v2 と v4 では Lab の 16 ビットの数の形も違います (ICC.1:2022 の「Legacy PCSLAB」)。
- **大きさの食い違い**: ヘッダの大きさと実際のファイルの大きさが違うプロファイルがあります。
- **タグの共有**: 同じデータを複数のタグが指すので、1 つのタグを書き換えると、ほかのタグの値も変わることがあります。IO_ICC は書き出すときに中身が同じタグを 1 つにまとめます。

## 安全

プロファイルを読むプログラムでは、次の点に気を付けます。

- **位置と大きさの検査**: タグの位置と大きさ、型の中の位置 (`mAB ` の各要素など) が、タグやプロファイルの範囲を越えないかを確かめます。
- **数の掛け算**: CLUT の大きさは「格子点の数 ^ 入力チャンネル数 × 出力チャンネル数 × 精度」で、小さなファイルでも巨大になります。上限を決めて確かめます。
- **カーブの点の数**: `curv` の点の数は 4 バイトなので、宣言どおりにメモリを取らず、タグの大きさと比べます。
- **画像から取り出したプロファイル**: 画像に入ったプロファイルは信用できない入力として扱います。JPEG の APP2 の通し番号や総数が合わないこともあります。

## 道具

| 道具 | 使い方 |
|---|---|
| `exiftool -icc_profile:all file.icc` | ヘッダと主なタグを人が読める形で出す (画像に入ったものも読める) |
| `exiftool -b -icc_profile file.jpg > out.icc` | 画像からプロファイルを取り出す |
| `magick file.jpg out.icc` | ImageMagick で画像からプロファイルを取り出す |
| `magick in.jpg -profile out.icc out.jpg` | プロファイルを埋め込む (元にプロファイルがあれば変換する) |
| `xxd file.icc` | バイト列をそのまま見る |
| `php sample/iccdump.php -f file.icc` | IO_ICC でヘッダ、タグ表、タグの中身を出す (`-h` で 16 進ダンプ付き) |

## IO_ICC でどこまで読めるか

- ヘッダとタグ表は、どのプロファイルでも読めます。
- 中身を解釈する型は `curv`, `para`, `XYZ `, `desc`, `mluc`, `text`, `sf32`, `sig `, `meas`, `view`, `mft1`, `mft2`, `mAB `, `mBA ` です。それ以外 (`dict`, `mpet` など) はバイト列のままです。
- 書き出すときは、タグを 4 バイト境界に揃え、大きさと Profile ID を書き直します。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## 赤と緑の TRC が同じオフセットを指す

ICC のタグ表は「タグシグネチャ、データ位置、バイト数」の組。`v2-rgb.icc` では `rTRC` と `gTRC` のレコードが同じガンマ曲線のデータを共有し、`bTRC` は 4 点を持つ別の曲線を指す。タグ数を数えても、ユニークなデータブロックの個数にはならない。

赤だけを変える編集で共有先に直接書き込むと、緑の伝達曲線も同時に変わる。赤だけに適用するにはデータを別領域に置き、赤のレコードの offset と size を更新する。タグ表の `rTRC` は用途、参照先頭の `curv` はデータ型を識別するシグネチャである。

```mermaid
flowchart TD
R["rTRC"] --> X["共有のガンマ曲線"]
G["gTRC"] --> X
B["bTRC"] --> Y["4 点の別曲線"]
```

[テストデータ生成コード](https://github.com/yoya/IO_ICC/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_ICC/blob/master/tests/run.php)

## 仕様

- [ICC の仕様の一覧](https://www.color.org/icc_specs2.xalter) (ICC.1:2022、版 4.4 と、v2 の仕様への案内)
- [ICC.1:2001-04](https://archive.color.org/files/ICC_Minor_Revision_for_Web.pdf) (版 2.4。`desc` などの v2 の型、JPEG などへの埋め込み)
- ISO 15076-1:2010 (ICC.1:2010 と同じ内容)
