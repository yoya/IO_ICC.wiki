[[Home]] > [[ICC プロファイル形式|Format]]

# ICC プロファイル形式

ICC プロファイル (カラープロファイル) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_ICC で読みたい人は「レベル 3」から読んでください。
IO_ICC での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 色の設定でプロファイルを見たことがある人 | ICC プロファイルとは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダとタグ表、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | ヘッダのフィールド、タグ表、主なタグ型、数の形、タグの全一覧 (64 件)、タグ型の全一覧 (36 件)、シグネチャと列挙値、特別な値と決まり |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、v2 と v4、画像への埋め込み、落とし穴、仕様書の誤記、脆弱性の例、安全、道具、うんちく |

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
2. タグ表: タグの数と、タグごとに「シグネチャ、位置、大きさ」。
3. タグのデータ: タグごとの中身。先頭 4 バイトが型 (`curv`, `XYZ `, `mluc` など) を表す。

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

## タグの全一覧

ICC.1:2022 (v4.4) の 9.2 にある 51 個と、ICC.1:2001-04 (v2.4) にあって v4 で無くなった 13 個です。
「IO_ICC」の列は、そのタグに使える型を IO_ICC が `parseTagContent()` で解釈するかどうかです。タグのシグネチャで扱いを変えることはなく、データの先頭の型で決まります。

![タグの役割による分類](https://raw.githubusercontent.com/wiki/yoya/IO_ICC/images/icc-tag-roles.svg)

| シグネチャ | 名前 | v2 (ICC.1:2001-04) の型 | v4 (ICC.1:2022) の型 | 内容 | IO_ICC |
|---|---|---|---|---|---|
| `A2B0` | AToB0Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mAB ` | 機器 → PCS、知覚的 | 解釈する |
| `A2B1` | AToB1Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mAB ` | 機器 → PCS、測色的 | 解釈する |
| `A2B2` | AToB2Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mAB ` | 機器 → PCS、彩度 | 解釈する |
| `B2A0` | BToA0Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mBA ` | PCS → 機器、知覚的 | 解釈する |
| `B2A1` | BToA1Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mBA ` | PCS → 機器、測色的 | 解釈する |
| `B2A2` | BToA2Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mBA ` | PCS → 機器、彩度 | 解釈する |
| `B2D0` | BToD0Tag | — | `mpet` | PCS → 機器の浮動小数点版 (知覚的)。BToA0 より優先 | バイト列のまま |
| `B2D1` | BToD1Tag | — | `mpet` | 同 (測色的) | バイト列のまま |
| `B2D2` | BToD2Tag | — | `mpet` | 同 (彩度) | バイト列のまま |
| `B2D3` | BToD3Tag | — | `mpet` | 同 (絶対測色的) | バイト列のまま |
| `bXYZ` | blueMatrixColumnTag (v2 は blueColorantTag) | `XYZ ` | `XYZ ` | 行列の青の列 | 解釈する |
| `bTRC` | blueTRCTag | `curv` | `curv`, `para` | 青のトーンカーブ | 解釈する |
| `calt` | calibrationDateTimeTag | `dtim` | `dtim` | 較正した日時 | バイト列のまま |
| `targ` | charTargetTag | `text` | `text` | 測定に使ったチャートの名前やデータ | 解釈する |
| `chad` | chromaticAdaptationTag | `sf32` | `sf32` | 測定時の白から D50 への 3×3 行列 | 解釈する |
| `chrm` | chromaticityTag | `chrm` | `chrm` | 蛍光体や着色剤の色度 | バイト列のまま |
| `cicp` | cicpTag | — | `cicp` | 動画の信号の種類を表す CICP の符号点 (HDR 向け。2022 で追加) | バイト列のまま |
| `clro` | colorantOrderTag | — | `clro` | 着色剤を重ねる順 | バイト列のまま |
| `clrt` | colorantTableTag | — | `clrt` | 入力側の着色剤の名前と PCS の値 | バイト列のまま |
| `clot` | colorantTableOutTag | — | `clrt` | 出力側の着色剤の名前と PCS の値 | バイト列のまま |
| `ciis` | colorimetricIntentImageStateTag | — | `sig ` | 測色的インテントの画像の状態 (下の表) | 解釈する |
| `cprt` | copyrightTag | `text` | `mluc` | 著作権表示 | 解釈する |
| `dmnd` | deviceMfgDescTag | `desc` | `mluc` | 機器のメーカーの名前 | 解釈する |
| `dmdd` | deviceModelDescTag | `desc` | `mluc` | 機器の機種の名前 | 解釈する |
| `D2B0` | DToB0Tag | — | `mpet` | 機器 → PCS の浮動小数点版 (知覚的)。AToB0 より優先 | バイト列のまま |
| `D2B1` | DToB1Tag | — | `mpet` | 同 (測色的) | バイト列のまま |
| `D2B2` | DToB2Tag | — | `mpet` | 同 (彩度) | バイト列のまま |
| `D2B3` | DToB3Tag | — | `mpet` | 同 (絶対測色的) | バイト列のまま |
| `gamt` | gamutTag | `mft1`, `mft2` | `mft1`, `mft2`, `mBA ` | PCS の値が色域外かどうか | 解釈する |
| `kTRC` | grayTRCTag | `curv` | `curv`, `para` | グレーのトーンカーブ | 解釈する |
| `gXYZ` | greenMatrixColumnTag (v2 は greenColorantTag) | `XYZ ` | `XYZ ` | 行列の緑の列 | 解釈する |
| `gTRC` | greenTRCTag | `curv` | `curv`, `para` | 緑のトーンカーブ | 解釈する |
| `lumi` | luminanceTag | `XYZ ` | `XYZ ` | 輝度 (cd/m²) | 解釈する |
| `meas` | measurementTag | `meas` | `meas` | 測定の条件 | 解釈する |
| `meta` | metadataTag | — | `dict` | 名前と値の組のメタデータ (2022 で追加) | バイト列のまま |
| `wtpt` | mediaWhitePointTag | `XYZ ` | `XYZ ` | 媒体の白色点 | 解釈する |
| `ncl2` | namedColor2Tag | `ncl2` | `ncl2` | 名前付きの色の一覧 | バイト列のまま |
| `resp` | outputResponseTag | `rcs2` | `rcs2` | 出力機器の応答の測定値 | バイト列のまま |
| `rig0` | perceptualRenderingIntentGamutTag | — | `sig ` | 知覚的インテントの基準の色域 (`prmg` など) | 解釈する |
| `pre0` | preview0Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mAB `, `mBA ` | プレビュー用の変換 | 解釈する |
| `pre1` | preview1Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mBA ` | プレビュー用 (測色的) | 解釈する |
| `pre2` | preview2Tag | `mft1`, `mft2` | `mft1`, `mft2`, `mBA ` | プレビュー用 (彩度) | 解釈する |
| `desc` | profileDescriptionTag | `desc` | `mluc` | プロファイルの名前 | 解釈する |
| `pseq` | profileSequenceDescTag | `pseq` | `pseq` | デバイスリンクの元のプロファイルの並び | バイト列のまま |
| `psid` | profileSequenceIdentifierTag | — | `psid` | 元のプロファイルの Profile ID と名前 | バイト列のまま |
| `rXYZ` | redMatrixColumnTag (v2 は redColorantTag) | `XYZ ` | `XYZ ` | 行列の赤の列 | 解釈する |
| `rTRC` | redTRCTag | `curv` | `curv`, `para` | 赤のトーンカーブ | 解釈する |
| `rig2` | saturationRenderingIntentGamutTag | — | `sig ` | 彩度インテントの基準の色域 | 解釈する |
| `tech` | technologyTag | `sig ` | `sig ` | 機器の技術 (下の表) | 解釈する |
| `vued` | viewingCondDescTag | `desc` | `mluc` | 観察条件の説明 | 解釈する |
| `view` | viewingConditionsTag | `view` | `view` | 観察条件 | 解釈する |
| `bkpt` | mediaBlackPointTag | `XYZ ` | (v4 で廃止) | 媒体の黒点 | 解釈する |
| `crdi` | crdInfoTag | `crdi` | (v4 で廃止) | PostScript の CRD の名前 | バイト列のまま |
| `devs` | deviceSettingsTag | `devs` | (v4 で廃止) | 機器の設定 | バイト列のまま |
| `ncol` | namedColorTag | `ncol` | (v4 で廃止) | 名前付きの色 (ncl2 の前の形) | バイト列のまま |
| `psd0` | ps2CRD0Tag | `data` | (v4 で廃止) | PostScript Level 2 の CRD (知覚的) | バイト列のまま |
| `psd1` | ps2CRD1Tag | `data` | (v4 で廃止) | 同 (測色的) | バイト列のまま |
| `psd2` | ps2CRD2Tag | `data` | (v4 で廃止) | 同 (彩度) | バイト列のまま |
| `psd3` | ps2CRD3Tag | `data` | (v4 で廃止) | 同 (絶対測色的) | バイト列のまま |
| `ps2s` | ps2CSATag | `data` | (v4 で廃止) | PostScript Level 2 の CSA | バイト列のまま |
| `ps2i` | ps2RenderingIntentTag | `data` | (v4 で廃止) | PostScript Level 2 のレンダリングインテント | バイト列のまま |
| `scrd` | screeningDescTag | `desc` | (v4 で廃止) | スクリーニングの説明 | 解釈する |
| `scrn` | screeningTag | `scrn` | (v4 で廃止) | スクリーニング (網点) の設定 | バイト列のまま |
| `bfd ` | ucrbgTag | `bfd ` | (v4 で廃止) | 下色除去と墨入れのカーブ | バイト列のまま |

タグのシグネチャは ICC に登録します。登録の無い private タグを置いてもよく、読み手は知らないタグを読み飛ばします。

## タグ型の全一覧

どの型も、先頭 4 バイトが型のシグネチャ、次の 4 バイトが予約 (0) です。

| シグネチャ | 型 | 版 | 中身 | IO_ICC |
|---|---|---|---|---|
| `chrm` | chromaticityType | v2, v4 | チャンネル数、蛍光体・着色剤の種類 (0 不明、1〜6 は BT.709、SMPTE RP145、EBU、P22、P3、BT.2020)、各色の xy | バイト列のまま |
| `cicp` | cicpType | v4 (2022) | ColourPrimaries、TransferCharacteristics、MatrixCoefficients、VideoFullRangeFlag の 4 バイト | バイト列のまま |
| `clro` | colorantOrderType | v4 | 着色剤の数と、重ねる順の番号 | バイト列のまま |
| `clrt` | colorantTableType | v4 | 着色剤の数と、名前 (32 バイトの 7 ビット ASCII) と PCS の値 (uInt16 × 3) の組 | バイト列のまま |
| `curv` | curveType | v2, v4 | 点の数 n と uInt16 の表。n = 0 は恒等、n = 1 は u8Fixed8 のガンマ | `IO_ICC_Type_Curve` |
| `data` | dataType | v2, v4 | フラグ (0 ASCII、1 バイナリ) とデータ | バイト列のまま |
| `dtim` | dateTimeType | v2, v4 | dateTimeNumber 1 個 | バイト列のまま |
| `dict` | dictType | v4 (2022) | 名前と値の組の表 (Unicode の文字列への位置と大きさ。表示用の名前は `mluc`) | バイト列のまま |
| `mft2` | lut16Type | v2, v4 | 行列、入力の表、CLUT、出力の表 (16 ビット) | `IO_ICC_Type_MFT2` |
| `mft1` | lut8Type | v2, v4 | 同 (8 ビット) | `IO_ICC_Type_MFT1` |
| `mAB ` | lutAToBType | v4 | A カーブ、CLUT、M カーブ、行列、B カーブ (使わないものは位置 0) | `IO_ICC_Type_MFAB` |
| `mBA ` | lutBToAType | v4 | B カーブ、行列、M カーブ、CLUT、A カーブ | `IO_ICC_Type_MFBA` |
| `meas` | measurementType | v2, v4 | 観測者、裏打ちの XYZ、形状、フレア、光源 | `IO_ICC_Type_Measure` |
| `mluc` | multiLocalizedUnicodeType | v4 | レコード数、レコードの大きさ (12)、言語・国のコードごとの UTF-16BE の文字列 | `IO_ICC_Type_MLUC` |
| `mpet` | multiProcessElementsType | v4 | 入出力のチャンネル数と、処理要素 (下の表) の並び。値は float32 | バイト列のまま |
| `ncl2` | namedColor2Type | v2, v4 | 色の数、機器の値の数と、色の名前・PCS の値・機器の値の組 | バイト列のまま |
| `para` | parametricCurveType | v4 | 関数の種類 0〜4 と、s15Fixed16 のパラメータ | `IO_ICC_Type_PCurve` |
| `pseq` | profileSequenceDescType | v2, v4 | 元のプロファイルごとのメーカー・機種・属性・技術と説明の文字列 | バイト列のまま |
| `psid` | profileSequenceIdentifierType | v4 | 元のプロファイルごとの Profile ID と説明 | バイト列のまま |
| `rcs2` | responseCurveSet16Type | v2, v4 | チャンネル数と、測定単位ごとの応答のカーブ | バイト列のまま |
| `sf32` | s15Fixed16ArrayType | v2, v4 | s15Fixed16Number の配列 | `IO_ICC_Type_SF32` |
| `sig ` | signatureType | v2, v4 | シグネチャ 1 個 | `IO_ICC_Type_Signature` |
| `text` | textType | v2, v4 | NUL で終わる 7 ビット ASCII | `IO_ICC_Type_Text` |
| `uf32` | u16Fixed16ArrayType | v2, v4 | u16Fixed16Number の配列 | バイト列のまま |
| `ui16` | uInt16ArrayType | v2, v4 | uInt16 の配列 | バイト列のまま |
| `ui32` | uInt32ArrayType | v2, v4 | uInt32 の配列 | バイト列のまま |
| `ui64` | uInt64ArrayType | v2, v4 | uInt64 の配列 | バイト列のまま |
| `ui08` | uInt8ArrayType | v2, v4 | uInt8 の配列 | バイト列のまま |
| `view` | viewingConditionsType | v2, v4 | 光源の XYZ、周囲の XYZ、光源の種類 | `IO_ICC_Type_View` |
| `XYZ ` | XYZType | v2, v4 | XYZNumber の配列 | `IO_ICC_Type_XYZ` |
| `desc` | textDescriptionType | v2 のみ | ASCII、Unicode、ScriptCode の 3 つの文字列 | `IO_ICC_Type_Desc` |
| `crdi` | crdInfoType | v2 のみ | PostScript の製品名と CRD の名前 | バイト列のまま |
| `devs` | deviceSettingsType | v2 のみ | 機器の設定 | バイト列のまま |
| `ncol` | namedColorType | v2 のみ | 名前付きの色 (ncl2 の前の形) | バイト列のまま |
| `scrn` | screeningType | v2 のみ | スクリーンの線数・角度・網点の形 | バイト列のまま |
| `bfd ` | ucrbgType | v2 のみ | 下色除去と墨入れのカーブと説明 | バイト列のまま |

`mpet` の中の処理要素 (ICC.1:2022 の 10.16):

| シグネチャ | 要素 |
|---|---|
| `cvst` | カーブの組 (curve set) |
| `curf` | 区間に分けた 1 次元のカーブ (segmented curve) |
| `parf` | 式で表した区間 (formula segment) |
| `samf` | 標本の並びの区間 (sampled segment) |
| `matf` | 行列 |
| `clut` | CLUT (float32) |
| `bACS`, `eACS` | 将来の拡張の場所。値を変えずに通す |

## シグネチャと列挙値

データの色空間と PCS (ICC.1:2022 の表 19)。4 文字に足りないものは空白で埋めます。

| シグネチャ | 色空間 |
|---|---|
| `XYZ ` | nCIEXYZ か PCSXYZ |
| `Lab ` | CIELAB か PCSLAB |
| `Luv ` | CIELUV |
| `YCbr` | YCbCr |
| `Yxy ` | CIEYxy |
| `RGB ` | RGB |
| `GRAY` | グレー |
| `HSV ` | HSV |
| `HLS ` | HLS |
| `CMYK` | CMYK |
| `CMY ` | CMY |
| `2CLR`〜`9CLR` | 2〜9 色 (3CLR は上にない 3 色、4CLR は CMYK 以外の 4 色) |
| `ACLR`〜`FCLR` | 10〜15 色 (16 進の 1 桁で色の数を書く) |

主な OS (位置 40、表 20): `APPL` (Apple)、`MSFT` (Microsoft)、`SGI ` (Silicon Graphics)、`SUNW` (Sun)。v2 (ICC.1:2001-04) にはほかに `TGNT` (Taligent) があり、v4 では消えました。0 は指定なしです。

機器の技術 (`tech` タグ、表 29):

| シグネチャ | 技術 | シグネチャ | 技術 |
|---|---|---|---|
| `fscn` | フィルムスキャナ | `vidc` | ビデオカメラ |
| `dcam` | デジタルカメラ | `pjtv` | プロジェクションテレビ |
| `rscn` | 反射原稿スキャナ | `CRT ` | ブラウン管 |
| `ijet` | インクジェット | `PMD ` | パッシブマトリクス |
| `twax` | 熱転写 (ワックス) | `AMD ` | アクティブマトリクス |
| `epho` | 電子写真 | `LCD ` | 液晶 |
| `esta` | 静電記録 | `OLED` | 有機 EL |
| `dsub` | 昇華型 | `KPCD` | Photo CD |
| `rpho` | 印画紙 | `imgs` | イメージセッタ |
| `fprn` | フィルムレコーダ | `grav` | グラビア |
| `vidm` | ビデオモニタ | `offs` | オフセット印刷 |
| `silk` | シルクスクリーン | `flex` | フレキソ |
| `mpfs` | 映画フィルムのスキャナ | `mpfr` | 映画フィルムのレコーダ |
| `dmpc` | デジタルシネマカメラ | `dcpj` | デジタルシネマプロジェクタ |

測色的インテントの画像の状態 (`ciis` タグ、表 26): `scoe` (シーンの測色の推定)、`sape` (シーンの見えの推定)、`fpce` (焦点面の測色の推定)、`rhoc` (反射原稿の測色)、`rpoc` (反射プリント出力の測色)。`rig0` の値は `prmg` (知覚的インテントの基準の媒体の色域) です。

測定の条件 (`meas` 型、表 50〜53):

| 欄 | 値 |
|---|---|
| 観測者 | 0: 不明、1: CIE 1931、2: CIE 1964 |
| 形状 | 0: 不明、1: 0°:45° か 45°:0°、2: 0°:d か d:0° |
| フレア | u16Fixed16Number。`00000000h` が 0%、`00010000h` が 100% |
| 光源 | 0: 不明、1: D50、2: D65、3: D93、4: F2、5: D55、6: A、7: E (等エネルギー)、8: F8 |

## 特別な値と決まり

![版、フラグ、機器の属性のビット](https://raw.githubusercontent.com/wiki/yoya/IO_ICC/images/icc-header-bits.svg)

| 項目 | 決まり |
|---|---|
| `acsp` | 位置 36 の 61637370h。ICC プロファイルのマジックナンバー |
| 大きさ (位置 0) | ヘッダ、タグ表、タグのデータを合わせた大きさで、最後のタグのパディングも含む |
| 版 | BCD。v4.4 は `04400000h`。位置 10〜11 は予約で 0 |
| 優先する CMM・メーカー・機種・作成者 | 使わなければ 0。使うなら ICC の登録簿のシグネチャ |
| レンダリングインテント | uInt32 の下位 16 ビットに 0〜3。上位 16 ビットは 0 |
| PCS の光源 (位置 68) | D50。小数 4 桁に丸めて X 0.9642、Y 1.0、Z 0.8249 |
| Profile ID (位置 84) | 0 なら計算していない。計算するときはフラグ (44)、インテント (64)、Profile ID (84) を 0 にしたプロファイル全体の MD5 |
| 予約 (位置 100〜127) | 0 |
| タグのデータの位置 | ヘッダの先頭から数える。4 バイト境界から始め、位置の下位 2 ビットは 0 |
| タグのデータの大きさ | パディングを含まない。パディングは 3 バイト以下 |
| 共有 | 同じデータを複数のタグが指してよい。2022 からは隙間の無い、重ならないデータの並びにする |
| `curv` の点の数 | 0 は恒等、1 はガンマ (u8Fixed8Number)、2 以上は表 |

`v4-rgb.icc` の Profile ID を、決まりどおりに計算して確かめます。

```
% php -r '$d=file_get_contents($argv[1]);
  $z=substr_replace($d,str_repeat("\0",4),44,4);
  $z=substr_replace($z,str_repeat("\0",4),64,4);
  $z=substr_replace($z,str_repeat("\0",16),84,16);
  echo bin2hex(substr($d,84,16)), " ", md5($z), "\n";' tests/data/v4-rgb.icc
87baa558a89683a65fc8c09910187a9d 87baa558a89683a65fc8c09910187a9d
```

このファイルはフラグに `beef 0005` (下位のビット 0 が埋め込み、ビット 2 は予約、上位 16 ビット 0xBEEF はベンダー) を、インテントに 1 を入れていますが、それらを 0 にしてから計算するので値は一致します。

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

![JPEG の APP2 への分割](https://raw.githubusercontent.com/wiki/yoya/IO_ICC/images/icc-jpeg-app2.svg)

ICC.1:2001-04 の付録 B は、ほかの入れ物の決まりも書いています (ICC.1:2022 では技術ノート ICC 10-21 に移りました)。

| 入れ物 | 決まり |
|---|---|
| JPEG | 長さの欄の上限からデータは 65533 バイトまで。識別子などを引いた残りに分け、総数は 1 バイトなのでプロファイルは 16,707,345 バイトまで。どの断片も同じ総数を持つ |
| TIFF | タグ 34675 (0x8773)、型 7 (UNDEFINED)、個数はプロファイルのバイト数。画像の IFD に 1 つまで。値の位置は偶数 |
| GIF | Application Extension の識別子 `ICCRGBG1`、認証コード `012`。255 バイト以下のサブブロックに分ける |

## よくある落とし穴

- 版の読み方: 位置 9 は 4 ビットずつなので、`0x20` は「20」ではなく 2.0 です。
- PCS の違い: `XYZ ` と `Lab ` で、LUT の出力の意味と数の形が変わります。v2 と v4 では Lab の 16 ビットの数の形も違います (ICC.1:2022 の「Legacy PCSLAB」)。
- 大きさの食い違い: ヘッダの大きさと実際のファイルの大きさが違うプロファイルがあります。
- タグの共有: 同じデータを複数のタグが指すので、1 つのタグを書き換えると、ほかのタグの値も変わることがあります。IO_ICC は書き出すときに中身が同じタグを 1 つにまとめます。

## 仕様書の誤記

ICC.1:2022 の PDF には、シグネチャの 16 進表記が文字と合わないところがあります。文字のほうが正しく、実装もそれに従います。

| 箇所 | 書かれている値 | 文字から計算した値 |
|---|---|---|
| 表 32 の `cicp` | `636696370h` (9 桁) | `63696370h` |
| 表 38 の `dict` | `27646963h` | `64696374h` |
| 表 57 の `cvst` | `6D666C74h` (`mflt` に当たる) | `63767374h` |

ほかにも、7.2.6 の見出しが「bytes 16 to 20」(本当は 16〜19)、8.2 の参照先の節番号が古いまま (profileDescriptionTag を 9.2.41 としているが本当は 9.2.43) などがあります。
chromaticityType の説明は、種類が 0001h〜0004h ならチャンネル数は 3 と書いていますが、表 31 には 0005h (P3) と 0006h (BT.2020) もあります。

## 脆弱性の例

| CVE | 中身 |
|---|---|
| CVE-2016-10165 | Little CMS (lcms2) の `cmstypes.c` の `Type_MLU_Read` で、細工した `mluc` を読むとヒープの範囲外を読む。画像に埋め込んだプロファイルからも起こり、情報漏れやサービス停止につながる |

`mluc` はレコードごとに位置と長さを持つので、各レコードの位置 + 長さがタグの中に収まるかを確かめないと、この種の範囲外の読み出しになります。

## 安全

プロファイルを読むプログラムでは、次の点に気を付けます。

- 位置と大きさの検査: タグの位置と大きさ、型の中の位置 (`mAB ` の各要素など) が、タグやプロファイルの範囲を越えないかを確かめます。
- 数の掛け算: CLUT の大きさは「格子点の数 ^ 入力チャンネル数 × 出力チャンネル数 × 精度」で、小さなファイルでも巨大になります。上限を決めて確かめます。
- カーブの点の数: `curv` の点の数は 4 バイトなので、宣言どおりにメモリを取らず、タグの大きさと比べます。
- 画像から取り出したプロファイル: 画像に入ったプロファイルは信用できない入力として扱います。JPEG の APP2 の通し番号や総数が合わないこともあります。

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

ICC のタグ表は「タグのシグネチャ、データの位置、バイト数」の組です。`v2-rgb.icc` では `rTRC` と `gTRC` のエントリが同じガンマのカーブを共有し、`bTRC` は 4 点の別のカーブを指します。タグの数は、データの塊の数とは一致しません。

赤だけを変えるつもりで共有先に書き込むと、緑のトーンカーブも変わります。赤だけを変えるには、データを別の場所に置き、赤のエントリの位置と大きさを書き直します。タグ表の `rTRC` はタグ (用途) のシグネチャ、指し先の先頭の `curv` はタグ型のシグネチャです。

```mermaid
flowchart TD
R["rTRC"] --> X["共有のガンマ曲線"]
G["gTRC"] --> X
B["bTRC"] --> Y["4 点の別曲線"]
```

[テストデータ生成コード](https://github.com/yoya/IO_ICC/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_ICC/blob/master/tests/run.php)

## うんちく

- 生まれ: ICC.1:2001-04 の序文によると、この形式は 1993 年にドイツの印刷の研究所 FOGRA の主催で行われた議論と、Apple の ColorSync 1.0 のプロファイル形式から生まれました。
- 設立の 8 社: 同じ序文は ICC の創立メンバーを Adobe、Agfa、Apple、Kodak、FOGRA (名誉会員)、Microsoft、Silicon Graphics、Sun、Taligent (脱退) と書いています。v2 の主な OS の表に `TGNT` (Taligent) が残っていたのはこのためで、v4 では消えました。
- 名前の変更: v2 の `rXYZ` は redColorantTag、v4 では redMatrixColumnTag です。シグネチャは同じで、役割の説明に合わせて名前だけ変えました。
- ISO との関係: ICC.1:2004 が ISO 15076-1:2005 の元になり、ICC.1:2010 は ISO 15076-1:2010 と技術的に同じです。ICC.1:2022 は 2010 年版の改訂で、`cicp` タグ、`meta` タグと `dict` 型を足し、`para` の関数の表を直しました。
- PostScript の名残: v2 の `psd0`〜`psd3`、`ps2s`、`ps2i` は、PostScript Level 2 の CRD と CSA をプロファイルにそのまま入れるためのタグでした。v4 では無くなり、付録 C で、CSA や CRD に元のプロファイルの Profile ID などを書くキーを勧めています。

## 仕様

- [ICC の仕様の一覧](https://www.color.org/icc_specs2.xalter) (ICC.1:2022、版 4.4 と、v2 の仕様への案内)
- [ICC.1:2001-04](https://archive.color.org/files/ICC_Minor_Revision_for_Web.pdf) (版 2.4。`desc` などの v2 の型、JPEG などへの埋め込み)
- ISO 15076-1:2010 (ICC.1:2010 と同じ内容)
- [ICC.1:2022](https://www.color.org/specification/ICC.1-2022-05.pdf) (タグの一覧 9.2、タグ型 10、表 17〜32、表 50〜53、表 55〜65)
- [CVE-2016-10165](https://www.cve.org/CVERecord?id=CVE-2016-10165)
