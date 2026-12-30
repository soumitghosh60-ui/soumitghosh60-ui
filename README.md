# Soumit Ghosh

**Biology · Plant variation · Genetics**

I’m preparing to study biology at university. I use Python to explore how plants grow, how traits are inherited and how the way we sample flowers can change what we see.

[Latest study](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/plant-sampling) · [Bio Data Lab](https://github.com/soumitghosh60-ui/bio-data-lab#projects) · [ORCID 0009-0007-3998-7315](https://orcid.org/0009-0007-3998-7315) · [Email me](mailto:soumitg387@gmail.com)

## Can equal species counts still produce a biased classifier?

In a [study of Iris flowers and Flavia leaf images](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/plant-sampling), the models received 19 training examples per species. Selecting only the longer-petalled flowers reduced *Iris virginica* recall from **93.6% to 74.1%** with linear discriminant analysis, even though overall accuracy fell by just 4.88 percentage points.

The pattern varied by species. In Flavia, 14 of 32 species lost at least 10 points of recall when training used the shorter half of each species. Sampling across the full length range kept every species within 10 points of its random-sampling result.

[![Flavia recall losses by training selection rule, using linear discriminant analysis.](https://raw.githubusercontent.com/soumitghosh60-ui/bio-data-lab/main/studies/plant-sampling/recall-loss.svg)](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/plant-sampling)

[Report and methods](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/plant-sampling) · [PDF](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/studies/plant-sampling/Plant-Sampling-Study.pdf) · [বাংলায় ফলাফল](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/studies/plant-sampling/Plant-Sampling-BN.html) · [Code](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/studies/plant-sampling/study.py)

## What happens when short-petalled flowers are left out?

In the Iris dataset, keeping only flowers with petals at least 17 mm long leaves 106 flowers. The correlation between sepal width and petal length is then close to zero (*r* = +0.029).

Seven flowers sit just below that cutoff. **Adding back any three of them makes the correlation negative** in all 35 possible combinations. This is a result about how the sample was selected. It doesn’t establish a biological threshold.

[![Adding one flower restored a negative correlation in 4 of 7 cases, two in 19 of 21 cases, and three in 35 of 35 cases.](https://raw.githubusercontent.com/soumitghosh60-ui/bio-data-lab/main/studies/iris-selection/readmission.svg)](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/iris-selection)

[Read the exploratory report](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/iris-selection) · [Reproduce the analysis](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/studies/iris-selection/iris_selection.py) · [Methods and limitations](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/studies/iris-selection#interpretation-and-limits)

<details>
<summary>Background · Why compare flowers within species?</summary>

Across 150 iris flowers, wider sepals tended to go with shorter petals. When I looked at each species separately, wider sepals tended to go with longer petals in all three groups.

[![Pearson correlation between sepal width and petal length. All 150 flowers combined, −0.43. Within species, setosa +0.18, versicolor +0.56 and virginica +0.40.](assets/iris-correlation.svg)](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/iris_visuals.py)

[Read the analysis](https://github.com/soumitghosh60-ui/bio-data-lab#day-10) · [View the Python code](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/iris_visuals.py)

</details>

## Selected biology projects

**[Plant growth and light](https://github.com/soumitghosh60-ui/bio-data-lab#day-12)**  
Does fertiliser have the same effect in low and high light? In a simulation with 80 seedlings, fertilised plants averaged 0.35 cm taller in low light and 5.95 cm taller in high light than plants without fertiliser.

**[Mendelian inheritance](https://github.com/soumitghosh60-ui/bio-data-lab#day-6)**  
In a simulated two-trait cross, two of the four expected trait combinations were missing from a sample of 16 offspring. With 10,000 offspring, the frequencies came close to Mendel’s 9:3:3:1 ratio.

**[Bioinformatics and sequencing data](https://github.com/soumitghosh60-ui/bio-data-lab/tree/main/bioqc)**  
I built a small Python tool called **bioqc** and [compared its results with FastQC](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/bioqc/real_data_validation.md) on 12,709 reads from one public dataset. It now checks adapter content, duplication, GC and per-base composition, k-mer enrichment and per-tile quality — including where a check is mostly noise at low depth. The [55 tests](https://github.com/soumitghosh60-ui/bio-data-lab/blob/main/bioqc/test_bioqc.py) document how the tool handles edge cases.

## How I study

I use Python, NumPy, pandas, Matplotlib and Seaborn to explore biological questions. In my [lab notebook](https://github.com/soumitghosh60-ui/bio-data-lab), I label simulated data and record what each example can tell me. I also run **Quantum Jogot**, where I share my interest in science.
