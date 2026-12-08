**Title and Purpose**
This project investigates whether expression of a given gene responds to loss of TP53 in human cancer. This analysis focuses on a comparison of the expression of DDB2 in pancreatic adenocarcinoma (PAAD) between normal tissue, wild-type and TP53-mutant tumours. 


**How to Run the Program:**
Open each notebook in Colab and run the setup cell first to download the patient data and install relevant packages (such as pandas, numpy and matplotlib). Execute every subsequent cell to run functions individually.


**Inputs and Outputs:**
The first notebook is expecting an input of the raw patient export from a database, including patient ID, time since last follow-up, and sample types represented by numbers. The output will display the cleaned data, which can be reused to calculate samples sizes, median expression differences and run statistical testing to compare DDB2 expression between sample groups. 


**Code Design:**
The code was structured and divided into functions, with each one building on the last, to improve readability, minimise repetition and make individual components easier to test and modify, if necessary. This was importantly used in run_analysis() and compare_across_cancers(), where compare_groups() was reused to repeat statistical testing for every cancer type. Cancer types were only included if samples met the minimum group size criteria to produce reliable results. Code was returned in the form of pandas DataFrames as well as dictionaries to reflect values within a clinical paper and allow results to be organised and sorted easily, for example by p-value. The plot_comparison() function was also included to return a figure to illustrate the individual points between normal, wild-type and mutant samples.


**Testing:**
Code was tested using example data or manually created datasets with known values to ensure calculations were correct. “Assert” statements were used to ensure that invalid calculations were handled correctly. Findings were described following the full analysis: DDB2 expression was significantly lower in TP53-mutant tumours compared with TP53 wild-type tumours, with a median difference of -0.127 (p = 0.0488) on the log2 scale, consistent with DDB2 being a TP53 target gene, and this is lost when TP53 is mutated.

