# Minimum Spanning Tree Blitz solver

Fast exact MST solver in Python 3.13 (standard library only), built for the
make.fun bounty `u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa`.

`main.py` reads the single graph file in `/input`, runs Kruskal's algorithm
with edges packed into single integers for a fast sort and a union-find with
path halving and union by size, and writes the MST total weight (or -1 when
the graph is disconnected) to the matching file in `/output`.
