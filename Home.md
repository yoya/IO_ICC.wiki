# 紹介

IO_ICC は、ICC プロファイル (カラープロファイル) を解釈・編集する PHP ライブラリです。
ヘッダとタグを読み込み、ダンプ、タグの値の書き換えや削除をして、ICC プロファイルを作り直せます。
バイナリの読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

[IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF) (HEIF/AVIF の colr ボックス) がこれを使っています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_icc
```

PHP 5.4 以上と IO_Bit (`~2.4.1 || ^4.0`) が必要です。desc と mluc のタグを解釈するには mbstring 拡張が要ります。

Composer で入れた場合は `vendor/autoload.php` を読み込み、`vendor/` のあるディレクトリで実行します ([[設計|Design]] の「既知の制限」)。
Composer を使わない場合は、IO_ICC と IO_Bit のディレクトリを include_path に入れます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_ICC.git
% php -d include_path=.:IO_ICC:IO_Bit IO_ICC/sample/icclisttags.php IO_ICC/test/sRGB_v4_ICC_preference.icc
```

## できること

- ヘッダ (128 バイト) とタグ表を読む。Profile flags と Device attributes のビット、Profile ID (MD5) も読む
- タグ型を解釈する (必要になったときだけ)
  - v2: curv, XYZ, desc, text, sf32, sig, meas, view, mft1 (lut8), mft2 (lut16)
  - v4: para, mluc, mAB (lutAtoB), mBA (lutBtoA)
  - これ以外の型 (dict など) はバイト列のまま持つ
- 構造のダンプ、タグの一覧、2 つのプロファイルの比較
- 編集と作り直し: ヘッダやタグの値の書き換え、タグの削除、全タグの作り直し。中身が同じタグは 1 つにまとめ、Profile ID を計算して書く
- 試験用の変換: RGB → GBR のチャンネルの入れ替え、配列を並べ替えた壊れたプロファイル

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_ICC/wiki/Design) | クラスの構成、ヘッダとタグの持ち方、タグ型ごとのプロパティ、parse / build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_ICC/wiki/Usage) | ヘッダとタグを読む・編集して書き出すコード例 |
| [サンプル一覧](https://github.com/yoya/IO_ICC/wiki/Samples) | `sample/` のスクリプト (iccdump, iccedit, iccdeltags, iccgbr など) の使い方 |
| [機能](https://github.com/yoya/IO_ICC/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [ICC プロファイル形式](https://github.com/yoya/IO_ICC/wiki/Format) | ICC プロファイルの構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki) | colr box の ICC プロファイルを IO_ICC で読む |
| [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki) | JPEG の APP2 に ICC プロファイルが入る |
| [IO_PNG](https://github.com/yoya/IO_PNG/wiki) | PNG の iCCP チャンクに (zlib で圧縮した) ICC プロファイルが入る |
| [IO_WebP](https://github.com/yoya/IO_WebP/wiki) | WebP の ICCP チャンクに ICC プロファイルが入る |
| [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki) | JP2 の colr box に ICC プロファイルが入る |

ほかの画像の形式: [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki), [IO_Exif](https://github.com/yoya/IO_Exif/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

回帰テストです。IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
`test/alltest.php` は `test/` のプロファイルを parse → rebuild → parse して違いを表示します (目視用。終了コードは常に 0)。
