Welcome to the analysis section. In this overview we present the commands used to run the built in, a description of parameters to customize those pipelines as well as the general structure of data to make your own analysis.

# Command line interface

Here is the main command to run an analysis :

```bash
(Sequential_Fish) python -m Sequential_Fish analysis <pipeline_name> <path_to_my_working_directory>
```

<pipeline_name> can be one or several of the following : *'distributions'* ,*'density'*, *'pipeline_metrics'*, *'colocalization'* or *'multivariate'* . Alternatively, you can use the *'all'* keyword to run all pipelines sequentialy.

Here is a short presentation of analysis pipelines :  
* [Pipeline metrics](./analysis_data_boards) : Generate two data boards containing general information on your quantification and its quality.
* [Distributions](./analysis_distributions_plot) : Automated generation of basic cell metrics in violin plot for quick insight into your quantification.
* [Density](./analysis_density) : Experimental pipeline exploring composition of cluster found in your data.
* [Colocalization](./analysis_colocalization) : Pipeline exploring pairwise co-localization .
* [Multivariate](./analysis_multivariate.md) : Exploratory multivariate analysis aiming at identifying structure in your data.

While running terminal will only comunicate briefly about modules execution however everything is logged in the *analysis_log.log* file which is placed in the *analysis* folder. You can review it if any errors occur so you can track down the problem or communicate it to the github to ask assistance.

<div align=center>
<img src="illustrations/analysis_overview/analysis_log.png">
</div>

# Analysis parameters

Before executing analysis you can modify a set of user parameters by running the **settings** module and specifying the **analysis** argument.

```bash
(Sequential_Fish) python -m Sequential_Fish settings analysis <path_to_my_working_directory>
```

This command will prompt you with a graphical interface to set up your parameters. Upon validation the settings are stored **inside the working directory** as *JSON* file : *analysis_settings.json*. Keep in mind that ***settings are not general to your Sequential_Fish  installation*** and ***you will have to set them up (or copy the json file) in each working directory***. This is a measure against mixing-up parameters while running several analysis simultaneously.

<div align=center>
<img src="illustrations/settings/analysis_settings_general_tab.png">
</div>  

In this section we will cover the *general* tab of analysis settings other settings will be described in their dedicated pipeline section :

* **Rename rule** (dict) : Dictionary allowing to rename rnas, keys are the current name of a detected rna, values are the new name. Each item is separated by linebreak. Note that the renaming occurs before anything else, so if you use a renamed rna in other parameters **you have to use the new name**.  
> ***Example** : POL2A_1 is renamed POLR2A* is the above screenshot.
* **Filter rna** (list): List of rna to remove from analysis. Rnas must be writen separated with commas : ','.
* **Filter cycle** (dict) : Allow the user to remove specific cycles from analysis. Key is the rna distribution to filter and value is a list of integers indicating cycles to remove.  
> *Example : To remove cycles 1,3 and 5 of distribution A and 4,6 of distribution D I should enter :*  
* **Drift checker** : 
* **Chroma checker** : 
* **Foci rnas** : 
* **Frameon** : 


# Data structure