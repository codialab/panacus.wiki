# RegionalGrowth section
`!RegionalGrowth` adds a section displaying the pangenome growth per region.

It shows the percentage increase one can expect in a region if the number of haplotypes is set to 2x, 3x or 5x (can be selected between via a dropdown in the HTML)

In `report.yaml`:
```yaml
- !RegionalGrowth
  order: ../my_order.txt
  window_size: 500000
  windows: ../my_windows.bed
  normalize_windows: false
```

`RegionalGrowth` **needs** a reference to define the regions. For VCF files this is implicit (as they are always with regards to a reference). However this has to be specified using `reference:` for GFA files (see [!GFA section](https://github.com/codialab/panacus/wiki/!Gfa-section)).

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

`window_size` sets the size of the regions that are used. panacus uses non-overlapping windows of the given size for calculating the growth.

`windows` is an alternative to using `windows_size` (panacus **cannot** use both). With `windows` you can specify a bed-file containing the coordinates of the windows yourself based on the reference. Note that while overlaps work, they slow done processing. Nested windows should be avoided. See also [#107](https://github.com/codialab/panacus/issues/107). Example:
```
chr21	10000000	20000680
chr21	20000000	30000680
chr21	30000000	40000680
chr21	40000000	45290680
```

`normalize_windows` can be used in conjunction with `windows`. It will basically divide all values by the length of its window (`length = end - start`).

<img width="1242" alt="image" src="https://github.com/user-attachments/assets/114792b3-b73c-4ea3-a9d8-afcc3e0caf92" />
