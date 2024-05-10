Welcome to the Master_Project wiki!

# Method

## autoscaling.R
The purpose of this R Studio code is to autoscale normalized data sets, as well as to remove metabolites with a variance below a certain threshold. The input to this script are tsv-files of normalized data sets, and the output is processed tsv-files with autoscaling and low-variance metabolites removed, as a pre-processing step for the next script which are saved and documented for next part of the method. Packages used inside this script include readr.

### readr
The purpose of including this package in the script is to be able to read the tsv-files included as input in this part of the code. The purpose of this package is to be able to read and write files, more specifically, CSV- and TSV-files. 

## Testing_PCA_for_each_dataset.R
The purpose of this R Studio code is to create PCA plots on the previously autoscaled data sets. The input to this script is autoscaled data sets with low-variance metabolites removed, ensuring that the PCA plots are created from data sets with low noise. The output from this part of the method are several PCA plots used in the decision of removal of samples. The purpose of creating PCA plots is to analyze if any outliers exist in the data and to be able to remove them if necessary. The script includes the creation of PCA plots from several different aspects, such as plotting after year when samples have been gathered, plotting after subgroup, as well as plotting after if the samples derive from early or late time points. Packages inside this script include readr, mixOmics.

### readr
See readr-description in the section "autoscaling.R"

### mixOmics
The purpose of using mixOmics in this script is to be able to run PCA on the pre-processed data sets. The main purpose of the mixOmics package is to be able to deploy multivariate analysis, such as PCA, PLS-DA, as well as for integration of different omics data.

## Info_adding_complementing.R
The purpose of this R studio code is to make the different files used in the next step of the method, compatible to each other. To make them so, the structure of files are corrected to be the same as each other. Titles in the data are also manipulated to correlate well to each other. The input to this script are the autoscaled data sets from autoscaling.R, and the output is tsv-files with well correlating information to each other to be able to implement them together in the DIABLO pipeline. Packages used inside this script include stringr and dplyr.

### stringr
The purpose of stringr, and the purpose to why it is included in this script, is to be able to manipulate strings. For example is the function str_trim() used to remove white space in different fields of the read data.

### dplyr
The purpose of dplyr, and the purpose to why it is included in this script, is to be able to manipulate data. This package is commonly used to be able to solve manipulation challenges in R Studio. This package is used in the script, for example, through the function select(), where it is used to rearrange the order of columns in the data.

## DIABLO_pipeline.R
The purpose of this R Studio code is to create the main pipeline of this project. 

### readr

### mixOmics

## Prepare_data_for_mummichog.R
The purpose of this script is to take information from different files, such as annotation files which include mz-values and retention time, together with pre-processed files which include the autoscaled values for all metabolites and samples. The reason for the gathering of information is to be able to create tab-separated txt-files which are structured in a specific way necessary for utilization of the mummichog software later in the method. Packages used in this script includes dplyr and readr.

### dplyr

### readr

## Complement_to_mummichog_regulation.R














