# K-mer counting programming challenge

## Instructions

1. Create a private GitHub repository based on [this template](https://github.com/<your-org>/kmer-counter-assignment), either on github.com or using the [GitHub CLI](https://cli.github.com/):

   ```bash
   gh repo create kmer-counter-assignment --clone --private --template <your-org>/kmer-counter-assignment
   ```

2. Write a solution to the challenge described below in a language of your choice, as long as it is reasonably common.

3. Once you are finished, either:

   * invite us as collaborators to your private repository, **or**
   * compress your solution and send it by email to **<your submission email>**.

---

## Problem description

### Biological background

DNA sequences are long strings built from just four letters: **A, C, G, T**.

A **k-mer** is a substring of length *k* taken from a DNA sequence.

For example, given `k = 4` and the sequence `ACGTAC`:

```
ACGT, CGTA, GTAC
```

K-mers are a fundamental concept in genomics and are commonly used in tasks such as genome assembly, sequence comparison, and large-scale indexing.
For this exercise, you can treat them simply as sliding windows over strings.

---

### Your task

You are to build a **command-line tool** that:

* Reads DNA sequences from a **FASTA** file
* Counts how often each k-mer occurs across **all sequences**
* Writes the results to a **CSV** file

---

### Input format

The input is a FASTA file, for example:

```
>sequence1
ACGTACGTACGT
>sequence2
TTTACGAC
```

You should assume the following characteristics:

* Many sequences
* Very long sequences (potentially millions of characters)
* Large file sizes (hundreds of MB)
* Sequence lines may be wrapped or unwrapped
* The entire file may **not** fit comfortably in memory

---

### Output format (CSV)

Your program should output a CSV file with the following structure:

```
kmer,count
ACGTA,1023
CGTAC,998
...
```

Requirements:

* Always include a header
* Exactly two columns: `kmer` and `count`
* Each distinct k-mer appears exactly once
* Ordering of rows is up to you (document your choice)

---

### Command-line interface

Your tool should be runnable as:

```bash
kmer-counter --input <path> --k <integer> --output <path>
```

Required flags:

* `--input` — path to the FASTA file
* `--k` — k-mer length
* `--output` — path to the CSV output file

You may add optional flags if you think they improve usability.

---

### Functional requirements

* Count all exact substring matches of length *k*
* Combine counts across all sequences
* Handle large input files efficiently
* Support *k* in the range of **1 to 20**
* Treat DNA as a simple string over **A / C / G / T**
* Define and document your approach to:

  * mixed case (`A` vs `a`)
  * ambiguous characters (e.g. `N`)

---

### Performance requirements

Your solution should be able to process inputs such as:

* A **1GB FASTA file**
* Hundreds of millions of k-mers

With:

* Reasonable memory usage
* Reasonable runtime on a typical laptop

---

## Examples

Given the input file:

```
>sequence1
ACGTAC
```

And `k = 4`, the output should include:

```
kmer,count
ACGT,1
CGTA,1
GTAC,1
```

More example inputs may be found in the `examples/` directory.

---

## Deliverables

Please submit:

* Source code with a clear, maintainable project structure
* A README describing:

  * How to build and run the program
  * Any assumptions made
  * Input and output details

---

## Evaluation criteria

The solution will be evaluated on the following criteria:

* **Correctness**: does the program produce the correct k-mer counts
* **Clarity**: how easy it is to understand and reason about the code
* **Algorithmic complexity**: how performance scales with input size
* **Efficiency**: ability to handle very large FASTA files without excessive memory usage
* **Engineering quality**: structure, documentation, and robustness of the solution
