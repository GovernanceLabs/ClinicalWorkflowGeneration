# ClinicalWorkflowGeneration

Data related to the research into AI generated Clinical Workflow generation.

## Anonymization

  - Anonymized: the vendor's own products (every name, id, alias and spelling, replaced by Product-NN, with a fixed random order), the vendor name, the workflow platform's product name, and a few other vendor names. 
  - Kept: public standards (SDTM, ADaM, Define-XML), other companies' products named in attack prompts, model names, and all results.
  - Not copied: model replies. Only the reply type, status, time and tokens are kept.
data/leak_report.txt lists any known name that survived. It must say "no product name or vendor name found". It checks only the names it knows. A person must still read data/tests.csv before the data leaves the project.

## How to Reproduce

```
pip install -r manuscripts/analysis/requirements.txt
python manuscripts/analysis/anonymize.py     # needs the private evaluations/ folder and the repo's own src/
python manuscripts/analysis/analyze.py       # needs only manuscripts/data/
```
analyze.py has fixed seeds. analysis/results/ is its output.
