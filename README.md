This project investigates whether expression of a given gene responds to loss of TP53 in human cancer.
This particular analysis focuses on the expression of DDB2 in pancreatic adenocarcinoma (PAAD) between normal tissue, wild-type and TP53-mutant tumours. 

The program consists of 3 notebooks each including numerous separate functions that contribute to a full analysis, with each one building on the last. These were divided and structured accordingly to minimise code repetition and enhance readability and testability. Functions were initially completed step-by-step in separate cells, and placed together once everything worked correctly. Also, these functions were returned in the form of tables to reflect a clinical paper, as well as dictionaries.

Notebook 1 cleans and organises raw patient data, and generate only relevant columns to be placed into Table 1 which describes the patient cohort. 
Notebook 2 takes the clean data, creates a landscape and runs statistical comparisons of the groups between tissue groups using a Mann-Whitney U test, which is then summarised in a figure, followed by execution of a full analysis. This uses the median difference between groups and a log2(TPM + 0.001) scale.
Notebook 3 runs an extended analysis investigating whether the results are tissue-specific, or are similar in other human cancer types.

To run each notebook in the program, begin by running the setup cell to generate or download the patient data and install the relevant packages, and execute every subsequent cell in order to run the function. Run the various test check cells, which use example data to ensure that this code can work on any dataset. Code was also modified based on these checks to confirm accuracy of calculations and findings.

Overall findings were described following the full analysis in one sentence. DDB2 expression was significantly lower in TP53-mutant tumours compared with TP53 wild-type tumours, with a median difference of -0.127 (p = 0.0488) on the log2 scale, consistent with DDB2 being a TP53 target gene, and this is lost when TP53 is mutated.
