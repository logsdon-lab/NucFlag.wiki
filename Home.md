NucFlag is a tool based on [`NucFreq`](https://github.com/mrvollger/NucFreq) that detects regions that may be disassembled.

> [!WARNING]
> Wiki is currently in process of updating to `v1.0.0-alpha.1`. See https://github.com/logsdon-lab/NucFlag/pull/54 for more information.

### Types
* `MISJOIN`
    * Drop in first most common base coverage or a coverage gap.
    * This region has minimal to no reads supporting it or is a scaffold. 
    * Can overlap region with secondary base coverage.
* `COLLAPSE`
    * Collapse with no variants.
* `COLLAPSE_VAR`
    * Collapse with variants. Overlaps region with high secondary base coverage.
* `COLLAPSE_OTHER`
    * Region with high het ratio.
* `HET`
    * Possible heterozygous (het) site.
    * Determined by the het ratio, the coverage of the second most common base divided by the first most common base coverage plus the second most common base coverage.

> [!Note]
> Misassembly calls depend on configuration parameters, thresholds, and assembly coverage. See [Configuration](https://github.com/logsdon-lab/NucFlag/wiki/2.-Configuration) for more information.