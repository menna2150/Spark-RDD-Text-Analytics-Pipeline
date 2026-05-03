# Spark RDD Text Analytics Pipeline

A PySpark project that uses the low-level **RDD API** to perform word-level
analysis on a text corpus. Built as a hands-on exercise in core Spark
transformations (`map`, `flatMap`, `filter`, `reduceByKey`, `sortBy`,
`distinct`, `reduce`).

## Dataset
A short text file (`data.txt`) containing 10 lines of prose about the modern
"brain-rot" phenomenon (~750 words).

## Pipeline
1. **Load** the text file into an RDD of lines.
2. **Tokenize** lines into words (`flatMap`).
3. **Clean** — lowercase, strip non-alphabetic characters, drop empties.
4. **Count** word frequencies via `map` + `reduceByKey`.
5. **Sort** by frequency descending, alphabetical for ties.
6. **Analyze** word lengths, distinct words, and pattern-based filters.

## Required Outputs
| # | Metric | Value |
|---|--------|-------|
| 1 | Top 20 most frequent words | `the` (28), `a` (25), `of` (19)… |
| 2 | Distinct word count | 401 |
| 3 | Longest word | `stitchedtogether` (16 chars) |
| 4 | Average word length | 5.09 |
| 5 | Words longer than average | 219 distinct |
| 6 | Words starting and ending with same letter | 16 distinct |

## Additional RDDs Demonstrated
- Distinct words sorted in reverse alphabetical order
- `(word, first_letter)` pairs
- Words where first letter == last letter
- `(word, (length, length²))` tuples

## Bonus Analysis
- Letter frequency distribution (top: `e`, `t`, `n`, `o`, `i`)
- Word-length histogram (1–16 characters)

## Requirements
- Python 3.8+
- PySpark 3.x
- Jupyter Notebook

```bash
pip install pyspark jupyter
```

## How to Run
```bash
jupyter notebook Spark_RDD_Text_Analytics_Pipeline.ipynb
```
Run the cells in order. Cell 1 initializes a local `SparkContext`
(`local[*]`), so no cluster setup is needed.

## Project Structure
```
.
├── Spark_RDD_Text_Analytics_Pipeline.ipynb
├── data.txt
└── README.md
```

## Notes
- Tokenization strips non-alphabetic characters from each whitespace-split
  token, which can merge words separated by em-dashes (e.g. "phrases—but" →
  `phrasesbut`). A regex tokenizer (`re.findall(r"[a-zA-Z]+", line)`) would be
  more robust.
- No stopword removal is applied — top frequencies are dominated by common
  English function words.
