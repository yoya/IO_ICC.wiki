[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]]、サンプルは [[サンプル一覧|Samples]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_ICC` | プロファイル全体。ヘッダ (`_header`)、タグ表 (`_tagTable`)、タグ (`_tags`) の parse / build / dump |
| `IO_ICC_Editor` | `IO_ICC` に、全タグを作り直す `rebuild()` とタグを消す `deleteTag()` を足したもの |
| `IO_ICC_Tag` | タグ 1 個。シグネチャ (`signature`) と中身のバイト列 (`content`) を持ち、必要になったときだけ中身を解釈する (`tag`) |
| `IO_ICC_Type` | タグ型 → `IO_ICC_Type_*` クラスの表 (`$typeMap`) と、中身からオブジェクトを作る `makeType()` |
| `IO_ICC_Type_*` | タグ型ごとの `parseContent` / `buildContent` / `dumpContent` |
| `IO_ICC_Bit` | `IO_Bit` に ICC の数値型 (s15Fixed16, u8Fixed8, XYZ, 日時) と 4 バイト整列を足したもの |
| `IO_ICC_FixedArray` | `SplFixedArray` の拡張。カーブや CLUT などの大きな配列に使う |
| `IO_ICC_Exception` | IO_ICC の例外 |
| `IO_Bit` (別パッケージ) | バイト・ビット単位の読み書き |

```mermaid
flowchart LR
    ICC["IO_ICC<br>_header, _tagTable"] -- "_tags[]" --> TAG["IO_ICC_Tag<br>signature, type, content"]
    TAG -- "parseTagContent()<br>(呼ばれたときだけ)" --> MK["IO_ICC_Type::makeType()<br>$typeMap でタグ型からクラスを引く"]
    MK --> T["IO_ICC_Type_Curve, _XYZ, _MLUC, _MFAB など 14 種<br>(IO_ICC_Type_Base の派生)"]
    T -. "tag プロパティに入る" .-> TAG
    T -- "mAB / mBA の中のカーブ" --> MK
    ED["IO_ICC_Editor"] -- 継承 --> ICC
    IB["IO_ICC_Bit"] -- 継承 --> BIT["IO_Bit"]
```

タグの中身は、必要になるまでバイト列 (`content`) のままです。mAB / mBA は、中のカーブ (`curv`, `para`) を同じ `makeType()` で作ります。

## ヘッダ (`_header`)

| キー | 内容 |
|---|---|
| `ProfileSize` | プロファイルの大きさ。build で書き直す |
| `CMMType` | 4 バイトの文字列 |
| `ProfileVersion` | `['Major' => .., 'Minor' => ..]`。どちらも 1 バイトの BCD を読んだもの (v4.2.0 は Major:4 Minor:20) |
| `ProfileDeviceClass` / `ColorSpace` / `ConnectionSpace` | 4 バイトの文字列 (`mntr`, `RGB `, `XYZ ` など) |
| `DataTimeCreated` | `['Year', 'Month', 'Day', 'Hours', 'Minutes', 'Seconds']` |
| `acspSignature` / `PrimaryPlatform` | 4 バイトの文字列 |
| `CMMOptions` | Profile flags。`EmbedProfile` (bit 0), `Independently` (bit 1, true なら単独では使えない) の真偽値、`Reserved` (bit 2〜15 を元の位置のまま), `Vendor` (bit 16〜31 を 16 ビットの値で) |
| `DeviceManufacturer` / `DeviceModel` | 32 ビットの整数 |
| `DeviceAttribute` | Device attributes。`ReflectiveOrTransparency` (bit 0), `GlossyOnMatte` (bit 1), `PositiveOrNegative` (bit 2), `ColorOrBlackAndWhite` (bit 3) の真偽値、`Reserved` (bit 4〜31 を元の位置のまま), `Vendor` (bit 32〜63 を 32 ビットの値で) |
| `RenderingIntent` | 0: Perceptual, 1: Relative Colorimetric, 2: Saturation, 3: Absolute Colorimetric |
| `XYZvalueD50` | PCS の白色点 `['X', 'Y', 'Z']` (float) |
| `CreatorID` | 32 ビットの整数 |
| `ProfileID` | Profile ID (MD5、16 バイトのバイト列) |

ビットの番号は値全体の最下位ビットを 0 とする数え方 (ICC の仕様どおり) です。build では全ビットを書き戻します。

## タグ表とタグ

- `_tagTable`: タグ表のエントリ `['Signature' => .., 'Offset' => .., 'Size' => ..]` の配列。parse したときの値で、build では更新しない。
- `_tags`: `IO_ICC_Tag` の配列。タグ表と同じ順。

| `IO_ICC_Tag` のプロパティ | 内容 |
|---|---|
| `signature` | タグのシグネチャ (`desc`, `wtpt`, `A2B0` など) |
| `type` | タグ型 (中身の先頭 4 バイト。`curv`, `XYZ `, `mAB ` など) |
| `content` | 中身のバイト列。`null` にすると build で `tag` から作り直す |
| `tag` | 解釈した中身 (`IO_ICC_Type_*`)。`parseTagContent()` を呼ぶまで `null` |
| `tagInfo` | タグ表のエントリ |
| `_Offset` / `_Size` | 位置と大きさ。build で書いた位置に更新される |

## タグ型

| 型 | クラス | 主なプロパティ |
|---|---|---|
| `curv` | `Curve` | `CurveValues` (FixedArray)。要素 1 個ならガンマ値 (u8Fixed8 の float)、それ以外は 0〜65535 の表 |
| `para` | `PCurve` | `functionType` (0〜4), `params` (FixedArray, float) |
| `XYZ ` | `XYZ` | `xyz` (`['X', 'Y', 'Z']`) |
| `desc` | `Desc` | `ascii`, `unicodeLanguage`, `unicode` (UTF-8 に直したもの), `scriptCode`, `macintosh`。文字列の後ろの NUL の数 (`asciiNulCount` など) を覚えて build で同じ数書く |
| `mluc` | `MLUC` | `records`: `['LangCode', 'CountryCode', 'String' (UTF-8)]` の配列 |
| `text` | `Text` | `text` |
| `sf32` | `SF32` | `values` (float の配列。chad の 3x3 行列など) |
| `sig ` | `Signature` | `signature` (4 バイト) |
| `meas` | `Measure` | `stdObserver`, `nCIEXYZ`, `measureGeometry`, `measureFlare`, `stdIlluminant` |
| `view` | `View` | `xyzIlluminant`, `xyzSurround`, `illuminantType` |
| `mft1` / `mft2` | `MFT1` / `MFT2` | `nInput`, `nOutput`, `nCLUTGridPoints`, `matrix` (9 個), `inputTables`, `clutTable`, `outputTables`, `nInputTableEntries`, `nOutputTableEntries` (mft1 は 256 固定) |
| `mAB ` / `mBA ` | `MFAB` / `MFBA` | `nInput`, `nOutput`, `bCurves`, `matrix` (12 個), `mCurves`, `clut` (`['Grid' => 格子数の配列, 'Precision' => 1 か 2, 'Data' => FixedArray]`), `aCurves`。無い要素は `null` |

数値は ICC の固定小数点を PHP の float にして持ちます。mAB / mBA のカーブは `curv` か `para` のオブジェクトです。

## parse の流れ

1. 128 バイトのヘッダを読む (足りなければ例外)。
2. タグ表を読み、各タグの中身をバイト列のまま `content` に入れる。タグ型は先頭 4 バイトから決める。
3. 中身は解釈しない。`parseTagContent()` (または `dump()`) を呼んだときに、タグ型のクラスで解釈して `tag` に入れる。
   知らないタグ型なら `false` を返し、バイト列のまま残す (`['restrict' => true]` を渡すと例外)。

## build の流れ

1. ヘッダを `_header` から書く。
2. タグ表の場所を空けておき、各タグを 4 バイト境界に揃えて書く。`content` が残っていればそのまま、`null` なら `tag` の `buildContent()` で作る。
3. 中身が同じ (MD5 が同じ) タグは 1 つだけ書き、タグ表から同じ場所を指す (rTRC, gTRC, bTRC が同じカーブのときなど)。
4. ProfileSize を書き直す。バージョン 4 以上なら常に、バージョン 2 なら元に Profile ID があったときだけ、Profile ID を計算して書く (Profile flags, Rendering intent, Profile ID を 0 にした全体の MD5)。

`IO_ICC_Editor::rebuild()` は、解釈できるタグをすべて解釈して `content` を `null` にします。続けて `build()` すると全タグが作り直されます。

# 既知の制限

- バージョンは BCD 2 桁として表示する。v4.2.0 は `Major:4 Minor:20` (iccversion.php では `4.20`) になる。
- Composer で入れた場合、`IO/ICC/Bit.php` はカレントディレクトリの `vendor/autoload.php` を読み、無ければ include_path の `IO/Bit.php` を読む。`vendor/` の無いディレクトリで実行し、include_path にも IO_Bit が無いと読み込みに失敗する。
- `build()` は `_tagTable` と各タグの `tagInfo` を更新しない。build のあとの `dump()` は元の位置と大きさを表示する。
- タグを足す API は無い (書き換えと削除だけ)。
- mluc の `ascii` プロパティは使われていない (常に `null`)。文字列は `records` から読む。
- `iccdiff.php` はヘッダとタグの位置・大きさ・型を比べるが、タグの中身は比べない。Profile ID はバイト列のまま表示する。
- `iccedit.php` で真偽値を書き換えるとき、`false` という文字列は true になる。false にするには `0` を渡す。
- `iccgbr.php` が扱うのは RGB のプロファイルで、rXYZ/gXYZ/bXYZ と rTRC/gTRC/bTRC、3 チャンネルの mft1/mft2 と、A カーブと CLUT を持つ mAB/mBA (A2B0-2, B2A0-2) です。
  それ以外 (RGB 以外のプロファイル、CLUT の無い mAB/mBA など) はエラーで終了する。
- `iccdump.php` の `-d` は受け付けるが、出力は変わらない。
