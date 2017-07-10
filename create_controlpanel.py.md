controlpanelを作成します。

## パラメータ解説

入力データは "samples" と "controls" の2つのdictionary配列

###  samples

samplesはtumorとnormalの組み合わせのオブジェクト配列
以下オブジェクトで構成されていること

`{"sample": name, "person": id}`

personは同一人物で一意な文字列（もしくは数値） 
同一人物のnormalサンプルをcontrolpanelとして使用しないために用いる

例
```
samples = [
    {"sample": SAMPLE01_t, "person": sample01},
    {"sample": SAMPLE02_t, "person": sample02},
    {"sample": SAMPLE03_t, "person": sample03},
]
```

### controls

controlsはノーマルサンプルのオブジェクト配列。

samplesに入っているnormalでも、このリストに入っていないとコントロールパネルとして使用されない。

最低20以上ないとエラー

`{"sample": name, "person": id}`

personはsamplesと同様

例

```
controls = [
     {"sample": SAMPLE01_n, "person": sample01},
     {"sample": SAMPLE02_n, "person": sample02},
     {"sample": SAMPLE03_n, "person": sample03},
 ]
```

### return object

失敗したときはNone

controlpanelは作成したコントールパネル, 
tumor_controlpanelはtumorと作成したリストの対応

例：tumor4サンプルに対して、normal 21サンプル(ペア以外)設定したときの作成例

```
{
  'controlpanel': [
    {'index': 0, 'samples': ['normal1', 'normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18']}, 
    {'index': 1, 'samples': ['normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18', 'normal20']}
  ], 
  'tumor_controlpanel': {'tumor1': 0, 'tumor3': 0, 'tumor2': 1, 'tumor4': 1}
}
```
 
## 使い方

```
import sys
sys.path.append(os.path.dirname(os.path.abspath(__file__)) + '/GenomonSamplesheet')
import GenomonSamplesheet.create_controlpanel
create_controlpanel.create_controlpanel("./samplesheet.csv", "./output.csv", "/path/to/genomon")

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

created = create_controlpanel(input_samples, input_controls)

print created
{
  'controlpanel': [
    {'index': 0, 'samples': ['normal1', 'normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18']}, 
    {'index': 1, 'samples': ['normal3', 'normal5', 'normal7', 'normal9', 'normal11', 'normal13', 'normal15', 'normal17', 'normal19', 'normal21', 'normal2', 'normal4', 'normal6', 'normal8', 'normal10', 'normal12', 'normal14', 'normal16', 'normal18', 'normal20']}
  ], 
  'tumor_controlpanel': {'tumor1': 0, 'tumor3': 0, 'tumor2': 1, 'tumor4': 1}
}

```
