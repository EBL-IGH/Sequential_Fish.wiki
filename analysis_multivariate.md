This section presents multivariate analysis pipelines that can be performed after quantification. **Exploratory routine** is designed to unveil structure in rna expression (single molecule number) and in co-localization. This analysis is based on [*Multivariate Data Analysis*](https://fr.scribd.com/document/876529227/Multivariate-Data-Analysis-Hair-Et-Al-7th-Ed-2010) by *Hair and al.*

# Exploratory analysis

What I call exploratory analysis is usually refered to as indepedent techniques in multivariate analysis. They are designed to find underlying structure in data.  
This pipeline focuses on **Principal component analysis (PCA)** and on **Multiple correspondence analysis (MCA)**. They are analogue techniques that identify structure in data using dimension reduction.  
When looking at indepedent multivariate analysis results keep in mind that the analysis will always yield some sort of structure and should be use as exploratory results to create or investigate hypothesis **not as tools to establish causality relations.** Some indicators are computed to help you assess the relevance of the structures found.

## About indepedent techniques

Multivariate techniques are designed to unveil structural relationship between more than two variates as oposed to direct correlation analysis. To that end we different metrics can be studied (*i.e variance or mean*) through dimension reduction techniques. Dimensions (*RNA*) are grouped to explain metric (*variance*) statistic by a composition of RNA groups. The resulting groups (dimensions) contribute in a different proportion to the global metric, in the case of PCA this is materialised by their **eigenvalue**. For a sample with $N$ rna distributions we should always be able to find $N-1$ dimensions. However it does not mean that they all contribute equally to the variate, most of the time lower eigenvalues dimensions are discarded are they explain noise in the data. There are a few methods to retain an appropriate number of dimension that are detailed below in the [PCA section](#scree-plot).  

Different techniques were designed to explore different aspect of the data. **PCA** technique aims at transforming correlated variables into, new, uncorrelated variables. This variables are named principal components and define dimensions that explain best data variability. PCA relies on normality asumption and on the use of metrics following a scale which makes it improper for co-localization analysis where data is categorical (even binary). **MCA** comes in as an analogue technique compatible with categorical, it is build as an extension of Correspondance Analysis but the interpretation logic of its results is similar to one of PCA results. PCA focuses on explaining data through variance the analogue, in other words it finds the structure that explain the maximum of variance; the analogue value for MCA is called **inertia**. Intertia is a measure of how much co-occurence pattern in the data deviates from independence which makes it an intuitive indicator for co-localization patterns.  

The described methods below are meant to help you find or check patterns in your data using Sequential Fish built-in pipelines.

## RNA expression analysis

In this pipeline we investigate reliationship between single molecule number in cells.

### Correlation matrix

The correlation matrix is formed by computing Pearson's r coefficient to study direct correlation between RNAs. This is not multivariate analysis but it is a preliminary step to dertime if multivariate analysis is relevant. Indeed a dataset explain by direct correlation will yield any underlying structure as statistics will be overly dominated by direct correlations. In such case correlated variates should be grouped beforehand or one should be eliminated.

### Sanity metrics

* Correlation matrix determinant : A correlation matrix determinant close to 0 (*i.e < 10^-5*) will result in mathematical instabilities when running PCA in such a case user should proceed with caution. 

* Bartlett sphericity test : This indicator is a pvalue to test that correlation matrix is the identity matrix in such a case that the null hypothesis is not rejected RNAs expression are perfectly orthogonal and no underlying behavior can be found.

* Kaiser–Meyer–Olkin test (KMO) : This test sample adequacy to be interpreted throught PCA a value below 0.7 reveals critical multicolinearity within sample making dimension reduction inadequate. Sample with KMO > 0.7 are acceptable and >0.8 are interesting to investigate.

### Number of dimension

This plot aims at help you consider which dimensions are relevant for analysis and which contribute mostly to noise. There are three ways of selecting an appropriate number of dimensions for the PCA analysis. First is called **Kaiser criterion** and states that one should retain all dimensions whose eigenvalue is superior to 1. Second is to draw the eigenvalues in an ordinated manner (scree plot) and consider the elbow point of the curve as the threshold for selecting dimensions. Third is to retain as many dimensions as to explain 80% of the data variance this can be visualized in the pie plot.  

During this automated analysis **we use the Kaiser criterion**.

### New dimensions and loadings

PCA yields new orthogonal dimensions explaining a part of total variance. On each of these dimensions rnas contribute differently. The contribution of an rna to a dimension is called **loadings** and is the heart of the analysis. When a group of rnas loads heavily on a dimension it means that part of the sample variance is explained by the group than by the individuals. The ***loadings*** plot allow us to identify the principal components of the new dimensions and thus define and underlying structure of the data.  

The results must be interpreted with caution and be used as guides to create or strengthen hypothesis as they are not proving cause-effects relationship, only structural behavior. What is more every data set will yield an underlying structure even if in poorly correlated data this structure will only explain **noise**.  

Noise can random because your data is poorly correlated and there is no interesting underlying structure to study, or coming from biological processes that are not of interest to you (cell cycle, cell stress...) and inducing a correlated behavior to your sample. To account for biological noise we propose a few extra tools : **partial cross-correlation** and **normalisation using control genes**.

## Co-localization analysis

TODO