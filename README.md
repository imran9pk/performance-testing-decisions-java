# Performance Testing Decisions Dataset

## Overview

This repository provides an empirical dataset derived from multiple open source Java projects that captures method level static metrics together with information about performance testing practices observed in real systems. The dataset is intended to support analysis and interpretation of how performance testing decisions are made in practice, rather than to represent ideal or exhaustive testing strategies.

The data links static code characteristics to performance testing outcomes and enables further inspection of the corresponding source code through references to exact versions of the analyzed repositories.

## Dataset Description

The repository contains two primary CSV files.

### 1. `metrics_combined_all.csv`

The full method-level metrics dataset (`metrics_combined_all.csv`) is provided as a release artifact due to its size and can be downloaded from the GitHub Releases page:

https://github.com/imran9pk/performance-testing-decisions-java/releases

This file contains method level and class level static metrics extracted from Java source code. Each row corresponds to a single method and includes:

#### Method level information, such as

- Method name, scope, type, and size
- Control flow related metrics, for example loops, conditionals, cyclomatic complexity
- Counts of method calls and variable usage
- Indicators of API usage, for example collections, concurrency, I O

#### Class level context, such as

- Class size and structure
- Inheritance and interface information
- Import related characteristics

#### Performance testing labels, including

- Whether the method was performance tested
- Whether the method was directly benchmarked
- The number of benchmarks in which the method appears

The performance testing labels reflect historical developer decisions observed in the analyzed projects and should be interpreted as practical choices made under real world constraints, rather than as optimal or comprehensive testing outcomes.

### 2. `benchmarks_repo_tags.csv`

This file provides the information needed to locate the exact versions of the Java projects used during data collection. For each project, it includes:

- Repository identifiers
- Build and runtime configurations
- Repository tags corresponding to the analyzed code versions

This information allows methods in the dataset to be traced back to their original implementations for direct source code inspection.

## Reference for Static Feature Definitions

The static source code features included in `metrics_combined_all.csv` are defined and described in a dedicated table in our companion paper. For the exact meaning of each feature, along with the grouping into categories, consult **Table 1 (Collected source code features)** in the following article:

- Muhammad Imran, Vittorio Cortellessa, Davide Di Ruscio, Riccardo Rubei, Luca Traini. *Is code coverage of performance tests related to source code features? An empirical study on open-source Java systems.* **Empirical Software Engineering**, 30(6):157, 2025. 

Paper link: https://link.springer.com/article/10.1007/s10664-025-10712-3

## Interpreting Performance Testing Labels

The dataset distinguishes between different forms of performance test coverage.

- A method is considered **directly benchmarked** if it is explicitly invoked by performance test code.
- A method is considered **indirectly benchmarked** if it is executed as part of the internal logic of a directly benchmarked method.

This distinction enables more fine grained analysis of performance testing strategies, including whether benchmarks target specific computational logic directly or operate at a coarser granularity by exercising larger execution paths.

## Role of Static Metrics and Source Code

The static metrics included in the dataset provide an abstract representation of source code characteristics and allow scalable empirical analysis across large systems. However, these metrics do not fully capture implementation details, algorithmic intent, or performance relevant behavior.

For this reason, the dataset is designed to be used in conjunction with direct source code inspection. By examining the actual implementations referenced through repository tags, it is possible to interpret empirical patterns, validate observed performance testing decisions, and reason about their adequacy in light of performance and reliability considerations such as control flow structure, resource usage, and known performance antipatterns.

## Intended Use

The dataset supports evidence based analysis of performance testing practices and is particularly suited for studies that emphasize interpretation, validation, and feedback generation. It is not intended as a benchmark for predictive accuracy or as a ground truth for optimal performance testing decisions.

## Notes

- The repository does not contain the source code of the analyzed projects, it provides the information necessary to retrieve the relevant versions.
- No assumptions are made about the correctness or completeness of the observed performance testing strategies.
- All analyses should account for the historical and contextual nature of the collected data.
