# Similarity section
Use `!Similarity` to generate a section containing a clustered heatmap of the similarity between paths (given by the jaccard index between the features of each path).

In `report.yaml`:
```yaml
- !Similarity
  count_type: Bp
  cluster_method: single
```
where `count_type` can be `Bp`, `Edge` or `Node` (*not* `All`). `cluster_method` signifies the method for clustering paths in the heatmap. It can be one of `single`, `complete`, `average`, `weighted`, `ward`, `centroid` and `median`. The default is `centroid`.

In the plot you can hover over the squares to see the specific values and involved samples/haplotypes.

**Important**: The similarity analysis does not scale well with the number of samples. If you're using more than 100 samples/haplotypes/groups, the plot may be slow in its generation, the HTML file may get big and the resulting plot may be unreadable.

<img width="991" height="1303" alt="similarity" src="https://github.com/user-attachments/assets/0ed832a7-a074-47f5-857d-c25c21c1e176" />


