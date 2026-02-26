NucFlag is a tool based on [`NucFreq`](https://github.com/mrvollger/NucFreq) that detects regions that may be disassembled.

> [!WARNING]
> Wiki is currently in process of updating to `v1.0.0-alpha.x`. See https://github.com/logsdon-lab/NucFlag/pull/54 for more information.

## NucFlag >=v1.0

### Types

|name|desc|requires_fasta|
|-|-|-|
|`misjoin`|Zero read coverage.|false|
|`collapse`|Peak in coverage with intersecting insertion/deletion/mismatch bases with low MAPQ and exceeds set ratio.|false|
|`het_or_mismap`|Peak in mismatches and exceeds set ratio. Either a heterozygous site or mismapping. Default: 0.2 < AF <= 0.5|false|
|`low_quality`|Peak in mismatches and exceeds set ratio. Default: AF > 0.5|false|
|`false_dup`|Falsely duplicated region. MAPQ is zero across **all** reads and is half the expected coverage.|false|
|`deletion`|Peak in deletions and exceeds set ratio. When the number of insertions is greater, the deletion call is prioritized.|false|
|`insertion`|Peak in insertions and exceeds the set ratio. When the number of deletions is greater, the insertion call is prioritized.|false|
|`mismatch`|All reads do not support the reference.|false|
|`softclip`|Peak in softclipped bases and exceeds set ratio.|false|
|`homopolymer`|Is within a homopolymer (1 bp) stretch and exceeds the set ratio of the initial checked call.|true|
|`dinucleotide`|Is within a dinucleotide (2 bp) repeat stretch and exceeds the set ratio of the initial checked call.|true|
|`simple_repeat`|Is within a simple repeat (3-6 bp) stretch and exceeds the set ratio of the initial checked call.|true|
|`other_repeat`|Is within a repeat stretch (7+ bp) and exceeds the set ratio of the initial checked call.|true|
|`scaffold`|Is scaffold (N's).|true|

## NucFlag <v1.0
### Types
|name|desc|
|-|-|
|`MISJOIN`|Drop in the first most common base coverage or a coverage gap. This region has minimal to no reads supporting it or is a scaffold. Can overlap region with secondary base coverage.|
|`COLLAPSE`|Collapse with no variants.|
|`COLLAPSE_VAR`|Collapse with variants. Overlaps region with high secondary base coverage.|
|`COLLAPSE_OTHER`|Region with high het ratio.|
|`HET`|Possible heterozygous (het) site. Determined by the het ratio, the coverage of the second most common base divided by the first most common base coverage plus the second most common base coverage.|

> [!Note]
> Misassembly calls depend on configuration parameters, thresholds, and assembly coverage. See [Configuration](https://github.com/logsdon-lab/NucFlag/wiki/2.-Configuration) for more information.