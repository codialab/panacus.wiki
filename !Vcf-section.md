This section is used to analyze a VCF file.

Required paramters:
- `file`: the VCF file
- `analyses`: see their corresponding wiki pages

Optional parameters:
- `split_haplotypes`: whether to count haplotypes separately (instead of just grouping by sample). Default is false. This requires that ploidy stays the same throughout the VCF file. If the file is not fully genotyped splitting will still work, however, depending on the analysis (e.g. `ordered-histgrowth`) the results might not make so much sense.
- `count_type`: sets the "feature" that panacus uses. One of `Variants` (just number of variants, each variant counts as 1), `AltLength` (length of the alt allele of the variant is counted, if an alt allele is 50bps in length that variant counts for 50bps). Default is `AltLength`.

```yaml
- !Vcf:
  file: ../variants/my_vcf.vcf
  split_haplotypes: false
  count_type: AltLength
  analyses:
    - !Hist
    - !Growth
      coverage: 1,1,2
      quorum: 0,0.9,0
    ... (supports all of the same analyses as !Gfa) 
```