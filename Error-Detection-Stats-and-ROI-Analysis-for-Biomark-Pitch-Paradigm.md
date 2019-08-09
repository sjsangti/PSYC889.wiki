# Biomark Pitch Paradigm: Prelim Stats and ROI Analyses for Error Detection   
Steps for preliminary analyses.

## Intro

This is a starter tutorial for stastical analysis (Fisher's Exact Test) and region of interest (ROI) analysis of error detection performance of participants under the Biomark Pitch paradigm. In this tutorial, we aim to separate the aphasia participants into 2 groups: those who are able to perform the task (_task pass_), and those unable to perform the task (_task fail_). We will then do an ROI analysis to identify what brain areas are correlated with task performance.    

**What you'll need:**  
Matlab   
NiiStat   
SPM   
The master .mat files for aphasia participants 



## Statistical Analysis: Fisher's Exact Test
The Fisher's Exact Test is a nonparametric statistical test used to compare categorical data in a 2x2 contingency table with small sample sizes. 
(For more detail on the Fisher's Exact Test, check out this [YouTube video](https://www.youtube.com/watch?v=I9KsLCc-eiQ) or this [Mathworks site](https://www.mathworks.com/help/stats/fishertest.html).)        

In this study, the row of the contingency table would reflect the actual stimulus presentation: Change or No Change. The column would reflect the participant's decision based on their perceived detection of the stimulus: Change or No Change.

Fisher's Exact tests the association between criteria, or said another way, it is testing if the results occurred by chance. The null hypothesis is that the probability of detecting Change/No Change is the same whether a Change/No Change was actually presented (i.e., no association; performance is not greater than chance). 
  
We will perform a one-tailed test and set the alpha level to 0.05. The specific code used for this analysis is found [here](https://github.com/sjsangti/PSYC889/blob/master/ischance2.m). It was adapted from this [fexact script](https://raw.githubusercontent.com/neurolabusc/NiiStat/4d9134b90427993740dc6505d511d9e8bf002d3e/fexact.m).    

Step 1: Open Matlab.    
Step 2: Update variable values in the code downloaded from above.   
Step 3: Run code.    
Step 4: Copy/paste results onto an Excel spreadsheet separating the Vocalization and Listening conditions.    
Step 5: After inspecting both the raw data and the results from the Fisher's Exact Test, separate the participants into 2 groups (task pass/ task fail).    
Step 6: Create a new sheet in an Excel file labeled "NiiStat" (_proper capitalization is important_). In the first column, list the participant master numbers corresponding to their .mat files. In the second column, assign either a 1 for task pass or a 0 for task fail for each participant.    
Step 7: Save the Excel file in the same folder as the aphasia master .mat files. This file will be used for the ROI analysis.




## ROI Analysis

Region of Interest analysis, or ROI analysis, is a voxelwise analysis of specific parts of the brain. In this project, ROI analysis is conducted in order to identify what areas in the lesioned brains of stroke patients correlate with their behavioral performance on this error detection task.      

We will conduct an ROI analysis in Matlab using NiiStat. For more details about this process, check out this [NiiStat Wiki](https://www.nitrc.org/plugins/mwiki/index.php/niistat:MainPage).    

Step 1: Open Matlab. (Make sure you have NiiStat and SPM installed.)     
Step 2: Set the current directory to the folder where the master files and Excel file with the sheet labeled "NiiStat" are located.    
Step 3: Call "NiiStat"   
Step 4: A window with 7 options will pop up. In this tutorial, for the ROI option we will use the AALCAT atlas (should be the default: "3").    
---Step 4a: For a general analysis, set the number of permutations to "-1" and leave all other options at default.    
---Step 4b: For a custom ROI analysis, you can change the number of permutations to 5000 and under the Special option type "2 5". Specific ROIs should be identified prior to analysis based on relevant research findings related to your question. The corresponding number for the specific ROIs can be found in the atlas listing. Go to the "NiiStat-master" folder --> "roi" folder --> select the document for your corresponding atlas and open it in Excel. The ROI number is the first number listed.    
Step 5: Press "OK". (_This step may take a minute to run._)    
---Step 5a: For a custom ROI analysis, a window stating "Only include the following regions" should pop up next. Type in the number(s) for your ROI(s). Press "OK". (_This step may take a minute to run._)        
Step 6: Examine your output. Analyses will be saved in the folder Matlab is currently looking. .nii files can be examined in MRIcroGL.  