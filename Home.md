# GenomonSamplesheet

[GenomonPipeline](https://github.com/Genomon-Project/GenomonPipeline) を使用するために必要なサンプルシートを作成するためのツール群です。

 - create_samplesheet.py..... 本ツールのメインスクリプトです。サンプルシートを作成します
 - create_controlpanel.py.... コントールパネルを作成します
 - bamtoimport.py............ [bam_tofastq]もしくは[fastq]セクションを[bam_import]セクションに変換します
 - generator.py ............. create_samplesheet.pyをコマンドライン実行するためのI/F
 - example/ ................. ダミーデータ

## インストール方法

このリポジトリをダウンロードします。インストールは必要ありません。

必要なもの

 - python 2.7.x
 - numpy
 - pprint

## generator.py

サンプルシートを作成します

### 使い方

```
python generator.py {inputs} {type} {output_file} {option}
```

### パラメータ解説

**inputs** : 入力ファイル。複数ある場合は","区切り

> 入力ファイルには3つのタイプがあります。
> 
> １）メタデータ
> 
> サンプルのパス、およびtumorとnormalのペアを記載したものです。
> tumorとnormalのペア[metadata]セクションに記載します。
> 
> exampleファイルではtemplate_case_new.txtとtemplate_case_control.txtがメタデータに該当します。
> 
> ```
> [bam_tofastq]
> sampleT1	/path/to/sampleT1.bam
> sampleT2	/path/to/sampleT2.bam
> sampleN1	/path/to/sampleN1.bam
> sampleN2	/path/to/sampleN2.bam
> 
> [fastq]
> sampleT6	/path/to/sampleT6.r1.fastq	/path/to/sampleT6.r2.fastq
> sampleT7	/path/to/sampleT7.r1.fastq	/path/to/sampleT7.r2.fastq
> sampleN6	/path/to/sampleN6.r1.fastq	/path/to/sampleN6.r2.fastq
> sampleN7	/path/to/sampleN7.r1.fastq	/path/to/sampleN7.r2.fastq
> 
> [metadata]
>  # sample	paired		person	
> sampleT1	sampleN1	sample1	
> sampleT2	sampleN2	sample2	
> sampleT6	sampleN6	sample6
> sampleT7	sampleN7	sample7
> ```
> 
> ２）過去データ
> 
> 前回、GenomonPipelineを実行したときのサンプルシートです。
> 
> exampleファイルではtemplate_case_prev.txtが過去データに該当します。
> 
> ```
> [bam_import]
> oldT1.1	/path/to/oldT1.bam
> oldT1.2	/path/to/oldT1.2.bam
> oldT1.3	/path/to/oldT1.3.bam
> oldT2	/path/to/oldT2.bam
> 
> [mutation_call]
>  # tumor	paired	list
> oldT1.1	oldN1.1	li1
> oldT2	oldN2	li2
> ```

**type** : "dna" もしくは "rna" を文字列で与えます。

**output_file** : 今回作成したいサンプルシートのパスです。

**options** : 作成オプション

> 詳細は wiki [https://github.com/aokad/GenomonToolkit/wiki](https://github.com/aokad/GenomonToolkit/wiki) 参照
> 
> 主要オプションは以下で、デフォルトはFalse
> 
> ```
> -a, --analysis_normal ノーマルサンプル,None,Noneを作成する
> -e, --enable_nopair   ペアなしを許容する
> -g, --genomon_adapt   genomonのペア（既存のサンプルシート）とmetadataのペアが異なるとき、
>                       Genomonを優先する
> -u, --unpair_is_normal unpairサンプルはノーマルサンプルとみなす(normalとして使用されてい
>                        ればこのフラグに関係なくノーマルとみなす)
> 
> -b path_to_genomon_home, --bam_import path_to_genomon_home 
>                       [fastq],[bam_tofastq] を [bam_import] に変換する。
>                       サンプルシートを再作成しない場合は --bam_import_only オプションを
>                       使用する
> -bonly path_to_genomon_home, --bam_import_only path_to_genomon_home
>                       [fastq],[bam_tofastq] を [bam_import] に変換する。
>                       このオプション使用時は入力ファイルは1つ限定で、サンプルシートを再作
>                       成しない
> ```


## create_samplesheet.py 

サンプルシートを作成します

関数仕様は wiki [https://github.com/aokad/GenomonToolkit/wiki](https://github.com/aokad/GenomonToolkit/wiki) 参照

## create_controlpanel.py

必要なもの

 - python 2.7.x
 - numpy

使い方
pythonスクリプトから関数呼び出しで使用します。

```
 #############
 #  samples
 #############
 # samplesはtumorとnormalの組み合わせのオブジェクト配列
 # 以下オブジェクトで構成されていること
 # {"sample": name, "person": id}
 #
 # personは同一人物で一意な文字列（もしくは数値） 
 # 同一人物のnormalサンプルをcontrolpanelとして使用しないために用いる
 #
 # 例
 # samples = [
 #     {"sample": SAMPLE01_t, "person": sample01},
 #     {"sample": SAMPLE02_t, "person": sample02},
 #     {"sample": SAMPLE03_t, "person": sample03},
 # ]
 
 ##############
 #  controls
 ##############
 # controlsはノーマルサンプルのオブジェクト配列
 # samplesに入っているnormalでも、このリストに入っていないとコントロールパネルとして使用されない
 # 最低20以上ないとエラー
 # {"sample": name, "person": id}
 #
 # personはsamplesと同様
 #
 # 例
 # controls = [
 #     {"sample": SAMPLE01_n, "person": sample01},
 #     {"sample": SAMPLE02_n, "person": sample02},
 #     {"sample": SAMPLE03_n, "person": sample03},
 # ]
 #
 
 #####################
 #  return object
 #####################
 #
 # 失敗したときはNone
 #
 # controlpanelは作成したコントールパネル
 # tumor_controlpanelはtumorと作成したリストの対応
 #
 # 例：tumor4サンプルに対して、normal 21サンプル(ペア以外)設定したときの作成例
 #
 # {
 #   'controlpanel': [
 #     {'index': 0, 'samples': ['normal1', 'normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18']}, 
 #     {'index': 1, 'samples': ['normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18', 'normal20']}
 #   ], 
 #   'tumor_controlpanel': {'tumor1': 0, 'tumor3': 0, 'tumor2': 1, 'tumor4': 1}
 # }
 #

samples = [
    {"sample": tumor1, "person": sample01},
    {"sample": tumor2, "person": sample02},
    {"sample": tumor3, "person": sample03},
    {"sample": tumor4, "person": sample03},
]

controls = [
    {"sample": normal1,  "person": control1 },
    {"sample": normal2,  "person": control2 },
    {"sample": normal3,  "person": control3 },
    {"sample": normal4,  "person": control4 },
    {"sample": normal5,  "person": control5 },
    {"sample": normal6,  "person": control6 },
    {"sample": normal7,  "person": control7 },
    {"sample": normal8,  "person": control8 },
    {"sample": normal9,  "person": control9 },
    {"sample": normal10, "person": control10},
    {"sample": normal11, "person": control11},
    {"sample": normal12, "person": control12},
    {"sample": normal13, "person": control13},
    {"sample": normal14, "person": control14},
    {"sample": normal15, "person": control15},
    {"sample": normal16, "person": control16},
    {"sample": normal17, "person": control17},
    {"sample": normal18, "person": control18},
    {"sample": normal19, "person": control19},
    {"sample": normal20, "person": control20},
    {"sample": normal21, "person": control21},
]

create_controlpanel(input_samples, input_controls)
{
  'controlpanel': [
    {'index': 0, 'samples': ['normal1', 'normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18']}, 
    {'index': 1, 'samples': ['normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18', 'normal20']}
  ], 
  'tumor_controlpanel': {'tumor1': 0, 'tumor3': 0, 'tumor2': 1, 'tumor4': 1}
}

```

## bamtoimport.py

[bam_tofastq]もしくは[fastq]セクションを[bam_import]セクションに変換します

使い方

```
bamtoimport.py {output_file} {sample_sheet} {genomon root path}
```

