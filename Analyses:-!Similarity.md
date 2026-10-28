# Similarity section
Use `!Similarity` to generate a section containing a clustered heatmap of the similarity between paths (given by the jaccard index between the features of each path).

In `report.yaml`:
```yaml
- !Similarity
  count_type: Bp
  cluster_method: single
```
where `count_type` can be `Bp`, `Edge` or `Node` (*not* `All`). `cluster_method` signifies the method for clustering paths in the heatmap. It can be one of `single`, `complete`, `average`, `weighted`, `ward`, `centroid` and `median`. The default is `centroid`.

![visualization(23)](https://github.com/user-attachments/assets/7089e4a2-b41c-40a9-ba64-419d4e66667c)

