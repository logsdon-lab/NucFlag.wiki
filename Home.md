NucFlag is a tool based on [`NucFreq`](https://github.com/mrvollger/NucFreq) that detects regions that may be misassembled.

### Types
* `MISJOIN`
    * Drop in first most common base coverage.
    * Can overlap region with secondary base coverage.
* `COLLAPSE`
    * Collapse with no variants.
* `COLLAPSE_VAR`
    * Collapse with variants. Overlaps region with high secondary base coverage.
* `GAP`
    * Coverage gap. This region has no reads supporting it or is a scaffold.
* `HET`
    * Possible heterozygous (het) site.
    * Determined by the het ratio, the coverage of the second most common base divided by the first most common base coverage plus the second most common base coverage.
* `ERROR`
    * Region with high het ratio.

> [!Note]
> Misassembly calls depend on configuration parameters, thresholds, and assembly coverage. See [Configuration](https://github.com/logsdon-lab/NucFlag/wiki/2.-Configuration) for more information.