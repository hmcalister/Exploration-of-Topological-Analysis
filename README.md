# Topological Analysis

A brief introduction and exploration of topological analysis of datasets using existing Python tools.

In short, topological analysis looks at exploring the structure of data in high-dimensional space via the shape of the data (shape in a mathematical sense, but the intuitive sense is also reasonable). Alongside the typical approaches of investigating distances and clusters, topological analysis looks for loops, holes, voids, and structure in the data.

### Tools

- [scikit-TDA](https://github.com/scikit-tda): Perhaps the most comprehensive library for topological analysis available in Python. Includes several excellent sub-packages:
    - [ripser](https://github.com/scikit-tda/ripser.py): Compute persistent homology (detection of important topological features such as holes, as well as filtering out features arising from noise/sampling methods), visualize topological diagrams, compute co-chains.
    - [persim](https://github.com/scikit-tda/persim): Everything to do with persistence diagrams.
    - [tadasets](https://github.com/scikit-tda/tadasets): Synthetic topological datasets for easy exploration with the above tools.

### Resources

For more information on topological analysis with the above tools, checkout the [scikit-TDA tutorial](https://docs.scikit-tda.org/en/latest/notebooks/scikit-tda%20Tutorial.html). 

For information on topological analysis more generally, have a look at:
- [Persistent Homology: A Step by Step Introduction for Newcomers](documents/FugacciEtAl2016.pdf)
- [Clustering and Topological Data Analysis: Comparison and Application](documents/CombsBihl2023.pdf)
- [Introduction to Persistent Homology](https://www.youtube.com/watch?v=2PSqWBIrn90)