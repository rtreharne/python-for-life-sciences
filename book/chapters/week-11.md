---
title: "Week 11: Working with tables in pandas"
authors:
  - name: Andy Jones
---

# Week 11: Working with tables in pandas

Most data in the life sciences arrives as a table: BLAST hits, gene
expression matrices, peptide identifications, variant calls. So far, you have
read tables line by line with `open` and `split`, and stored columns in lists
or numpy arrays. This week, you will use **pandas**, Python's main library for
tabular data. pandas reads a whole file in one line, keeps the column names
with the data, and lets you filter, calculate, summarise, and plot without
writing a loop for every row.

You will work with a real phosphoproteomics dataset: about 15,000
phosphopeptides measured in eight human colorectal cancer cell lines. Next
week, you will use the same skills on a full omics analysis, which is the
kind of analysis you will do in the January assignment.

## What you will learn

By the end of this chapter, you should be able to:

- read CSV and TSV files into a pandas `DataFrame` and check what you have
  loaded
- explain the difference between a `DataFrame`, a `Series`, and an index
- select columns, and select rows by a condition
- use `.loc` to select by label and `.iloc` to select by position
- add calculated columns without writing loops
- recognise missing values, count them, and decide how to handle them
- log-transform intensity data and explain why this helps
- sort a table and summarise groups of rows with `value_counts` and `groupby`
- reshape a table from wide to long format
- plot columns of a `DataFrame` with matplotlib's object-oriented interface.

## Set up your Week 11 folder

Create a `week-11` folder alongside your earlier weekly folders. Keep the
data file unchanged and save each script and output with a new name:

```text
LIFE733/
└── week-11/
    ├── Phosphopeptides.csv
    ├── q1.py … q8.py
    ├── q2_modifications.png            ← Created in Question 2
    ├── q3_tp53bp1_peptides.csv         ← Created in Question 3
    ├── q4_peptides_filtered.csv        ← Created in Question 4
    ├── q5_mass_and_length.png          ← Created in Question 5
    ├── q6_gene_summary.csv             ← Created in Question 6
    ├── q6_top20_genes.png              ← Created in Question 6
    ├── q7_samples_boxplot.png          ← Created in Question 7
    └── q8_peptide_profiles.png         ← Created in Question 8
```

[Download `Phosphopeptides.csv`](/week-11/Phosphopeptides.csv) (about 4 MB)
into your `week-11` folder. It is also
[on Canvas](https://canvas.liverpool.ac.uk/courses/95131/files/14451744?module_item_id=2725165).
Canvas also has
[`Phosphopeptides_small.csv`](https://canvas.liverpool.ac.uk/courses/95131/files/14451738?module_item_id=2725166),
a 383-row subset with the same columns, which is handy for quick experiments.
This page uses the full file throughout, so your numbers will only match the
page if you use `Phosphopeptides.csv`. The
[Week 11 slide deck on Canvas](https://canvas.liverpool.ac.uk/courses/95131/files/14805149?module_item_id=2784626)
is an optional companion.

:::{important} These questions are for your own learning
The Week 11 and Week 12 questions are practice. They are **not** part of your
portfolio, so you do not need to include them in your portfolio ZIP. They
are, however, the best preparation for the January assignment, which uses
these skills on a gene expression dataset.
:::

This chapter needs `pandas`, as well as `matplotlib` and `numpy` from Week
10. On a University-managed computer, they are included in the Python common
plugins available through **Install University Applications**. On your own
computer, install them with pip, then check that they import:

```bash
python -m pip install pandas matplotlib numpy
python -c "import pandas, matplotlib, numpy; print(pandas.__version__, matplotlib.__version__, numpy.__version__)"
```

On Windows, use `py` in place of `python` if that is how you run Python. The
examples were tested with pandas 2.3 and 3.0, matplotlib 3.10, and numpy 2.4.

## Load and inspect a table

<iframe title="Week 11: Load and inspect a table" width="560" height="315" src="https://www.youtube.com/embed/oz5PrfRlNMY" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

By convention, pandas is imported as `pd`. `pd.read_csv` reads a file into a
**DataFrame**: a table with named columns and labelled rows. Always look at
what you have loaded before doing anything else:

```python
import pandas as pd

# Read the whole file. pandas uses the first line as column names.
df = pd.read_csv("Phosphopeptides.csv")

# (rows, columns)
print(df.shape)
# The first five rows. Only some columns fit across the screen.
print(df.head())
# Column names, their data types, and how many values are not missing.
df.info()
```

```text
(14744, 30)
                     Sequence  ...  Intensity SW480_3
0         NLPIMSTASVEIDDALYSR  ...                  0
1  SPVSESVSPVVPDYLPTENGDFLSSK  ...                  0
2           MNSSDEEKQLQLITSLK  ...                  0
3           MNSSDEEKQLQLITSLK  ...                  0
4            SLKSLDPENSETELER  ...                  0

[5 rows x 30 columns]
<class 'pandas.DataFrame'>
RangeIndex: 14744 entries, 0 to 14743
Data columns (total 30 columns):
 #   Column                Non-Null Count  Dtype
---  ------                --------------  -----
 0   Sequence              14744 non-null  str
 1   Modifications         14744 non-null  str
 2   Mass                  14744 non-null  float64
 3   Mass Fractional Part  14744 non-null  float64
 4   Proteins              14744 non-null  str
 5   Gene Names            14679 non-null  str
 6   Protein Names         14519 non-null  str
 7   Intensity CaCo2_1     14744 non-null  int64
 8   Intensity CaCo2_2     14744 non-null  int64
...
 29  Intensity SW480_3     14744 non-null  int64
dtypes: float64(2), int64(23), str(5)
memory usage: 3.4 MB
```

Each row is one peptide, with a particular set of modifications, measured by
mass spectrometry. The columns are:

- `Sequence` and `Modifications`: the peptide and its modifications, for
  example `2 Phospho (STY)` for two phosphorylated serines, threonines, or
  tyrosines
- `Mass`: the peptide mass in daltons
- `Proteins`, `Gene Names`, and `Protein Names`: where the peptide comes from.
  Some peptides match several proteins, separated by `;`
- 23 `Intensity` columns: how much of the peptide was measured in each
  sample. The sample names are the cell line and replicate, for example
  `HCT116_2`. A value of 0 means that the peptide was not detected in that
  sample.

`info` shows that `Gene Names` and `Protein Names` have fewer non-null values
than there are rows: some values are missing. This output is from pandas 3.
pandas 2 prints `object` instead of `str` for text columns, and longer class
names such as `pandas.core.frame.DataFrame`. Both mean the same thing.

`describe` summarises every numeric column. To summarise only some columns,
select them first, as in the next section:

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
# count, mean, standard deviation, minimum, quartiles, and maximum.
print(df[["Mass", "Intensity HCT116_1"]].describe())
```

```text
               Mass  Intensity HCT116_1
count  14744.000000        1.474400e+04
mean    2105.050996        5.691461e+07
std      800.265488        2.990086e+08
min      714.402440        0.000000e+00
25%     1487.537900        0.000000e+00
50%     1962.815950        5.542900e+06
75%     2574.980750        2.591225e+07
max     4592.099900        1.809300e+10
```

The intensity column needs care: at least a quarter of its values are 0, and
the mean is ten times the median because a few peptides are very intense.
Numbers such as `5.691461e+07` are in scientific notation: 5.69 × 10⁷.
You will deal with both problems later in the chapter.

### DataFrames, Series, and the index

A DataFrame is a set of columns that share one **index**: the row labels on
the left of the printout. When you read a file without saying otherwise,
pandas numbers the rows from 0. Each column on its own is a **Series**: a
one-dimensional array of values with the same index.

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")

masses = df["Mass"]
print(type(df))
print(type(masses))
# A Series has values and an index, like a column with row labels.
print(masses.head(3))
# numpy-style calculations work on the whole Series at once.
print(masses.mean(), masses.max())
```

```text
<class 'pandas.DataFrame'>
<class 'pandas.Series'>
0    2173.9967
1    2909.2661
2    2084.9701
Name: Mass, dtype: float64
2105.0509960967174 4592.0999
```

You can also build a Series or DataFrame yourself, which is handy for small
tests. A dictionary of lists becomes a DataFrame, with the keys as column
names:

```python
import pandas as pd

expression = pd.DataFrame(
    {
        "rep1": [45, 123, 567],
        "rep2": [48, 119, 543],
        "function": ["kinase", "kinase", "transporter"],
    },
    index=["BRCA1", "TP53", "EGFR"],
)
print(expression)
# Mean across the two replicate columns for each gene.
print(expression[["rep1", "rep2"]].mean(axis=1))
```

```text
       rep1  rep2     function
BRCA1    45    48       kinase
TP53    123   119       kinase
EGFR    567   543  transporter
BRCA1     46.5
TP53     121.0
EGFR     555.0
dtype: float64
```

:::{tip} Tab-separated files
`read_csv` assumes that values are separated by commas. For tab-separated
files, such as BLAST tabular output (`-outfmt 6`) from Week 8, add
`sep="\t"`. If the file has no header line, also add `header=None` and give
your own column names with `names=[...]`.
:::

### Question 1: Explore the peptide table

Write `q1.py` to load `Phosphopeptides.csv` and print:

1. the number of rows and columns
2. the list of column names (`df.columns`)
3. the number of different peptide sequences (`df["Sequence"].nunique()`),
   and explain in a comment why this is smaller than the number of rows
4. the number of missing values in each column (`df.isna().sum()`)
5. the smallest, mean, and largest peptide mass.

## Select columns and rows

<iframe title="Week 11: Select columns and rows" width="560" height="315" src="https://www.youtube.com/embed/9kHqc3gfccA" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Select columns

Put one column name in square brackets to get a Series. Put a **list** of
names in square brackets to get a smaller DataFrame. Note the double
brackets: the outer pair selects, and the inner pair makes the list.

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")

# One column: a Series.
genes = df["Gene Names"]
# Several columns: a DataFrame.
small = df[["Sequence", "Modifications", "Mass"]]
print(small.head(3))

# Columns whose names contain "Intensity".
intensities = df.filter(like="Intensity")
print(intensities.shape)
```

```text
                     Sequence                          Modifications       Mass
0         NLPIMSTASVEIDDALYSR                          Phospho (STY)  2173.9967
1  SPVSESVSPVVPDYLPTENGDFLSSK                        2 Phospho (STY)  2909.2661
2           MNSSDEEKQLQLITSLK  Acetyl (Protein N-term),Phospho (STY)  2084.9701
(14744, 23)
```

### Select rows with a condition

Comparing a column with a value gives a Series of `True` and `False`, one per
row. Putting that Series in square brackets keeps only the `True` rows. This
is called **boolean indexing**, and it replaces the `if` statement inside a
loop that you would otherwise write:

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")

# True for each peptide heavier than 4000 Da.
is_heavy = df["Mass"] > 4000
print(is_heavy.sum(), "peptides are heavier than 4000 Da")

# Keep only those rows.
heavy = df[is_heavy]
print(heavy[["Sequence", "Mass"]].head(3))

# Combine conditions with & (and) or | (or). Each condition needs brackets.
tp53bp1_heavy = df[(df["Gene Names"] == "TP53BP1") & (df["Mass"] > 3000)]
print(len(tp53bp1_heavy), "TP53BP1 peptides are heavier than 3000 Da")
```

```text
393 peptides are heavier than 4000 Da
                                    Sequence       Mass
15  GPLPSPTAGLEESSGQGPSSPVALLGQVQDFQQSAECQPK  4237.8916
16  GPLPSPTAGLEESSGQGPSSPVALLGQVQDFQQSAECQPK  4157.9253
95      FYSQQNQPNLDTQSGPESLLNSQSPESKPQTPSQTK  4069.8542
12 TP53BP1 peptides are heavier than 3000 Da
```

Some other useful conditions:

| Condition | Meaning |
|---|---|
| `df["Gene Names"] == "TP53BP1"` | equal to |
| `df["Gene Names"] != "TP53BP1"` | not equal to |
| `df["Gene Names"].isin(["AHNAK", "SRRM2"])` | one of a list of values |
| `df["Modifications"].str.contains("Oxidation")` | text contains a string |
| `df["Sequence"].str.startswith("M")` | text starts with a string |
| `df["Gene Names"].isna()` | value is missing |
| `~condition` | not: reverses `True` and `False` |

The `.str` methods apply a string operation to every value in a text column.
A text column with missing values gives a missing result, so for
`str.contains` add `na=False` to treat a missing value as no match.

### Select by label with `.loc` and by position with `.iloc`

Square brackets on their own are for columns and for boolean filters. For
anything more specific, use:

- **`.loc[rows, columns]`**: select by **label**, the index values and column
  names
- **`.iloc[rows, columns]`**: select by **position**, counting from 0, as for
  lists

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")

# Row label 0, two named columns.
print(df.loc[0, ["Sequence", "Gene Names"]])

# Rows at positions 0, 1, 2 and columns at positions 0 and 2.
print(df.iloc[0:3, [0, 2]])

# A condition for the rows and a list of names for the columns.
print(df.loc[df["Mass"] > 4570, ["Sequence", "Mass"]])
```

```text
Sequence      NLPIMSTASVEIDDALYSR
Gene Names                   UBA6
Name: 0, dtype: str
                     Sequence       Mass
0         NLPIMSTASVEIDDALYSR  2173.9967
1  SPVSESVSPVVPDYLPTENGDFLSSK  2909.2661
2           MNSSDEEKQLQLITSLK  2084.9701
                                                Sequence       Mass
4782               SAAGSEKEEEPEDEEEEEEEEEYDEEEEEEDDDRPPK  4573.6022
6512   SPVGSGAPQAAAPAPAAHVAGNPGGDAAPAATGTAAAASLATAAGS...  4586.1675
6620              NAKKEDSDEEEDDDSEEDEEDDEDEDEDEDEIEPAAMK  4591.5434
7427         SQHVNGGVMNGLEQSEEVGQGMPLVSEGDRGSPFQEEEGSALK  4579.0269
9169         GGSGYVNQLSAGYESVDSPTGSENSLTHQSNDTDSSHDPQEEK  4589.8852
9690             VSDTVVEPYNATLSVHQLVENTDETYCIDNEALYDICFR  4592.0999
10362   EGTGQQERESPRPLQLPGAEGPAISDGEEGGGEPGAGGGAAGAAGAGR  4571.9940
13564     SSPINPAQSGSPNHVDSAYFPGSSTSSSSDNDEGSGGATNHISGNK  4584.9175
```

:::{warning} Slices with `.loc` include the end
`df.iloc[0:3]` gives positions 0, 1, and 2, like slicing a list.
`df.loc[0:3]` gives the rows **labelled** 0, 1, 2, **and 3**, because a
label slice includes its end. Use `.iloc` whenever you mean positions.
:::

The index does not have to be numbers. If each row has a unique name, make
that column the index with `set_index`, and then look rows up by name:

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")

# Sequence plus modifications identifies each row uniquely.
df["Peptide_ID"] = df["Sequence"] + "_" + df["Modifications"]
df = df.set_index("Peptide_ID")

# Look up one peptide by its label.
peptide = df.loc["NLPIMSTASVEIDDALYSR_Phospho (STY)"]
print(peptide["Gene Names"], peptide["Mass"])
```

```text
UBA6 2173.9967
```

### Question 2: Count modifications

Write `q2.py` to answer the following with `value_counts` and boolean
indexing:

1. `df["Modifications"].value_counts()` counts each kind of modification.
   Print the five most common. How many peptides are `Unmodified`?
2. How many peptides have an oxidised methionine (`Oxidation (M)`)?
3. How many peptides contain "Phospho" at all? What fraction of the table is
   that?
4. Make a bar chart of the ten most common modifications with
   `ax.barh(counts.index, counts.values)`, where `counts` holds the top ten.
   Save it as `q2_modifications.png`.

### Question 3: Look up one protein

Write `q3.py` to select every peptide from the gene `TP53BP1`, which codes
for a DNA damage response protein. Keep only the columns `Sequence`,
`Modifications`, and `Mass`, sort the peptides from heaviest to lightest
with `sort_values("Mass", ascending=False)`, print them, and save them as
`q3_tp53bp1_peptides.csv` with `to_csv(..., index=False)`. Then use `.iloc`
to print the heaviest peptide's sequence only.

## Add columns and handle missing values

<iframe title="Week 11: New columns, missing values, and log transforms" width="560" height="315" src="https://www.youtube.com/embed/AhD59prS8cA" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Calculate new columns

Assigning to a new column name adds a column. The calculation is applied to
every row at once, with no loop:

```python
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")

# Text operations work on the whole column through .str.
df["Length"] = df["Sequence"].str.len()
# Arithmetic works on whole columns too.
df["Mass_per_residue"] = df["Mass"] / df["Length"]

print(df[["Sequence", "Length", "Mass_per_residue"]].head(3))
```

```text
                     Sequence  Length  Mass_per_residue
0         NLPIMSTASVEIDDALYSR      19        114.420879
1  SPVSESVSPVVPDYLPTENGDFLSSK      26        111.894850
2           MNSSDEEKQLQLITSLK      17        122.645300
```

### Zeros that mean "not detected"

In this file, an intensity of 0 does not mean that a peptide is absent. It
means that the instrument did not detect it in that sample: it may have been
there, below the detection limit. If you average the zeros with the real
measurements, you drag the mean down for every peptide that was missed in
some samples. Mass spectrometry and RNA-seq data are both full of values like
this, so it is worth getting into the habit of checking.

pandas marks missing values as `NaN` (not a number). Most pandas
calculations, such as `mean`, skip `NaN` values. So replace the zeros with
`NaN` before averaging:

```python
import numpy as np
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
intensities = df.filter(like="Intensity")

# Turn 0 into NaN, so that calculations skip it.
measured = intensities.replace(0, np.nan)

# axis=1 calculates across the columns: one value per peptide (row).
df["n_detected"] = measured.notna().sum(axis=1)
df["mean_with_zeros"] = intensities.mean(axis=1)
df["mean_intensity"] = measured.mean(axis=1)

print(df[["Sequence", "n_detected", "mean_with_zeros", "mean_intensity"]].head(3))
```

```text
                     Sequence  n_detected  mean_with_zeros  mean_intensity
0         NLPIMSTASVEIDDALYSR           7     1.146447e+06    3.766899e+06
1  SPVSESVSPVVPDYLPTENGDFLSSK           8     1.292109e+06    3.714812e+06
2           MNSSDEEKQLQLITSLK          14     1.683168e+06    2.765204e+06
```

For the first peptide, which was detected in only 7 of the 23 samples,
including the zeros underestimates its mean intensity more than three-fold.

What you do about missing values depends on the question. Common choices
are to:

- keep only rows measured in enough samples, for example
  `df[df["n_detected"] >= 12]`
- drop every row with any missing value, with `dropna()`
- fill missing values with a chosen number, with `fillna(value)`. This is
  called **imputation**, and the value you choose affects your results.

### Log-transform intensities

Intensities and gene expression values are strongly **skewed**: most values
are modest, and a few are huge. On a linear scale, the large values dominate
plots and averages. Taking logarithms makes the distribution roughly
symmetrical, and turns fold changes into differences: a two-fold increase is
+1 on a log2 scale, whatever the starting value. Omics analyses usually use
log2.

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
measured = df.filter(like="Intensity").replace(0, np.nan)
df["mean_intensity"] = measured.mean(axis=1)
# np.log2 works on a whole column. NaN stays NaN.
df["log2_mean_intensity"] = np.log2(df["mean_intensity"])

fig, axs = plt.subplots(1, 2, figsize=(10, 4), layout="constrained")
# dropna() removes peptides that were never detected.
axs[0].hist(df["mean_intensity"].dropna(), bins=50)
axs[0].set(xlabel="Mean intensity", ylabel="Number of peptides", title="Linear scale")
axs[1].hist(df["log2_mean_intensity"].dropna(), bins=50)
axs[1].set(xlabel="log2(mean intensity)", title="Log2 scale")
fig.savefig("intensity_histograms.png", dpi=300)
plt.close(fig)
```

The left panel is a single tall bar next to the y axis, with a long, almost
invisible tail. The right panel shows the shape of the distribution clearly.

:::{note} Zeros and logarithms
`np.log2(0)` is minus infinity, which breaks plots and statistics. Either
remove zeros first, as above, or add a small **pseudocount** before taking
logs, for example `np.log2(counts + 1)`. You will see the pseudocount
approach often with RNA-seq read counts.
:::

### Sort and save

`sort_values` sorts by one or more columns, and `to_csv` writes the table
back to a file. Use `index=False` unless the index holds useful labels:

```python
import numpy as np
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
measured = df.filter(like="Intensity").replace(0, np.nan)
df["n_detected"] = measured.notna().sum(axis=1)
df["log2_mean_intensity"] = np.log2(measured.mean(axis=1))

# Keep peptides detected in every sample, then sort, most intense first.
everywhere = df[df["n_detected"] == 23]
everywhere = everywhere.sort_values("log2_mean_intensity", ascending=False)
print(len(everywhere), "peptides were detected in all 23 samples")
print(everywhere[["Sequence", "Gene Names", "log2_mean_intensity"]].head(3))

everywhere.to_csv("detected_everywhere.csv", index=False)
```

```text
2284 peptides were detected in all 23 samples
               Sequence          Gene Names  log2_mean_intensity
9646  IEDVGSDEEDDSGKDKK  HSP90AB2P;HSP90AB1            33.290068
7983         RRSPSPYYSR         TRA2B;TRA2A            32.814399
6757       ASGVAVSDGVIK                CFL1            32.718816
```

To sort by more than one column, pass lists:
`df.sort_values(["Gene Names", "Mass"], ascending=[True, False])`.

### Question 4: Filter and save a clean table

Write `q4.py` to:

1. add the columns `Length`, `n_detected`, `mean_intensity`, and
   `log2_mean_intensity`, as above
2. keep only peptides detected in at least half of the samples (12 or more)
   that contain at least one phosphorylation
3. print how many peptides remain and the five longest
4. save the result as `q4_peptides_filtered.csv`, without the index.

### Question 5: Linear and log scales

Write `q5.py` to make a figure with two panels side by side. On the left,
plot a histogram of `Mass`. On the right, plot a scatter plot of `Length`
(x) against `log2_mean_intensity` (y), with small, semi-transparent points
(`s=5, alpha=0.3`). Label every axis and save it as
`q5_mass_and_length.png`. In a comment, say whether longer peptides
tend to be more or less intense, and whether the relationship looks strong.

## Summarise groups of rows

<iframe title="Week 11: Summarise and reshape" width="560" height="315" src="https://www.youtube.com/embed/OpjSseWIYKs" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Many peptides come from the same protein. To summarise by protein, use
`groupby`: it splits the rows into groups that share a value, calculates
something for each group, and combines the results into a new table.
`agg` names each new column and says which column and function to use:

```python
import numpy as np
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
df["mean_intensity"] = df.filter(like="Intensity").replace(0, np.nan).mean(axis=1)

# One row per gene: the number of peptides and their summed intensity.
genes = df.groupby("Gene Names").agg(
    n_peptides=("Sequence", "size"),
    total_intensity=("mean_intensity", "sum"),
    mean_mass=("Mass", "mean"),
)
genes = genes.sort_values("n_peptides", ascending=False)
print(genes.head())
```

```text
            n_peptides  total_intensity    mean_mass
Gene Names
SRRM2              181     3.409122e+10  1858.114462
AHNAK               68     4.022288e+09  1893.129406
TP53BP1             63     1.878810e+09  2441.039384
MAP1B               52     1.795814e+09  2346.446079
TJP2                52     4.421048e+09  2199.705232
```

The group names become the index of the result. SRRM2, a large splicing
protein with many serine-rich regions, has by far the most phosphopeptides.
Common functions for `agg` include `"size"`, `"count"` (non-missing values),
`"sum"`, `"mean"`, `"median"`, `"min"`, `"max"`, and `"std"`.

`value_counts`, which you used in Question 2, is a quick way to count the
rows in each group of one column.

### Question 6: Protein-level summary

Write `q6.py` to group the peptides by `Gene Names` and calculate, for each
gene, the number of peptides, the median `Mass`, and the summed mean
intensity. Sort the genes by summed intensity, save the table as
`q6_gene_summary.csv` (keep the index this time, because it holds the gene
names), and plot a horizontal bar chart of the 20 most intense genes with
`ax.barh`. Plot log2 of the summed intensity, and save the chart as
`q6_top20_genes.png`. Do the most intense genes also have the most
peptides?

## Reshape a table from wide to long

The intensity table is in **wide** format: one row per peptide and one
column per sample. That is convenient for calculating across a row. To
compare samples or cell lines, it is easier to use **long** format: one row
per measurement, with columns saying which peptide, which sample, and what
value. Plotting libraries such as seaborn, which you will use next week,
expect long format.

`melt` converts wide to long. `id_vars` lists the columns to keep as they
are, and every other column is stacked into two new columns:

```python
import numpy as np
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
intensity_columns = list(df.filter(like="Intensity").columns)

long = df.melt(
    id_vars=["Sequence", "Modifications"],
    value_vars=intensity_columns,
    var_name="sample",
    value_name="intensity",
)
# "Intensity HCT116_2" -> "HCT116_2" -> "HCT116"
long["sample"] = long["sample"].str.replace("Intensity ", "")
long["cell_line"] = long["sample"].str.split("_").str[0]
long["log2_intensity"] = np.log2(long["intensity"].replace(0, np.nan))

print(long.shape)
print(long[["sample", "cell_line", "log2_intensity"]].head(3))

# Detected peptides per cell line, averaged over its replicates.
detected = long.dropna(subset="log2_intensity")
per_sample = detected.groupby(["cell_line", "sample"]).size()
print(per_sample.groupby("cell_line").mean().round(0))
```

```text
(339112, 6)
    sample cell_line  log2_intensity
0  CaCo2_1     CaCo2             NaN
1  CaCo2_1     CaCo2        21.22964
2  CaCo2_1     CaCo2             NaN
cell_line
CaCo2      8572.0
Colo205    8535.0
DLD1       8450.0
HCT116     8359.0
HT29       8247.0
RKO        8217.0
SW1398     8391.0
SW480      8521.0
dtype: float64
```

The long table has 14,744 × 23 = 339,112 rows. Each cell line has about
8,200 to 8,600 detected peptides per sample. Notice that the cell line was
hidden inside the column names. In your own work, keep information such as
condition, replicate, and batch in a separate **sample table**, or in
consistent column names, so that you can extract it like this.
`pivot_table` turns a long table back into a wide one.

### Question 7: Compare the samples

Write `q7.py` to make the long table above and then:

1. count the detected peptides in each sample, and print the samples with the
   fewest and most detections
2. calculate the median `log2_intensity` of each sample
3. draw a box plot with one box per sample of the detected
   `log2_intensity` values. Collect one array per sample in a list (a loop
   over `long["sample"].unique()` is fine here), then pass the list to
   `ax.boxplot` and label the x ticks with the sample names, rotated 90°.
   Save it as `q7_samples_boxplot.png`.

Are the medians similar? Comparisons between samples assume that they were
measured on a similar scale. If one sample's values are all shifted up or
down, for example because more material was loaded, you need to **normalise**
the samples before comparing them. Checking this is the first step in
**quality control**, which you will continue next week.

## Plot rows of a DataFrame

`.iloc` and `.loc` return numbers that you can pass straight to matplotlib.
Here is the intensity profile of one peptide across all samples:

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

df = pd.read_csv("Phosphopeptides.csv")
intensities = df.filter(like="Intensity")
# Use the shorter sample names as column labels.
intensities.columns = intensities.columns.str.replace("Intensity ", "")
log2_values = np.log2(intensities.replace(0, np.nan))

row = 17
# Plot at x = 0, 1, 2 ... and label those positions with the sample names.
positions = range(len(log2_values.columns))
fig, ax = plt.subplots(figsize=(8, 4), layout="constrained")
ax.plot(positions, log2_values.iloc[row], "o-")
ax.set_xticks(positions, log2_values.columns)
ax.set_title(df.loc[row, "Sequence"] + " (" + df.loc[row, "Gene Names"] + ")")
ax.set_ylabel("log2 intensity")
# Rotate the sample names so that they do not overlap.
ax.tick_params(axis="x", labelrotation=90)
fig.savefig("one_peptide_profile.png", dpi=300)
plt.close(fig)
```

This peptide, from PLEKHG3, was detected in 18 of the 23 samples. Gaps in the
line are the samples where it was not detected. Leaving them as gaps, rather
than plotting zeros, is honest about what was measured. Plotting at numbered
positions and then labelling them, as you did for box plots in Week 10,
makes sure that every sample gets a tick, even if its value is missing.

### Question 8: A grid of peptide profiles

Write `q8.py` to plot the intensity profiles of six peptides from the gene
`AHNAK` in a grid of 3 rows and 2 columns (`plt.subplots(3, 2, ...)`), one
peptide per panel. Use the peptide sequence as each panel's title, share the
y axis between panels (`sharey=True`), and rotate the sample labels. Save it
as `q8_peptide_profiles.png`. Hint: select the AHNAK rows first, then loop
over `axs.flat` and the first six rows together with `zip`.

## Bring the week together

This week, you have:

- read a table with `read_csv` and checked it with `shape`, `head`, `info`,
  and `describe`
- selected columns with square brackets, rows with conditions, and both with
  `.loc` and `.iloc`
- added columns calculated on whole columns at once
- found missing values hiding as zeros and handled them with `NaN`
- log-transformed skewed intensity data
- summarised groups of rows with `value_counts` and `groupby`
- reshaped a table from wide to long format and compared samples.

If you find yourself writing `for i in range(len(df))`, stop and look for a
column operation, a condition, or a `groupby` instead. They are shorter,
faster, and easier to read.

Some common mistakes to watch for:

- `df["A", "B"]` should be `df[["A", "B"]]` to select two columns.
- Column names are case-sensitive, and some contain spaces. Print
  `df.columns` if you get a `KeyError`.
- Conditions joined with `&` or `|` each need their own brackets.
- After filtering, the index keeps its original labels, so it may not run
  0, 1, 2, and so on. Use `.iloc` for positions, or `reset_index(drop=True)`.
- To change values in some rows only, use `.loc` with a condition, for
  example `df.loc[df["Mass"] > 4000, "heavy"] = True`. Assigning to a
  filtered copy, as in `df[df["Mass"] > 4000]["heavy"] = True`, does not
  change `df`.

### Additional resources

- [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
- [pandas getting started tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html)
- [pandas cheat sheet](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf)
- [Indexing and selecting data](https://pandas.pydata.org/docs/user_guide/indexing.html)
- [Group by: split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html)

## Looking ahead

Next week, you will apply these skills to a complete omics analysis of a
yeast proteomics experiment: quality control with PCA, a statistical test on
every protein, volcano plots, clustered heatmaps, and a first look at Gene
Ontology enrichment. The January assignment uses the same workflow on gene
expression data, so make sure you are comfortable with this week's material
first.
