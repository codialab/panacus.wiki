# NodeDistribution section
The `!NodeDistribution` section contains a plot that displays the number of nodes for each coverage (how many paths does a node appear in?)-length combination. Nodes are binned into hexagons and the color of a hexagon signifies the number of nodes in this bin.

In `report.yaml`:
```yaml
- !NodeDistribution
```

To find out which nodes are contained in a bin, select a hexagon (select multiple by holding SHIFT) and press the `Download list of nodes` button in the report.

![visualization(22)](https://github.com/user-attachments/assets/6e652992-52cc-4da6-8566-74f614d85bdb)
