# RegionalGrowth section
`!RegionalGrowth` adds a section displaying the pangenome growth per region.

It shows the percentage increase one can expect in a region if the number of haplotypes is set to 2x, 3x or 5x (can be selected between via a dropdown in the HTML)

In `report.yaml`:
```yaml
- !RegionalGrowth
  window_size: 500000
  order: ../my_order.txt
```

`RegionalGrowth` **needs** a reference to define the regions. For VCF files this is implicit (as they are always with regards to a reference). However this has to be specified using `reference:` for GFA files (see [!GFA section](https://github.com/codialab/panacus/wiki/!Gfa-section)).

`window_size` sets the size of the regions that are used. panacus uses non-overlapping windows of the given size for calculating the growth.
`order` takes a list of sequence names (each line containing one sequence). This can be used to order the plots in the HTML. E.g. a list like
```
CHM13#0#chr1
CHM13#0#chr2
CHM13#0#chr3
CHM13#0#chr4
CHM13#0#chr5
CHM13#0#chr6
CHM13#0#chr7
...
```
can be used to order the plots in the order of the chromosomes (instead of the order they appear inside the input file).

<img width="1242" height="213" alt="image" src="https://github.com/user-attachments/assets/114792b3-b73c-4ea3-a9d8-afcc3e0caf92" />
