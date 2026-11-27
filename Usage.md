[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、ヘッダやタグ型ごとのプロパティは [[設計|Design]]、コマンドで使うときは [[サンプル一覧|Samples]] を見てください。
例は IO_ICC のディレクトリで、`test/` のプロファイルを使って動かしたものです。

## ヘッダとタグを読む

タグの中身は `parseTagContent()` を呼んでから `tag` のプロパティで読みます。知らないタグ型では `false` が返ります。

```php
require_once 'IO/ICC.php';

$icc = new IO_ICC();
$icc->parse(file_get_contents('test/sRGB_v4_ICC_preference.icc'));
$h = $icc->_header;
echo "{$h['ProfileDeviceClass']} {$h['ColorSpace']}-> {$h['ConnectionSpace']}",
     " v{$h['ProfileVersion']['Major']}.{$h['ProfileVersion']['Minor']}", PHP_EOL;
foreach ($icc->_tags as $tag) {
    if ($tag->parseTagContent() === false) {
        echo "{$tag->signature}: (not parsed: {$tag->type})", PHP_EOL;
        continue;
    }
    switch ($tag->type) {
    case 'mluc':
        foreach ($tag->tag->records as $r) {
            echo "{$tag->signature}: {$r['LangCode']}-{$r['CountryCode']} {$r['String']}", PHP_EOL;
        }
        break;
    case 'XYZ ':
        $xyz = $tag->tag->xyz;
        printf("%s: X:%.4f Y:%.4f Z:%.4f\n", $tag->signature, $xyz['X'], $xyz['Y'], $xyz['Z']);
        break;
    case 'mAB ':
    case 'mBA ':
        $t = $tag->tag;
        echo "{$tag->signature}: in:{$t->nInput} out:{$t->nOutput}",
             " grid:", implode("x", $t->clut['Grid']), PHP_EOL;
        break;
    default:
        echo "{$tag->signature}: {$tag->type}", PHP_EOL;
    }
}
```

```
spac RGB -> Lab  v4.20
desc: en-US sRGB v4 ICC preference perceptual intent beta
A2B0: in:3 out:3 grid:17x17x17
A2B1: in:3 out:3 grid:2x2x2
B2A0: in:3 out:3 grid:17x17x17
B2A1: in:3 out:3 grid:2x2x2
rig0: sig 
wtpt: X:0.9642 Y:1.0000 Z:0.8249
cprt: en-US Copyright 2007 International Color Consortium
chad: sf32
```

v2 のプロファイルでは、説明 (desc) は `desc` 型で、文字列は `$tag->tag->ascii` にあります。

## 編集して書き出す

タグの値を変えたら `content` を `null` にします。`build()` でそのタグだけが `tag` から作り直され、ほかのタグは元のバイト列のまま書かれます。
タグの削除は `IO_ICC_Editor` の `deleteTag()` で行います。

```php
require_once 'IO/ICC/Editor.php';

$icc = new IO_ICC_Editor();
$icc->parse(file_get_contents('test/sRGB_IEC61966-2-1_black_scaled.icc'));
foreach ($icc->_tags as $tag) {
    if ($tag->signature === 'desc' && $tag->parseTagContent()) {
        $tag->tag->ascii = 'my sRGB';  // desc の ASCII を変える
        $tag->content = null;          // build で作り直す
    }
}
$icc->deleteTag('vued');                // タグを消す
$icc->_header['RenderingIntent'] = 1;   // ヘッダを変える
$out = $icc->build();

$icc2 = new IO_ICC();
$icc2->parse($out);
echo strlen($out), " ", count($icc2->_tags), " ", $icc2->_header['RenderingIntent'], PHP_EOL;
foreach ($icc2->_tags as $tag) {
    if ($tag->signature === 'desc' && $tag->parseTagContent()) {
        echo $tag->tag->ascii, PHP_EOL;
    }
}
```

```
2876 15 1
my sRGB
```

元は 3048 バイト、16 タグです。ヘッダは常に `_header` から書かれるので、ヘッダだけを変えるときは `content` に触る必要はありません。

## そのまま・全部作り直して書き出す

`build()` は、何も変えなければ元のバイト列のままタグを書きます。`IO_ICC_Editor::rebuild()` のあとに `build()` すると、解釈できるタグをすべて作り直します。
`test/` の 5 つのプロファイルは、どちらでも元と同じバイト列になります (`sample/icccopy.php` と `sample/iccrebuild.php` で確かめられます)。

```php
require_once 'IO/ICC/Editor.php';

$icc = new IO_ICC_Editor();
$icc->parse(file_get_contents('test/sRGB_v4_ICC_preference.icc'));
$icc->rebuild();
file_put_contents('out.icc', $icc->build());
```
