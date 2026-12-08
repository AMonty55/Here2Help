Here2Help
Here2Help is an AI powered security log triage tool. 
What it does is that it reads a security log file and uses the Qwen Coder AI model to label each entry as BENIGN, SUSPICIOUS, or MALICIOUS
the severity score is set from 1 the lowest to 5 the highest.

What it does:
Labels each log entry with a label, severity score, and a reason
Processes a whole log file at once and saves the results
Writes a detection rule based on the suspicious and malicious entries it finds
Defends against prompt injection

Files:
Here2Help.ipynb: Part 1, the first version of the tool.
assessment.md: Report from part 1
Lab6.ipynb: Part 2, upgraded tool
triage_results.csv and triage_results.json: results from Part 2
detection_rule.txt: the detection rule written by the AI

How 2 run:
Open Lab6.ipynb in Jupyter
Run the cells from the top to bottom 
When asked, enter your API key. The key is entered with getpass, so it is never saved in the notebook.
Set LOG_FILE to the name of the log file you want to check.

Note: AI Labels can be wrong, always review the results and any generated rules before trusting them
