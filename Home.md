NucFlag is a tool based on [`NucFreq`](https://github.com/mrvollger/NucFreq) that detects regions that may be misassembled.

### Types
* `MISJOIN`
    * Drop in first most common base coverage.
    * Can overlap region with secondary base coverage.
* `COLLAPSE`
    * Collapse with no variants.
* `COLLAPSE_VAR`
    * Collapse with variants. Overlaps region with secondary base coverage.
* `GAP`
    * Gap in alignment. Either due to N's or no reads supported region. 
* `HET`
    * Possible heterozygous site.
    * Secondary bases from read coverage that don't agree with assembly but don't overlap a peak/valley in first most common base coverage.

> [!Note]
> Misassembly calls depend on configuration parameters, thresholds, and assembly coverage. See [Configuration](https://github.com/logsdon-lab/NucFlag/wiki/2.-Configuration) for more information.