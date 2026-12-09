Here2Help
Here2Help is an AI powered security log triage tool. 
What it does is that it reads a security log file and uses the Qwen Coder AI model to label each entry as BENIGN, SUSPICIOUS, or MALICIOUS
the severity score is set from 1 the lowest to 5 the highest.

What it does:
Labels each log entry with a label, severity score, and a reason
Processes a whole log file at once and saves the results
Writes a detection rule based on the suspicious and malicious entries it finds
Defends against prompt injection
Includes offline tests that use a fake model, so no server or key is needed to test it

Requirements:
Python
The libraries in requirement.txt

Files:
logtriage.py: the tool
test_logtriage.py: the offline tests
requirements.txt: the libraries the tool needs
.github/workflows/ci.yml: the automatic testing setup
DEMO.md: a short demo of the tool running
Here2Help.ipynb, Lab6.ipynb, and the result files: earlier versions from Parts 1 and 2

Setup:
1. Install the requirements:
pip install -r requirements.txt
2. Set your model server address and API key as environment variables. Never put your key in the code.
export QWEN_BASE_URL="your-server-address"
export QWEN_API_KEY="your-api-key"


How 2 Use:

* See all options:
python logtriage.py --help

* Run it on a log file and generate a Sigma rule:
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt

* Choose a specific model:
add --model followed by the model name

* Test quickly on fewer lines:
add --limit 25

Note: AI Labels can be wrong, always review the results and any generated rules before trusting them

License: MIT License. See the LICENSE file.
