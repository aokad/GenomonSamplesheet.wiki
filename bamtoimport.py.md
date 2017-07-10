[bam_tofastq]もしくは[fastq]セクションを[bam_import]セクションに変換します

使い方

```
import sys
sys.path.append(os.path.dirname(os.path.abspath(__file__)) + '/GenomonSamplesheet')
import GenomonSamplesheet.bamtoimport
bamtoimport("./samplesheet.csv", "./output.csv", "/path/to/genomon")
```