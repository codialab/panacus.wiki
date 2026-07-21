# RegionalVariation

`!RegionalVariation` shows the diversity of regions in terms of [Hill Numbers](https://en.wikipedia.org/wiki/Diversity_index) (or effective number of features). Using the dropdown in the generated HTML page, one can select one of the first three Hill numbers (richness, Shannon entropy, Simpson index).

```yaml
- !RegionalGrowth
  window_size: 500000
  order: ../my_order.txt
```

`RegionalVariation` **needs** a reference to define the regions. For VCF files this is implicit (as they are always with regards to a reference). However this has to be specified using reference: for GFA files (see [!GFA section](https://github.com/codialab/panacus/wiki/!Gfa-section)).

`window_size` sets the size of the regions that are used. panacus uses non-overlapping windows of the given size for calculating the growth. `order` takes a list of sequence names (each line containing one sequence). This can be used to order the plots in the HTML. E.g. a list like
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

<img width="1247" alt="image" src="https://github.com/user-attachments/assets/0a242549-af64-462d-9c4f-3f31c1836cf2" />
