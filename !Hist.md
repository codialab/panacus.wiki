# Histogram section
This section adds a histogram to the report that shows the number of nodes/edges/bp that are covered by a specific number of paths/walks/haplotypes/samples.

In `report.yaml`:
```yaml
- !Hist
  count_type: Bp
```
where `count_type` can be `Bp`, `Edge` or `Node`.

![visualization(17)](https://github.com/user-attachments/assets/360fd98a-72b2-42c7-9b0b-74c9c7d91fef)
