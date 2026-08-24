Welcome to the analysis section. In this overview we present the commands used to run the built in, a description of parameters to customize those pipelines as well as the general structure of data to make your own analysis.

# Command line interface

Here is the main command to run an analysis :

```bash
(Sequential_Fish) python -m analysis <pipeline_name> <path_to_my_working_directory>
```

<pipeline_name> can be one or several of the following : *'distributions'* ,*'density'*, *'pipeline_metrics'*, *'colocalization'* or *'multivariate'* . Alternatively, you can use the *'all'* keyword to run all pipelines sequentialy.

Here is a short presentation of analysis pipelines :  
* [Pipeline metrics](./analysis_data_boards) : Generate two data boards containing general information on your quantification and its quality.
* [Distributions](./analysis_distributions_plot) : Automated generation of basic cell metrics in violin plot for quick insight into your quantification.
* [Density](./analysis_density) : Experimental pipeline exploring composition of cluster found in your data.
* [Colocalization](./analysis_colocalization) : Pipeline exploring pairwise co-localization .
* [Multivariate](./analysis_multivariate.md) : Exploratory multivariate analysis aiming at identifying structure in your data.

# Analysis parameters

# Data structure