[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_icc/sample/` にあります。
ICC を出力するものは、結果を標準出力に書くのでリダイレクトして使います。
例は IO_ICC のディレクトリで、`test/` のプロファイルを使って動かしたものです。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `iccdump.php` | `[-h] [-r] -f <icc>` | ヘッダ、タグ表、各タグの中身を表示する。`-h` で 16 進ダンプも、`-r` で知らないタグ型を例外にする |
| `iccheader.php` | `<icc> [<icc2> ...]` | ヘッダを表示する |
| `icclisttags.php` | `<icc> [<icc2> ...]` | タグの一覧 (シグネチャ、型、位置、大きさ、その型が入った ICC のバージョン) |
| `iccversion.php` | `<icc> [<icc2> ...]` | バージョンを表示する |
| `iccdiff.php` | `<icc1> <icc2>` | ヘッダとタグの位置・大きさ・型を比べ、違う値を `XXX:` の行で表示する |
| `iccedit.php` | `<icc> [<sig> [<key>:<value> ...]]` | タグの一覧、ヘッダかタグの値の表示、値を書き換えた ICC の出力 |
| `iccdeltags.php` | `<icc> [<sig> ...]` | タグを消した ICC を出力する。シグネチャを指定しなければ一覧を表示 |
| `icccopy.php` | `<icc>` | parse して、そのまま build した ICC を出力する |
| `iccrebuild.php` | `<icc>` | 全タグを作り直して build した ICC を出力する |
| `iccgbr.php` | `<icc>` | RGB プロファイルを、チャンネルを G, B, R の順に解釈するプロファイルに変換する |
| `iccshuffle.php` | `<icc>` | 要素数 10 以上の配列を並べ替えた、試験用の壊れたプロファイルを出力する |

## iccdump.php

```
% php sample/iccdump.php -f test/sRGB_IEC61966-2-1_black_scaled.icc
Header:
    ProfileSize:3048
    CMMType:    
    ProfileVersion: Major:2 Minor:0
    ProfileDeviceClass:mntr
    ColorSpace:RGB 
    ConnectionSpace:XYZ 
(omit)
    CMMOptions: EmbedProfile:false Independently:false Reserved:0 Vendor:0
(omit)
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
(omit)
Signature:desc (Offset:324 Size:121)
    Type:desc
	ASCII: sRGB IEC61966-2-1 black scaled
	UnicodeLanguage:     
	ScriptCode: 0
Signature:bXYZ (Offset:448 Size:20)
    Type:XYZ 
        XYZ: X:0.1431 Y:0.0606 Z:0.7141
(omit)
Signature:meas (Offset:2704 Size:36)
    Type:meas
        StdObserver:1 CIE 1931 standard colormetric observer 
        nCIEXYZ: X:0.0000 Y:0.0000 Z:0.0000
        measureGeometry:0 Unknown
        stdIlluminant:2 D65
(omit)
```

`-h` を付けると、ヘッダ、タグ表、各タグの後に 16 進ダンプが入ります。

```
% php sample/iccdump.php -h -f test/sRGB_IEC61966-2-1_black_scaled.icc
(omit)
Signature:wtpt (Offset:2928 Size:20)
    Type:XYZ 
        XYZ: X:0.9642 Y:1.0000 Z:0.8249
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000b70  58 59 5a 20 00 00 00 00  00 00 f6 d6 00 01 00 00  XYZ             
0x00000b80  00 00 d3 2d                                          -
(omit)
```

## icclisttags.php, iccversion.php

```
% php sample/icclisttags.php test/sRGB_v4_ICC_preference.icc
test/sRGB_v4_ICC_preference.icc
    [00] sig:desc type:mluc offset:240 size:118 version:4
    [01] sig:A2B0 type:mAB  offset:360 size:29712 version:4
    [02] sig:A2B1 type:mAB  offset:30072 size:436 version:4
    [03] sig:B2A0 type:mBA  offset:30508 size:29748 version:4
    [04] sig:B2A1 type:mBA  offset:60256 size:508 version:4
    [05] sig:rig0 type:sig  offset:60764 size:12 version:2
    [06] sig:wtpt type:XYZ  offset:60776 size:20 version:2
    [07] sig:cprt type:mluc offset:60796 size:118 version:4
    [08] sig:chad type:sf32 offset:60916 size:44 version:2
% php sample/iccversion.php test/*.icc
test/JapanColor2011Coated.icc: 2.40
test/sRGB_ICC_v4_appearance_beta_displayclass.icc: 4.30
test/sRGB_IEC61966-2-1_black_scaled.icc: 2.0
test/sRGB_v4_ICC_preference.icc: 4.20
test/sRGB_v4_ICC_preference_displayclass.icc: 4.20
```

`version:` はタグ型が入った ICC のバージョンで、知らない型では `(unknown)` です。
iccversion.php はバージョンを BCD 2 桁で表示するので、v4.2.0 は `4.20` になります。

## iccedit.php

引数がファイルだけならタグの一覧、`header` かタグのシグネチャを付けるとその値を表示します。
`<key>:<value>` を付けると、値を書き換えた ICC を出力します。キーは表示と同じ `.` 区切りで、配列はカンマ区切りで渡します。

```
% php sample/iccedit.php test/sRGB_IEC61966-2-1_black_scaled.icc | head -3
header
desc:desc
bXYZ:XYZ 
% php sample/iccedit.php test/sRGB_IEC61966-2-1_black_scaled.icc wtpt
type:XYZ 
xyz.X:0.96420288085938
xyz.Y:1
xyz.Z:0.82490539550781
% php sample/iccedit.php test/sRGB_IEC61966-2-1_black_scaled.icc header RenderingIntent:1 > out.icc
% php sample/iccedit.php test/sRGB_IEC61966-2-1_black_scaled.icc wtpt xyz.X:0.95 > out2.icc
% php sample/iccedit.php out2.icc wtpt
type:XYZ 
xyz.X:0.94999694824219
xyz.Y:1
xyz.Z:0.82490539550781
```

真偽値 (`CMMOptions.EmbedProfile` など) は `1` で true、`0` で false です。`false` という文字列は true になります。

## iccdiff.php

```
% php sample/iccdiff.php test/sRGB_IEC61966-2-1_black_scaled.icc out.icc
XXX:_header.RenderingIntent: 0, 1
```

タグの中身は比べません。中身だけが違うプロファイルでは、違いは Profile ID (バイト列のまま表示) にしか出ません。

## iccdeltags.php

```
% php sample/iccdeltags.php test/sRGB_v4_ICC_preference.icc | grep B2A
B2A0
B2A1
% php sample/iccdeltags.php test/sRGB_v4_ICC_preference.icc B2A0 B2A1 > noB2A.icc
% php sample/icclisttags.php noB2A.icc
noB2A.icc
    [00] sig:desc type:mluc offset:216 size:118 version:4
    [01] sig:A2B0 type:mAB  offset:336 size:29712 version:4
    [02] sig:A2B1 type:mAB  offset:30048 size:436 version:4
    [03] sig:rig0 type:sig  offset:30484 size:12 version:2
    [04] sig:wtpt type:XYZ  offset:30496 size:20 version:2
    [05] sig:cprt type:mluc offset:30516 size:118 version:4
    [06] sig:chad type:sf32 offset:30636 size:44 version:2
```

## icccopy.php, iccrebuild.php

```
% php sample/icccopy.php test/sRGB_v4_ICC_preference.icc > copy.icc
% php sample/iccrebuild.php test/sRGB_v4_ICC_preference.icc > rebuild.icc
% cmp copy.icc test/sRGB_v4_ICC_preference.icc && cmp rebuild.icc test/sRGB_v4_ICC_preference.icc && echo same
same
```

`test/` の 5 つのプロファイルは、どちらでも元と同じバイト列になります。

## iccgbr.php

R, G, B の各チャンネルを、G, B, R として解釈するプロファイルに変換します (新しい R = 元の G)。
rXYZ/gXYZ/bXYZ と rTRC/gTRC/bTRC を入れ替え、mft1/mft2 と mAB/mBA (A2B0-2, B2A0-2) は入出力のテーブル・カーブと CLUT の並びを入れ替えます。

```
% php sample/iccgbr.php test/sRGB_IEC61966-2-1_black_scaled.icc > sGBR.icc
% php sample/iccedit.php sGBR.icc rXYZ | grep xyz.X
xyz.X:0.38514709472656
% php sample/iccedit.php test/sRGB_IEC61966-2-1_black_scaled.icc gXYZ | grep xyz.X
xyz.X:0.38514709472656
% php sample/iccgbr.php test/JapanColor2011Coated.icc > /dev/null
not an RGB profile (ColorSpace:CMYK)
```

対応外のプロファイルでは終了コード 1 で終わります。
