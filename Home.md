 # Impact of Indexing Strategies on Query Performance in Relational Databases

## About this Research

_Authors: [Asna Anas (MCA Graduate)](https://github.com/iamnidhikrishna/Impact-of-Indexing-Strategies-on-Query-Performance-in-Relational-Databases/wiki/About-Asna-Anas), [Vismaya R V (MCA Graduate)](https://github.com/iamnidhikrishna/Impact-of-Indexing-Strategies-on-Query-Performance-in-Relational-Databases/wiki/About-Vismaya-R-V), [Nidhi Krishna P V (MCA Scholar)](https://github.com/iamnidhikrishna/Impact-of-Indexing-Strategies-on-Query-Performance-in-Relational-Databases/wiki/About-Nidhi-Krishna-P-V)_
_Guide: [Nimisha](https://github.com/iamnidhikrishna/Impact-of-Indexing-Strategies-on-Query-Performance-in-Relational-Databases/wiki/About-Nimisha)_

A scientific investigation into the impact of database indexing on query performance. This project empirically tests the hypothesis that creating a B-tree index on a non-key column significantly reduces SELECT query execution time.

The study employs a controlled experimental methodology, loading standard datasets (like the Iris dataset) into a relational database (SQLite/PostgreSQL). It compares query performance between indexed and unindexed tables over thousands of iterations. Statistical analysis (using an independent samples t-test in Python) is used to validate the results with a high degree of confidence.

Key Features:

* Hypothesis-Driven: Tests a clear null hypothesis against a measurable alternative.
* Controlled Environment: Scripts for automated dataset loading, index creation, and query execution.
* Rigorous Measurement: Executes queries repeatedly to collect robust performance data.
* Statistical Validation: Uses SciPy for t-tests to determine statistical significance (p < 0.05).
* Extensible Design: Easy to extend for testing different index types, query complexities, and datasets.

Tech Stack: Python, SQLite/PostgreSQL, Pandas, SciPy, Colab Notebook.