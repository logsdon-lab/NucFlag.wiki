
# Configuration

## `--config`
Configuration can be provided in the form of a `toml` file and the `--config` flag.

```bash
nucflag -i test/HG00096_hifi_test.bam -b test/test.bed -c config.toml
```

```toml
[first]
# Min horizontal distance between peaks.
thr_min_peak_horizontal_distance = 1
# Min width of peak to consider.
thr_min_peak_width = 20
# Min horizontal distance between valleys.
thr_min_valley_horizontal_distance = 1
# Min width of valley to consider.
thr_min_valley_width = 10
# Number of std above mean to include peak.
thr_peak_height_std_above = 4
# Number of std below mean to include valley.
thr_valley_height_std_below = 3
# Valleys with coverage below this threshold are considered misjoins.
# If float:
# * ex. 0.1 => Valley where min is less than or equal to 10% of mean
# If int:
# * ex. 2 => Valleys with min below 2
thr_misjoin_valley = 0.1
# Group consecutive positions allowing a maximum gap of x.
# Larger value groups more positions.
valley_group_distance = 500
peak_group_distance = 500

[second]
# Percent threshold of most freq base to allow second most freq base
# 10 * 0.1 = 1 so above 1 is allowed.
thr_min_perc_first = 0.1
# Number of std above mean to include peak.
thr_peak_height_std_above = 3
# Group consecutive positions allowing a maximum gap of x.
# Larger value groups more positions.
group_distance = 30_000
# Min group size.
thr_min_group_size = 5

[gaps]
# Allow gaps up to this length.
thr_max_allowed_gap_size = 1000
```

## `--ignore_regions`

Specific regions can be ignored via a 5-column BED file and the `--ignore_regions` flag.

```bash
nucflag -i NA20847.bam -b region.bed --ignore_regions ignore.bed
```

|contig|start|stop|desc|action|
|-|-|-|-|-|
|all|0|500000|-|ignore:relative|
|all|-500000|0|-|ignore:relative|
|ctg_name|0|500000|-|ignore:absolute|

Two options are posible for `ignore` action.
* `relative`
  * Coordinates will be relative to the full length of the contig and a position of `0` will anchor which side to ignore.

* `absolute`
  * Misassemblies within the bounds of the contig and the coordinates will be ignored.

> Ex. Ignores misasemblies within 500kbp of the edges of all contigs.
```
all	0	500000	pericentromere	ignore:relative
all	-500000	0	pericentromere	ignore:relative
```

> Ex. Ignores misasemblies between 10bp to 50bp on `hap1-0000001`.
```
hap1-0000001	10	50	test	ignore:absolute
```

## `--overlap_regions`
Regions can also be added as tracks via a 5-column BED file and the `--overlap_regions` flag and `plot/ignore` as the action.
```bash
nucflag -i NA20847.bam -b region.bed --overlap_regions NA20847_repeatmasker.bed
```
```
NA20847_rc-chr3_haplotype2-0000105	89882645	89883610	LTR	plot
NA20847_rc-chr3_haplotype2-0000105	89883812	89884058	LTR	plot
NA20847_rc-chr3_haplotype2-0000105	89884065	89884093	Simple_repeat	plot
NA20847_rc-chr3_haplotype2-0000105	89884094	89884130	Simple_repeat	plot
...
```

To set colors for a specific row, add a semicolon and specific either RGB values or a color name:
```
NA20847_rc-chr3_haplotype2-0000105	91342006	93283719	HSat1A	plot:gray
NA20847_rc-chr3_haplotype2-0000105	93283720	93283764	Simple_repeat	plot
NA20847_rc-chr3_haplotype2-0000105	93283768	93283899	HSat1A	plot:gray
NA20847_rc-chr3_haplotype2-0000105	93283918	93284310	HSat1A	plot:gray
NA20847_rc-chr3_haplotype2-0000105	93284411	93284456	Simple_repeat	plot
NA20847_rc-chr3_haplotype2-0000105	93284462	93704128	HSat1A	plot:gray
```

![Overlap Bed](docs/imgs/overlap.png)

To ignore misassemblies in specific sections, the 5th column can be extended with the `ignore:absolute` action.
```
NA20847_rc-chr3_haplotype2-0000105	91342006	93283719	HSat1A	plot:gray,ignore:absolute
NA20847_rc-chr3_haplotype2-0000105	93283720	93283764	Simple_repeat	plot
NA20847_rc-chr3_haplotype2-0000105	93283768	93283899	HSat1A	plot:gray,ignore:absolute
NA20847_rc-chr3_haplotype2-0000105	93283918	93284310	HSat1A	plot:gray,ignore:absolute
NA20847_rc-chr3_haplotype2-0000105	93284411	93284456	Simple_repeat	plot
NA20847_rc-chr3_haplotype2-0000105	93284462	93704128	HSat1A	plot:gray,ignore:absolute
```

![Overlap Ignore Bed](docs/imgs/overlap_ignore.png)
> Here, we ignore misassemblies in HSat1A regions.