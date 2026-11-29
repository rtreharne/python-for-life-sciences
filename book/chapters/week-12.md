---
title: "Week 12: An omics analysis workflow"
authors:
  - name: Andy Jones
---

# Week 12: An omics analysis workflow

Omics experiments measure thousands of molecules in each sample: every
transcript in RNA-seq, or every detectable protein in proteomics. The
questions are usually simple: are the samples consistent, and which
molecules differ between conditions? But answering them means repeating the
same test thousands of times, correcting for that, and finding plots that
show thousands of results at once.

This week, you will analyse a real yeast proteomics experiment from start to
finish with pandas, scipy, seaborn, and scikit-learn. You will check the
samples with a correlation heatmap and principal component analysis (PCA),
test every protein for a difference, draw a volcano plot, add annotations
from UniProt, draw a clustered heatmap, and ask whether the changed proteins
share biological functions with a Gene Ontology (GO) enrichment test. This
is the workflow you will use on gene expression data in the January
assignment.

## What you will learn

By the end of this chapter, you should be able to:

- tidy and log-transform a table of quantities for statistical analysis
- check the consistency of samples with a correlation heatmap and PCA, and
  report the variance explained by each principal component
- apply a function to every row of a DataFrame, and run a t-test on every
  row at once
- explain why thousands of tests need a false discovery rate (FDR)
  correction, and apply one
- calculate log2 fold changes and draw a volcano plot
- join a table of results to a table of annotations, and explain inner and
  outer joins
- draw a clustered heatmap of row-scaled values with seaborn
- explain what a GO enrichment test asks, and carry one out for one GO term
  with Fisher's exact test.

## Set up your Week 12 folder

Create a `week-12` folder alongside your earlier weekly folders. Keep the
supplied data files unchanged and save each script and output with a new
name:

```text
LIFE733/
└── week-12/
    ├── PXD055983_proteinQuant.tsv
    ├── yeast_uniprot.tsv
    ├── q1.py … q7.py
    ├── q1_log2_tidy.tsv                ← Created in Question 1
    ├── q2_pca_scree.png                ← Created in Question 2
    ├── q3_results.tsv                  ← Created in Question 3
    ├── q4_volcano_pair.png             ← Created in Question 4
    ├── q5_missing_annotations.tsv      ← Created in Question 5
    ├── q6_heatmaps.png                 ← Created in Question 6
    └── q7_go_enrichment.tsv            ← Created in Question 7
```

Download both data files into your `week-12` folder:

- [`PXD055983_proteinQuant.tsv`](/week-12/PXD055983_proteinQuant.tsv)
  (about 0.4 MB): protein quantities, one row per protein and one column per
  sample. It is also
  [on Canvas](https://canvas.liverpool.ac.uk/courses/95131/files/14451760?module_item_id=2725171).
- [`yeast_uniprot.tsv`](/week-12/yeast_uniprot.tsv) (about 3 MB):
  annotations for every protein in the yeast reference proteome, downloaded
  from UniProt.

The
[Week 12 slide deck on Canvas](https://canvas.liverpool.ac.uk/courses/95131/files/14782087?module_item_id=2784628)
is an optional companion.

:::{important} These questions are for your own learning
As in Week 11, these questions are practice and are **not** part of your
portfolio. They are the best preparation for the January assignment, which
uses this workflow on a gene expression dataset.
:::

This chapter needs four packages on top of last week's: `scipy` for the
statistics, `seaborn` for heatmaps and grouped plots, and `scikit-learn` for
PCA. On a University-managed computer, they are included in the Python
common plugins available through **Install University Applications**. On
your own computer, install them with pip, then check that they import:

```bash
python -m pip install pandas numpy scipy matplotlib seaborn scikit-learn
python -c "import pandas, scipy, seaborn, sklearn; print(pandas.__version__, scipy.__version__, seaborn.__version__, sklearn.__version__)"
```

On Windows, use `py` in place of `python` if that is how you run Python.
Note that you install `scikit-learn` but import `sklearn`. The examples were
tested with pandas 2.3 and 3.0, scipy 1.17, seaborn 0.13, scikit-learn 1.8,
and matplotlib 3.10.

:::{note} About this week's videos
The three videos were recorded last year, when this material was Lecture 10.
"Lecture 8" in the videos is now Week 10, and "Lecture 9" is Week 11. The
videos use log10 rather than log2, and download the UniProt file directly
rather than using the supplied copy. Neither changes the results: the
p-values, PCA, and heatmap patterns are the same whichever logarithm you use.
In the first video, I say that the two knockout strains lack two different
genes. In fact, both lack the same gene, *NEW1*, and differ only in the
marker used to delete it, as described below. The page adds some steps that
are not in the videos, such as the volcano plot and the GO enrichment test.
:::

## The experiment

The data come from Müller and colleagues (2026), who studied the yeast
protein New1. When New1 is missing, ribosomes stall and collide on a subset
of mRNAs, which are then destroyed by a quality-control pathway called
no-go decay. As a result, cells make less of some abundant proteins,
including the glycolytic enzymes Pgk1 and Gpm1.

To measure the effect on the whole proteome, the authors compared three yeast
strains, with three biological replicates of each:

- `wt`: the wild-type laboratory strain BY4741
- `KanMX`: BY4741 with the *NEW1* gene replaced by a KanMX cassette, which
  gives resistance to the antibiotic G418
- `Hygromycin`: BY4741 with *NEW1* replaced by an HphMX cassette, which gives
  resistance to hygromycin.

So `KanMX` and `Hygromycin` are two **independent** *new1* deletion strains,
made with different selection markers. This is good experimental design. A
change seen in both knockouts is likely to be caused by losing New1, while a
change seen in only one might come from the marker or from that particular
clone.

Proteins were digested with trypsin and measured by liquid chromatography
with tandem mass spectrometry (LC-MS/MS) on an Orbitrap Astral instrument.
MaxQuant identified the peptides and calculated a label-free quantification
(LFQ) intensity for each protein in each sample. LFQ intensities are already
normalised so that samples can be compared. The raw data are in the PRIDE
archive as [PXD055983](https://www.ebi.ac.uk/pride/archive/projects/PXD055983).

> Müller M, Tittel LS, Petfalski E, Iyer KV, Kraft A-A, Pastore S, Butto T,
> Winz M-L (2026). Yeast elongation factor homolog New1 protects a subset of
> mRNAs from degradation by no-go decay. *Nucleic Acids Research* 54(3),
> gkag047. <https://doi.org/10.1093/nar/gkag047>

## Load and tidy the data

<iframe title="Week 12 part 1: loading the data, t-tests and FDR" width="560" height="315" src="https://www.youtube.com/embed/7IEF57nZZQk" loading="lazy" allow="accelerometer, autoplay, clipboard-write, encrypted-media, gyroscope, picture-in-picture, web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Before any statistics, get the table into a convenient shape: short column
names, samples grouped by condition, and log-transformed values. The file is
tab-separated, and its first column holds UniProt accessions, which make a
good index:

```python
import numpy as np
import pandas as pd

df = pd.read_csv("PXD055983_proteinQuant.tsv", sep="\t", index_col=0)
print(df.shape)

# "LFQ intensity wt_1" -> "wt_1"
df.columns = df.columns.str.replace("LFQ intensity ", "")
# Put the columns in a sensible order: wild type first, grouped by strain.
order = ["wt_1", "wt_2", "wt_3",
         "Hygromycin_1", "Hygromycin_2", "Hygromycin_3",
         "KanMX_1", "KanMX_2", "KanMX_3"]
df = df[order]

# Check for missing values and zeros before taking logs.
print("Missing:", df.isna().sum().sum(), " Zeros:", (df == 0).sum().sum())
df = np.log2(df)

print(df.head(3).round(2))
df.to_csv("log2_tidy.tsv", sep="\t")
```

```text
(3967, 9)
Missing: 0  Zeros: 0
             wt_1   wt_2   wt_3  ...  KanMX_1  KanMX_2  KanMX_3
ProteinIDs                       ...
A5Z2X5      26.44  26.25  26.41  ...    25.70    26.39    26.32
D6VTK4      28.33  28.17  28.24  ...    28.09    28.01    28.24
O13297      27.30  27.44  27.37  ...    27.68    27.75    27.74

[3 rows x 9 columns]
```

This file has already been filtered: every one of the 3,967 proteins was
measured in all nine samples, so there are no missing values to deal with.
Real data are rarely this tidy. Remember the zeros in Week 11.

### Question 1: Summarise the samples

Write `q1.py` to load and tidy the data as above, then:

1. print `describe()` for the log2 table, rounded to two decimal places. Are
   the sample means and medians similar?
2. add a column with the mean log2 intensity of the three wild-type samples,
   and print the five most abundant proteins in wild type
3. save the tidy table as `q1_log2_tidy.tsv`.

## Check the samples before testing

Before looking for differences between strains, check that the samples
behave as expected: replicates of the same strain should be more similar to
each other than to other strains. If one sample is very different from its
replicates, it may have a technical problem, and every later result would be
affected. This step is called **quality control** (QC).

### Correlation between samples

`df.corr()` calculates the Pearson correlation between every pair of columns.
With nine samples, that is a 9 × 9 table, which seaborn's `heatmap` shows
as coloured squares:

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)

# Correlation between every pair of samples (columns).
corr = df.corr()
print(corr.round(3).iloc[:4, :4])

fig, ax = plt.subplots(figsize=(7, 6), layout="constrained")
# annot writes each value in its square.
sns.heatmap(corr, annot=True, fmt=".3f", cmap="viridis", ax=ax)
ax.set_title("Correlation between samples (log2 intensities)")
fig.savefig("sample_correlation.png", dpi=300)
plt.close(fig)
```

```text
               wt_1   wt_2   wt_3  Hygromycin_1
wt_1          1.000  0.991  0.992         0.973
wt_2          0.991  1.000  0.992         0.970
wt_3          0.992  0.992  1.000         0.972
Hygromycin_1  0.973  0.970  0.972         1.000
```

Every correlation is high, because a protein that is abundant in one sample
is abundant in all of them. What matters is the pattern: the wild-type
replicates correlate at about 0.99 with each other and about 0.97 with the
knockouts, and the two knockout strains are as similar to each other as
their own replicates are.

### Principal component analysis

The PCA part of the third video starts at 4:50; the link below starts there.

<iframe title="Week 12 part 3: PCA (from 4:50)" width="560" height="315" src="https://www.youtube.com/embed/sgg8W0Fagn0?start=290" loading="lazy" allow="accelerometer, autoplay, clipboard-write, encrypted-media, gyroscope, picture-in-picture, web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Each sample is described by 3,967 numbers, one per protein: you can think of
it as a point in 3,967-dimensional space. **PCA** finds new axes, called
principal components, that capture as much of the variation between the
samples as possible. The first component (PC1) is the direction in which the
samples differ most, the second (PC2) is the next largest direction at right
angles to PC1, and so on. Plotting the samples on PC1 and PC2 gives a 2D map
in which similar samples are close together.

Three practical points:

- scikit-learn expects **one row per sample**, so transpose the table with
  `.T`.
- `StandardScaler` rescales each protein to a mean of 0 and a standard
  deviation of 1, so that abundant proteins do not dominate just because
  their numbers vary more.
- Always report how much of the variation each component explains. A
  separation along a component that explains 2% of the variance means much
  less than one along a component that explains 50%.

```python
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)

# Samples as rows, proteins as columns, then scale each protein.
scaled = StandardScaler().fit_transform(df.T)
pca = PCA(n_components=2)
scores = pca.fit_transform(scaled)

# Put the results in a DataFrame, with the sample names as the index.
pca_df = pd.DataFrame(scores, index=df.columns, columns=["PC1", "PC2"])
# "Hygromycin_2" -> "Hygromycin"
pca_df["strain"] = pca_df.index.str.split("_").str[0]
print(pca_df.round(1))

# Fraction of the total variance explained by each component.
pc1, pc2 = pca.explained_variance_ratio_ * 100
print(f"PC1 {pc1:.1f}%, PC2 {pc2:.1f}%")

colours = {"wt": "cornflowerblue", "Hygromycin": "firebrick", "KanMX": "seagreen"}
fig, ax = plt.subplots(figsize=(6, 5), layout="constrained")
# hue colours the points by the strain column.
sns.scatterplot(data=pca_df, x="PC1", y="PC2", hue="strain",
                palette=colours, s=100, ax=ax)
ax.set_xlabel(f"PC1 ({pc1:.1f}% of variance)")
ax.set_ylabel(f"PC2 ({pc2:.1f}% of variance)")
ax.set_title("PCA of yeast samples")
fig.savefig("pca.png", dpi=300)
plt.close(fig)
```

```text
                PC1   PC2      strain
wt_1          -60.4   6.1          wt
wt_2          -61.5  -3.0          wt
wt_3          -58.7   2.3          wt
Hygromycin_1   16.9 -11.3  Hygromycin
Hygromycin_2   28.7  31.9  Hygromycin
Hygromycin_3   38.8  45.0  Hygromycin
KanMX_1        23.0 -26.5       KanMX
KanMX_2        39.8  -8.7       KanMX
KanMX_3        33.4 -35.7       KanMX
PC1 46.8%, PC2 14.8%
```

PC1, which explains almost half of the variation, separates wild type (on
the left) from both knockouts (on the right). The three wild-type replicates
sit almost on top of each other. The knockouts overlap on PC1 and are only
partly separated on PC2, which explains much less variation. So the main
effect in this experiment is losing New1, whichever marker was used. The
signs of principal components are arbitrary: your plot may be mirrored, which
does not change its meaning.

This order, QC before statistics, is how you should work in January too. If
a sample sits away from its replicates on a PCA plot, find out why before you
trust any test that includes it.

### Question 2: How many components?

Write `q2.py` to run PCA with `n_components=9` on the scaled data. Print the
percentage of variance explained by each component and the cumulative total
(`numpy.cumsum`). Draw a **scree plot**, a bar chart of the percentage
explained by each component, and save it as `q2_pca_scree.png`. How many
components are needed to explain 80% of the variance? Then repeat the PCA
without `StandardScaler` and compare the PC1 percentage. Which proteins
dominate unscaled PCA, and why?

## Test every protein

To find proteins whose abundance differs between wild type and a knockout,
you could run a t-test on each protein. With 3,967 proteins, that means
3,967 tests, so you need a way to run a function on every row.

### Apply a function to every row

`df.apply(function, axis=1)` calls `function` once for each row, passing the
row as a Series, and collects the results. This is the approach used in the
video:

```python
import pandas as pd
import scipy.stats as st

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)

def wt_vs_hygromycin(row):
    """Return the t-test p-value for one protein."""
    wild_type = row[["wt_1", "wt_2", "wt_3"]]
    knockout = row[["Hygromycin_1", "Hygromycin_2", "Hygromycin_3"]]
    return st.ttest_ind(knockout, wild_type).pvalue

# axis=1: call the function once per row.
df["hyg_p"] = df.apply(wt_vs_hygromycin, axis=1)
print(df["hyg_p"].head(3))
print((df["hyg_p"] < 0.05).sum(), "proteins have p < 0.05")
```

```text
ProteinIDs
A5Z2X5    0.779755
D6VTK4    0.051619
O13297    0.016863
Name: hyg_p, dtype: float64
1774 proteins have p < 0.05
```

`apply` works with any function you write, which makes it useful for
calculations that pandas does not provide. Selecting columns by name inside
the function, rather than by position, means that the function still works
if the column order changes.

### Test all rows at once

Many scipy functions can work on a whole table in one call. `ttest_ind`
takes an `axis` argument: with `axis=1`, it runs one test per row and
returns an array of p-values. This is shorter and much faster than `apply`,
and gives identical results:

```python
import pandas as pd
import scipy.stats as st

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)
wild_type = df[["wt_1", "wt_2", "wt_3"]]
hygromycin = df[["Hygromycin_1", "Hygromycin_2", "Hygromycin_3"]]

# One t-test per row: an array of 3,967 p-values.
result = st.ttest_ind(hygromycin, wild_type, axis=1)
df["hyg_p"] = result.pvalue
print((df["hyg_p"] < 0.05).sum(), "proteins have p < 0.05")
```

```text
1774 proteins have p < 0.05
```

These are Student's t-tests on log2 values, comparing three replicates with
three. The t-test is a reasonable choice for log-transformed proteomics
data. For RNA-seq counts, specialised methods such as DESeq2 or edgeR model
the counts directly. You do not need them for this module.

### Correct for multiple testing

A p-value of 0.05 means that, if a protein did **not** change at all, there
would still be a 5% chance of a result at least this extreme. Test 3,967
unchanged proteins and you expect about 200 to pass p < 0.05 by chance
alone. So with many tests, a list of "significant" proteins at p < 0.05
contains many false positives.

The usual solution in omics is to control the **false discovery rate
(FDR)**: the expected fraction of false positives among the proteins you call
significant. The Benjamini–Hochberg method converts each p-value into an
adjusted p-value, often just called the FDR or q-value. Calling proteins
significant at FDR < 0.05 means that you expect about 5% of that list to be
false positives. scipy provides the method as `false_discovery_control`:

```python
import pandas as pd
import scipy.stats as st

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)
wild_type = df[["wt_1", "wt_2", "wt_3"]]
hygromycin = df[["Hygromycin_1", "Hygromycin_2", "Hygromycin_3"]]

df["hyg_p"] = st.ttest_ind(hygromycin, wild_type, axis=1).pvalue
# Benjamini-Hochberg adjusted p-values.
df["hyg_fdr"] = st.false_discovery_control(df["hyg_p"])

for cutoff in [0.05, 0.01, 0.001]:
    n_p = (df["hyg_p"] < cutoff).sum()
    n_fdr = (df["hyg_fdr"] < cutoff).sum()
    print(f"{cutoff}: p-value {n_p:5d}   FDR {n_fdr:5d}")
```

```text
0.05: p-value  1774   FDR  1190
0.01: p-value  1018   FDR   327
0.001: p-value   360   FDR    27
```

Even after correction, 1,190 proteins differ at FDR < 0.05, almost a third of
the proteome. With very consistent replicates, a t-test can detect tiny
changes. Whether a 5% change matters biologically is a separate question,
which is why the next step also looks at the **size** of each change.

### Question 3: The second knockout

Write `q3.py` to calculate p-values and FDR values for wild type against
**KanMX** as well as against Hygromycin, and save both sets of columns in
`q3_results.tsv`. Then, using FDR < 0.05, count how many proteins are
significant:

1. in the Hygromycin comparison only
2. in the KanMX comparison only
3. in both.

Which knockout affects more proteins? Given the design of the experiment,
which of the three groups would you trust most, and why?

## Volcano plots

A **fold change** measures the size of a difference: knockout divided by
wild type. On a log2 scale, division becomes subtraction, so the **log2 fold
change** is simply the mean log2 value in the knockout minus the mean log2
value in wild type. A log2 fold change of 1 means twice as much, −1 means half
as much, and 0 means no change.

A **volcano plot** shows both the size and the significance of every change:
the log2 fold change on the x axis and −log10 of the p-value on the y axis,
so that the most significant proteins are at the top. Proteins that change a
lot and significantly are in the upper corners.

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import scipy.stats as st

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)
wild_type = df[["wt_1", "wt_2", "wt_3"]]
hygromycin = df[["Hygromycin_1", "Hygromycin_2", "Hygromycin_3"]]

df["hyg_log2fc"] = hygromycin.mean(axis=1) - wild_type.mean(axis=1)
df["hyg_p"] = st.ttest_ind(hygromycin, wild_type, axis=1).pvalue
df["hyg_fdr"] = st.false_discovery_control(df["hyg_p"])

# Changed: FDR < 0.05 and at least two-fold up or down.
up = (df["hyg_fdr"] < 0.05) & (df["hyg_log2fc"] > 1)
down = (df["hyg_fdr"] < 0.05) & (df["hyg_log2fc"] < -1)
other = ~(up | down)
print(up.sum(), "up and", down.sum(), "down")

fig, ax = plt.subplots(figsize=(6, 5), layout="constrained")
x = df["hyg_log2fc"]
y = -np.log10(df["hyg_p"])
ax.scatter(x[other], y[other], s=5, color="lightgrey", label="Not changed")
ax.scatter(x[up], y[up], s=8, color="firebrick", label="Up")
ax.scatter(x[down], y[down], s=8, color="royalblue", label="Down")
# Dashed lines at the fold-change thresholds.
ax.axvline(-1, color="grey", linestyle="--", linewidth=0.8)
ax.axvline(1, color="grey", linestyle="--", linewidth=0.8)
ax.set_xlabel("log2 fold change (Hygromycin / wild type)")
ax.set_ylabel("-log10 p-value")
ax.set_title("new1Δ (HphMX) against wild type")
ax.legend()
fig.savefig("volcano.png", dpi=300)
plt.close(fig)
```

```text
32 up and 91 down
```

Most changed proteins go down in the knockout, as you might expect if New1
protects mRNAs from decay. There is no single correct threshold: FDR < 0.05
and a two-fold change are common choices, but say which you used and why.

:::{tip} Why not draw a horizontal line at FDR = 0.05?
The y axis shows raw p-values, while the significance cut-off is on the FDR.
The FDR is not a simple function of each p-value on its own, so there is no
single height on this axis that matches FDR = 0.05. Colouring the points, as
here, avoids the problem.
:::

### Question 4: Volcano plots for both knockouts

Write `q4.py` to draw the volcano plots for both knockouts side by side
(`plt.subplots(1, 2, sharex=True, sharey=True)`) and save them as
`q4_volcano_pair.png`. Then label four proteins that the paper reports as
reduced in the knockout, using `ax.annotate(name, (x, y))`: Pgk1 (`P00560`),
Gpm1 (`P00950`), and the elongation factors eEF1A (`P02994`) and eEF1Bα
(`P32471`). Look up each protein's log2 fold change and FDR with `.loc`.
Which pass your thresholds? Does that mean the others are unchanged?

## Add annotations from UniProt

<iframe title="Week 12 part 2: concatenating and merging tables" width="560" height="315" src="https://www.youtube.com/embed/GYaNOfWcJd4" loading="lazy" allow="accelerometer, autoplay, clipboard-write, encrypted-media, gyroscope, picture-in-picture, web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Accessions such as `P00560` are precise but not informative. To add gene
names and functions, join your results to a table of annotations. The
supplied `yeast_uniprot.tsv` has one row for each of the 6,067 proteins in
the yeast reference proteome, with the accession in the first column and
columns including `Entry Name`, `Protein names`, `Gene Names (primary)`, and
`Gene Ontology (biological process)`. It was downloaded from the UniProt
website, which the video shows you how to do.

Both tables are indexed by accession, so pandas can line them up by index.
`pd.concat` with `axis=1` places them side by side, as in the video.
`join="inner"` keeps only accessions that are in **both** tables;
`join="outer"`, the default, keeps every accession from either table and
fills the gaps with `NaN`:

```python
import pandas as pd

results = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)
uniprot = pd.read_csv("yeast_uniprot.tsv", sep="\t", index_col=0)
annotations = uniprot[["Entry Name", "Gene Names (primary)", "Protein names"]]

inner = pd.concat([results, annotations], axis=1, join="inner")
outer = pd.concat([results, annotations], axis=1, join="outer")
print("Results:", len(results), " UniProt:", len(annotations))
print("Inner join:", len(inner), " Outer join:", len(outer))

print(inner.loc[["P00560", "P00950"], ["Gene Names (primary)", "Protein names"]])
```

```text
Results: 3967  UniProt: 6067
Inner join: 3951  Outer join: 6083
       Gene Names (primary)                                      Protein names
P00560                 PGK1               Phosphoglycerate kinase (EC 2.7.2.3)
P00950                 GPM1  Phosphoglycerate mutase 1 (PGAM 1) (EC 5.4.2.1...
```

Sixteen accessions in the results are not in the UniProt file, so the inner
join silently drops them. The outer join has 6,083 rows: the 3,967 results,
plus the 2,116 yeast proteins that were not measured. Always compare the row
counts before and after a join, and check what you lost.

pandas has two other ways to combine tables, which you will meet in other
people's code. `results.join(annotations, how="inner")` does the same as
`concat` above. `pd.merge(left, right, on="column")` matches rows on a shared
**column** rather than the index, like a database join.

### Question 5: What did the inner join lose?

Write `q5.py` to find the 16 accessions that are in the results but not in
the UniProt file. One way is an outer join followed by a filter on missing
`Entry Name` values. Another is `results.index.difference(annotations.index)`.
Save their quantities as `q5_missing_annotations.tsv`.

Print the 16 accessions. What do they have in common? Look one up on the
[UniProt website](https://www.uniprot.org) to find out what the ending
means. Then make a new column holding the accession without that ending
(`str.split("-").str[0]`), join on that instead, and check how many proteins
now find an annotation.

## Clustered heatmaps

The first five minutes of this video cover clustered heatmaps; the rest is
the PCA material from earlier.

<iframe title="Week 12 part 3: clustered heatmaps and PCA" width="560" height="315" src="https://www.youtube.com/embed/sgg8W0Fagn0" loading="lazy" allow="accelerometer, autoplay, clipboard-write, encrypted-media, gyroscope, picture-in-picture, web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

A heatmap shows a table of numbers as colours. A **clustered** heatmap also
reorders the rows and columns so that similar ones sit together, and draws
the clustering as a tree (a dendrogram) on each side. It is a standard way to
show the changed genes or proteins from an omics experiment.

Choose two things carefully:

- **which rows**: here, proteins that change at least two-fold with
  FDR < 0.05 in **both** knockouts
- **what to colour**: the raw log2 values are dominated by how abundant each
  protein is, so a very abundant protein looks the same in every sample. To
  show the **pattern** across samples, scale each row to a mean of 0 and a
  standard deviation of 1 (a **z-score**). `clustermap` does this with
  `z_score=0`.

```python
import pandas as pd
import scipy.stats as st
import seaborn as sns

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)
uniprot = pd.read_csv("yeast_uniprot.tsv", sep="\t", index_col=0)
wild_type = df[["wt_1", "wt_2", "wt_3"]]

changed_in_both = pd.Series(True, index=df.index)
for strain in ["Hygromycin", "KanMX"]:
    knockout = df[[f"{strain}_1", f"{strain}_2", f"{strain}_3"]]
    log2fc = knockout.mean(axis=1) - wild_type.mean(axis=1)
    fdr = st.false_discovery_control(st.ttest_ind(knockout, wild_type, axis=1).pvalue)
    changed_in_both &= (fdr < 0.05) & (log2fc.abs() > 1)

changed = df[changed_in_both]
print(len(changed), "proteins change in both knockouts")

# Label rows with gene names; fall back to the accession if there is none.
names = uniprot["Gene Names (primary)"].reindex(changed.index)
labels = names.fillna(pd.Series(changed.index, index=changed.index))

g = sns.clustermap(changed, z_score=0, cmap="vlag", center=0,
                   yticklabels=labels, figsize=(7, 14))
g.ax_heatmap.tick_params(axis="y", labelsize=5)
g.ax_heatmap.set_xlabel("Sample")
g.figure.suptitle("Proteins changed in both new1Δ strains (row z-scores)", y=1.01)
g.savefig("clustered_heatmap.png", dpi=300)
```

```text
101 proteins change in both knockouts
```

`clustermap` makes its own figure, so it does not take an `ax`. It returns a
`ClusterGrid` object, `g`, whose `figure` and `ax_heatmap` attributes give
you the matplotlib objects to adjust. `cmap="vlag"` with `center=0` gives a
**diverging** colour scale: blue below the protein's average, red above, and
white in between.

The columns cluster into wild type and knockouts, as in the PCA. The rows
split into two main blocks: proteins lower in both knockouts, and proteins
higher in both. Read down the gene names in each block. Many in the lower
block start with *ARG*, *MET*, *HIS*, *LYS*, *ADE*, or *ARO*, and many in the
higher block start with *COX* or *QCR*. The next section tests whether that
is more than a coincidence.

### Question 6: The effect of scaling

Write `q6.py` to draw the same heatmap with and without `z_score=0` and save
both, side by side or as two files named `q6_heatmaps*.png`. Describe in a
comment what the unscaled heatmap shows and why it is less useful for
comparing samples. Then draw a third heatmap, with z-scores, of the 40
proteins with the smallest FDR in the Hygromycin comparison. Does it cluster
the samples the same way?

## What do the changed proteins have in common?

Looking for familiar gene names works for a list of 20, but not for a list
of hundreds. The **Gene Ontology** (GO) gives every gene a set of standard
terms describing its biological process, molecular function, and location
in the cell, for example `L-arginine biosynthetic process [GO:0006526]`.
An **enrichment test** asks: is a GO term more common in my list of changed
proteins than I would expect if I had picked the same number of proteins at
random from all the proteins I measured?

The second part of that sentence matters. The comparison is with the
**background**: every protein that could have appeared in the list. Here,
that is the proteins quantified in the experiment, not the whole proteome,
because a protein you never measured could never have been in your list.

For one GO term, the counts form a 2 × 2 table:

| | Has the term | Does not have the term |
|---|---|---|
| **Changed** | a | b |
| **Not changed** | c | d |

**Fisher's exact test** asks whether `a` is larger than expected given the
row and column totals. Here is the test for arginine biosynthesis among the
proteins that go down in both knockouts:

```python
import pandas as pd
import scipy.stats as st

df = pd.read_csv("log2_tidy.tsv", sep="\t", index_col=0)
uniprot = pd.read_csv("yeast_uniprot.tsv", sep="\t", index_col=0)
wild_type = df[["wt_1", "wt_2", "wt_3"]]

down_in_both = pd.Series(True, index=df.index)
for strain in ["Hygromycin", "KanMX"]:
    knockout = df[[f"{strain}_1", f"{strain}_2", f"{strain}_3"]]
    log2fc = knockout.mean(axis=1) - wild_type.mean(axis=1)
    fdr = st.false_discovery_control(st.ttest_ind(knockout, wild_type, axis=1).pvalue)
    down_in_both &= (fdr < 0.05) & (log2fc < -1)

# Background: measured proteins that have at least one GO biological process.
go = uniprot["Gene Ontology (biological process)"].reindex(df.index).dropna()
changed = down_in_both.reindex(go.index)
term = "L-arginine biosynthetic process [GO:0006526]"
has_term = go.str.contains(term, regex=False)

a = (changed & has_term).sum()
b = (changed & ~has_term).sum()
c = (~changed & has_term).sum()
d = (~changed & ~has_term).sum()
print("Background:", len(go), "proteins;", changed.sum(), "changed")
print(f"a={a} b={b} c={c} d={d}")

# alternative="greater": is the term over-represented in the changed list?
result = st.fisher_exact([[a, b], [c, d]], alternative="greater")
expected = has_term.sum() * changed.sum() / len(go)
print(f"Expected by chance: {expected:.2f}  Observed: {a}")
print(f"p = {result.pvalue:.2e}")
```

```text
Background: 3744 proteins; 73 changed
a=6 b=67 c=2 d=3669
Expected by chance: 0.16  Observed: 6
p = 1.21e-09
```

Six of the eight measured arginine-synthesis proteins are in the list of 73,
where you would expect fewer than one by chance. A real enrichment analysis
repeats this test for every GO term, which is another multiple testing
problem, so the p-values need an FDR correction, exactly as for the proteins.

Two cautions about this simple version:

- UniProt lists the most specific terms for each protein. GO terms form a
  hierarchy, so a protein annotated with "L-arginine biosynthetic process"
  also belongs to "amino acid biosynthetic process". Dedicated tools count
  these parent terms too, which this code does not.
- Results depend on the background, the thresholds that define "changed",
  and the version of the annotations, so report all three.

For real analyses, use a dedicated tool such as
[g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) or
[PANTHER](https://www.pantherdb.org/). Both accept a list of gene names and
a background list, handle the GO hierarchy, and apply FDR correction. A
script like the one above is still worth understanding: it is exactly what
those tools calculate for each term.

### Question 7: Test every GO term

Write `q7.py` to extend the example to every GO biological process term:

1. split the semicolon-separated GO column into one row per protein and term.
   `go.str.split("; ").explode()` does this.
2. for each term, count `a`, `b`, `c`, and `d`, and run Fisher's exact test.
   Only test terms with at least three changed proteins.
3. correct the p-values with `false_discovery_control`, and save a table of
   terms with their counts, fold enrichment (`(a / (a + b)) / ((a + c) / N)`,
   where `N` is the background size), p-value, and FDR as
   `q7_go_enrichment.tsv`, sorted by p-value.

Run it for the proteins that go **down** in both knockouts, and again for
those that go **up**. Which processes are enriched in each list? Then paste
both gene lists into g:Profiler, with the measured proteins as a custom
background (choose *Saccharomyces cerevisiae* as the organism), and compare
its results with yours. Can you suggest why amino acid synthesis and
respiration might change when New1 is missing? This is an open question:
the paper does not discuss it.

## Bring the week together

This week, you have carried out a complete differential abundance analysis:

1. **Tidy**: short column names, grouped samples, log2 values.
2. **QC**: sample correlations and PCA, with the variance explained.
3. **Test**: a t-test for every protein, run row-wise.
4. **Correct**: FDR, because thousands of tests produce false positives.
5. **Visualise**: a volcano plot of size against significance.
6. **Annotate**: a join to UniProt, checking what the join drops.
7. **Cluster**: a heatmap of row z-scores for the changed proteins.
8. **Interpret**: GO enrichment against the right background.

Gene expression data from RNA-seq follow the same steps, with three
differences to watch for. Raw values are read **counts**, so they need
normalising for sequencing depth (for example, counts per million) and a
pseudocount before logging, as in `np.log2(cpm + 1)`. Genes with very low
counts in most samples are usually removed before testing. And gene
identifiers vary (Ensembl IDs, gene symbols, RefSeq), so joins to
annotation tables need extra care.

Some practical habits that will help in January:

- Save intermediate tables, such as `log2_tidy.tsv`, so that each script
  does one step and you do not repeat slow calculations.
- Print `shape` after every filter and join.
- Select columns by name, not by position.
- State your thresholds, and the background for any enrichment test.

### Additional resources

- [seaborn tutorial](https://seaborn.pydata.org/tutorial.html) and
  [`clustermap` documentation](https://seaborn.pydata.org/generated/seaborn.clustermap.html)
- [scikit-learn PCA user guide](https://scikit-learn.org/stable/modules/decomposition.html#pca)
- [scipy `false_discovery_control`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.false_discovery_control.html)
- [pandas merge, join, and concatenate](https://pandas.pydata.org/docs/user_guide/merging.html)
- [Gene Ontology: an introduction](https://geneontology.org/docs/ontology-documentation/)
- [Ten simple rules for reproducible computational research](https://doi.org/10.1371/journal.pcbi.1003285) (Sandve and colleagues, *PLOS Computational Biology*, 2013)

## Looking ahead to the January assignment

The January assignment is a mini-project on a gene expression dataset. It
uses everything in Weeks 10 to 12: reading and tidying tables, QC with PCA,
statistics on every gene, volcano plots, clustered heatmaps, and GO
enrichment. Work through this week's questions before you start. Details and
the deadline are on Canvas.
