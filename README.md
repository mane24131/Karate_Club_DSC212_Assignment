# Karate_Club_DSC212_Assignment
Karate Club Graph
1. Overview

This project uses spectral modularity to find communities in the Karate Club network. At each split, four centrality measures (Degree, Betweenness, Closeness, Clustering) are calculated to see how the role of each node changes as the network is broken into smaller groups.

2. What Was Done

Built the modularity matrix

Used recursive spectral bisection to split the graph

Calculated centrality metrics at every step

Created plots showing how the graph splits over time

Plotted how each node’s centrality changes

Summarized the final communities

3. How the Algorithm Works

Start with the whole graph.

For a community, compute its refined modularity matrix.

Find the leading eigenvector and split nodes by its sign.

If the split improves modularity, repeat on each subgroup.

Stop when no further good splits are possible.

(Based on Newman, 2006; Data from Zachary, 1977.)

4. Results

The graph ended with 5 final communities.

The first split separated the two real historical factions (node 0’s group vs node 33’s group).

Later splits found smaller, tight-knit groups and an isolated node (11).

Betweenness showed the biggest change: the leaders (0 and 33) lost their broker role after the first split.

Conclusion

Community structure strongly affects node importance. As the graph is divided, nodes can shift from global connectors to local leaders. Spectral modularity clearly revealed both the main factions and these changing roles.
